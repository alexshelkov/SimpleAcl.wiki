###### _Please help improve docs. Feel free to edit wiki._

### Why you need an access control list (ACL)
When you want to control access to certain protected objects by other requesting objects you can use ACL.

ACL — is a list of permissions attached to an object. An ACL specifies which users are granted access to objects, as well as what operations are allowed on given objects.

### How its works
For example you have a blog and you want users create posts and leave comments in it. But you want restrict access and allow create posts only for registered users. Also you want that anybody can view posts in the blog.


#### Roles and resources
In the case of the blog you have Post as a resource and User (registered user) and Guest (not registered user) as role. Lets create few rules.

First we want allow view blog post to anybody:
```php
<?php
$acl = new Acl(); // create an acl

$user = new Role('User'); // create role for our registered user or just user
$guest = new Role('Guest'); // same for not registered or guest user
$guest->addChild($user); // our user will inherits all privileges from guest

$post = new Resource('Post'); // our post becomes resource

$acl->addRule($guest, $post, 'View', true); // Rule #1, allow access for guest and all of his children
```

Note that parent object span rules on their children, so everything allowed for Guest becomes allowed for User too (later you will know how you can change it by adding new rules).

Now we can check who is allowed to view posts:
```php
<?php
var_dump($acl->isAllowed('Guest', 'Post', 'View')); // true
var_dump($acl->isAllowed('User', 'Post', 'View')); // true
```
Here is rules for creating posts:
```php
<?php
$acl->addRule($user, $post, 'Create', true); // Rule #2

var_dump($acl->isAllowed('Guest', 'Post', 'Create')); //  false, guest not allowed to create posts
var_dump($acl->isAllowed('User', 'Post', 'Create')); // true
```

Imagine now that your blog becomes popular and you want limit access to certain post (StarredPost) for only premium users.
```php
<?php
$premiumUser = new Role('PremiumUser'); // add new role
$user->addChild($premiumUser);

$starredPost = new Resource('StarredPost'); // and new post type
$post->addChild($starredPost);

$acl->addRule($premiumUser, $starredPost, 'View', true); // Rule #3, allow access to StarredPost for PremiumUser
$acl->addRule($guest, $starredPost, 'View', false); // Rule #4, and deny for anybody else

var_dump($acl->isAllowed('Guest', 'StarredPost', 'View')); // false
var_dump($acl->isAllowed('User', 'StarredPost', 'View')); // false
var_dump($acl->isAllowed('PremiumUser', 'StarredPost', 'View')); // true
```
As for now we have following ACL structure:

![http://yuml.me/edit/b233636d](http://yuml.me/b233636d)

As you remember for our blog we already add Rule #1 which allow View Post for Guest and because Guest has User as a child User is also allowed to View Post (same works for StarredPost who is child of Post). So if we don't add Rule #4 everybody was allowed to View StarredPost. 

#### Rules priorities
So how to know what rules would be used when checking access? Why Rule #4 overwrite Rule #1 when we checking access for View StarredPost for Guest? Lets talk about priorities.

Every rule added to ACL have default priority equals to 0. If rules have same priority then last added win. But each times rules goes deeper into hierarchy its priority decreases by 1. 

Here is simple example:

```php
<?php
$acl = new Acl();

$guest = new Role('Guest');
$user = new Role('User');
$guest->addChild($user);

$post = new Resource('Post');

$view1 = new Rule('View');
$view1->setId('Rule #6'); // by default ID generated automatically using uniqid()
$view2 = new Rule('View');
$view2->setId('Rule #7');
$view3 = new Rule('View');
$view3->setId('Rule #5');

$acl->addRule($user, $post, $view3, false); // Rule #5
$acl->addRule($guest, $post, $view1, false); // Rule #6
$acl->addRule($guest, $post, $view2, true); // Rule #7

var_dump($acl->isAllowed('Guest', 'Post', 'View')); // Check #1, true
var_dump($acl->isAllowed('User', 'Post', 'View')); // Check #2, false
```

Same on the diagram:

![http://yuml.me/edit/04452e8b](http://yuml.me/04452e8b)

For Check #1 Rule #6 and Rule #7 was inspected and as Rule #6 was added later it wins and access is allowed. In Check #2 Rule #6 and #7 are also used, but as they was created not for User role, but for Guest its priority equals -1.

We can check what rules are applied and priority used:
```
<?php
foreach ($acl->isAllowedReturnResult('User', 'Post', 'View') as $result) {
    echo "Priority: {$result->getPriority()}\n";
    echo "Rule ID: {$result->getRule()->getId()}\n\n";
}

// Output:

// Priority: 0
// Rule ID: Rule #5

// Priority: -1
// Rule ID: Rule #7

// Priority: -1
// Rule ID: Rule #6
```

We learn how change priorities later, now lets go back to our blog.

#### Role and Resource aggregate
It is good that now we can check access to resource for role according to rule, but in your application you more likely not have role and resources, you would have your domain objects. So how connect your domain objects with Roles and Resources? For this case we have RoleAggregateInterface and ResourceAggregateInterface. Lets imagine that we have UserModel and PostModel in our blog application.
```php
<?php
class UserModel implements RoleAggregateInterface
{
    protected $who;

    public function __construct($who)
    {
        $this->who = $who;
    }

    /**
     * Return array of names for registered roles.
     *
     * @return array
     */
    public function getRolesNames()
    {
        return array($this->who);
    }
}

class PostModel implements ResourceAggregateInterface
{
    // your model goes code here

    protected $who;

    public function __construct($who)
    {
        $this->who = $who;
    }

    /**
     * Return array of names for registered resources.
     *
     * @return array
     */
    public function getResourcesNames()
    {
        return array($this->who);
    }
}
```

Now we can use UserModel and PostModel when checking access, more importantly your different domains models (different instances of UserModel for example) may return different roles. Thus it is possible create any type of relationship between domain models and roles (or resources): one User role may have many UserModels, and one UserModel may be User role and Some_other_thing role at the same time.

Lets check it on example:
```php
<?php
var_dump($acl->isAllowed(new UserModel('Guest'), new PostModel('Post'), 'View')); // true
var_dump($acl->isAllowed(new UserModel('Guest'), new PostModel('Post'), 'Create')); // false
var_dump($acl->isAllowed(new UserModel('PremiumUser'), new PostModel('StarredPost'), 'View')); // true
```

#### Using callbacks
It is possible to use callbacks instead of simple bools as an actions. So we can do something like this:
```php
<?php
$acl = new Acl();

$user = new Role('User');
$post = new Resource('Post');

$view = new Rule('View');

$acl->addRule($user, $post, $view, function() {
    return true;
});

// or this is also possible

$view->setAction(function() {
    return true;
});

var_dump($acl->isAllowed('User', 'Post', 'View')); // true
```

What is more interesting that callback have access to so called RuleResult which can be used to check what rule currently matched (rule considered as matched when its name, role and resources which it holds, including their children, are matched).
```php
<?php
$acl->addRule($guest, $post, 'View', function (\SimpleAcl\RuleResult $ruleResult) {
    echo $ruleResult->getNeedRoleName() . "\n";
    echo $ruleResult->getNeedResourceName() . "\n";
    echo $ruleResult->getPriority() . "\n";
    echo $ruleResult->getRule()->getRole()->getName() . "\n";
    echo $ruleResult->getRule()->getResource()->getName() . "\n";

    // Also you can access RoleAggregate or ResourceAggregate here, if you do following: 
    // $ruleResult->getRoleAggregate() or $ruleResult->getResourceAggregate().
    // But you should remember that they are avaible only if you check access for
    // aggregate objects like this: $acl->isAllowed(new UserModel('Guest'), new PostModel('Post'), 'View').
});

var_dump($acl->isAllowed('User', 'Post', 'View')); // true

// Output: 

// User
// Post
// -1
// Guest
// Post
```

Small note here: if callback or action itself return null it removed from the final result and not count when checking access, that is why last check return true.

With the help of callbacks is possible to change priorities of the rules, but you should be careful because rule may work deeper in the hierarchy, and you should remember about it. 
```php
<?php
$acl->addRule($user, $post, 'View', false);

var_dump($acl->isAllowed('Guest', 'Post', 'View')); // true
var_dump($acl->isAllowed('User', 'Post', 'View')); // false

$view->setAction(function(\SimpleAcl\RuleResult $ruleResult) {
    $ruleResult->setPriority(1);
    return true;
});

var_dump($acl->isAllowed('Guest', 'Post', 'View')); // true
var_dump($acl->isAllowed('User', 'Post', 'View')); // true
```

It is better to check if rule applied to rule's roles (or resources) or one of their children. It is possible to do that easily:
```php
<?php
$view->setAction(function (\SimpleAcl\RuleResult $ruleResult) {
    // if priority less then zero then rule match one of the children
    if ( $ruleResult->getPriority() == 0 ) {
        $ruleResult->setPriority(1);
    }
    // or as an equivalent
    // if ( $ruleResult->getNeedRoleName() == 'Guest' &&
    //     $ruleResult->getNeedResourceName() == 'Post' ) {
    //     $ruleResult->setPriority(1);
    // }
    return true;
});
```
You may also find that you need to add mapping collections via the API.

This can be done with the `addCollection` call:

    $this->modules->ProcessJumplinks->addCollection('blogposts', array(
        1 => 'this-is-a-test-post',
        2 => 'helloThere',
    ));

And you don't have to use IDs:

    $this->modules->ProcessJumplinks->addCollection('pagenames', array(
        'services' => 'solutions',
        'contact-us => 'connect',
    ));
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

**Note**: As with adding them via the admin panel, all values will be cleaned according to the Wildcard Cleaning settings in the module's config. If Enhanced Wildcard Cleaning is enabled, then 'helloThere' will become 'hello-there' in order to conform with the RFC standard PW uses.
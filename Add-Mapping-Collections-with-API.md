You may also find that you need to add mapping collections via the API.

This can be done with the `collection` call:

    $this->modules->ProcessJumplinks->collection('blogposts', array(
        1 => 'this-is-a-test-post',
        2 => 'helloThere',
    ));

And you don't have to use IDs:

    $this->modules->ProcessJumplinks->collection('pagenames', array(
        'services' => 'solutions',
        'contact-us => 'connect',
    ));

> **Note**: As with adding them via the admin panel, all values will be cleaned according to the Wildcard Cleaning settings in the module's config. If Enhanced Wildcard Cleaning is enabled, then 'helloThere' will become 'hello-there' in order to conform with the RFC standard PW uses.

---
#### Adding to collections

If you're running the function over a loop (post by post, or page by page), calling `collection()` with the name of an existing collection will add to it.

(Thanks to [Dave Damage](https://processwire.com/talk/user/2950-dave-damage/) for bringing this up.)


---

#### Next: [See Examples](Examples)
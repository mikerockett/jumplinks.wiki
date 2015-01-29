If your module needs to create jumplinks, you can make a call to the public `add()` API method. For example:

    $this->modules->ProcessJumplinks->add('{id}/{title}', 'posts/{title}/');

Timed activation is also supported:

    $this->modules->ProcessJumplinks->add('easter2015', 'promos/easter-2015/',
        '2015-04-05 00:00:00', '2015-04-07 12:59:00');

The method doesn't return anything, so please make sure that the data you provide is correct.

In terms of validation: leading slashed will be stripped.

---

#### Next: [Adding Mapping Collections via the API](Add-Mapping-Collections-with-API)
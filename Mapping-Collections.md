#### What on earth are mapping collections?

Good question. Essentially, they're lists you maintain of key/value pairs that you use in wildcards. Mapping collections come in handy when you're trying to redirect `category.php?catid=123` to `category/ramblings` with a single jumplink. Neat, right?

---

#### How do I create a mapping collection?

Under *Setup* > *Jumplinks*, switch to the "Mapping Collections" tab. Then click on "Install new Mapping Collection".

First, enter a name for the collection - this should be letters only, in lower-case. (In this running example, we'll assume the name is *categories*.)

As explained on the form that appears, mappings are defined in pairs, one on each line, in the following format:

    key=value

For example:

    123=ramblings

Of course, it would take forever to type all these in if you have a large list of categories, so see if your old platform can export them in this format. If not, then write a small script that pulls them from your database and saves them in the format required.

**Note:** Each mapping will be cleaned according to the [*Wildcard Cleaning* setting](Configuration#wildcard-cleaning) defined in the module's configuration.

---

#### Now what? How do I use them?

Basically, you'd define a jumplink like this:

Source | Destination
------ | -----------
category.php?catid=`{id}` | category/`{id|categories}`

How does this work? Simple: In this example, the source is looking for an ID. If one is matched according to the current request, it will look for that ID in the *categories* mapping collection and, if one is found, it will return the value of that mapping.

The format for the destination wildcard is:

    {name|mapping-collection-name}

Where `name` is the wildcard's identifier, and `mapping-collection-name` is the name of the collection you've installed.

---

#### What if the requested ID doesn't exist?

If the ID does not exist in your collection, then it'll simply replace the destination parameter with the ID itself.

In our running example, `category.php?catid=124` would redirect to `category/124`, because `124` was not defined in the collection.

**Note:** This behaviour will probably change soon: if an ID is not found, it'll throw a 404.

---

#### Next: [Destination Selectors](Destination-Selectors)
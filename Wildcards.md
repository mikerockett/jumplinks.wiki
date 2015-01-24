> Unlike other modules for other platforms, wildcards in Jumplinks are much easier to work with, as we don't expose Regular Expressions - instead, we use parameters.

Essentially, this makes your jumplinks cleaner, and easier to work with.

As an example: instead of having this:

Source | Destination
------ | -----------
blog/([0-9]+)/([0-9]+)/([a-z_-]+)/ | posts/$3/

You'd have this:

Source | Destination
------ | -----------
blog/{year:num}/{month:num}/{title:segment}/ | posts/{title}/

By naming our parameters, we can easily see what's going on. (This gets even better with [smart wildcards](Smart-Wildcards).)

---

#### Wildcard format

Each wildcard should be formatted like this:

`{name:type}`

You can use any `name` you like, so long as it is only comprised of letters.

The following types are available:

Type     | Matches
----     | -------
all      | Anything and everything, until another wildcard or marker
alpha    | Alpha characters (letters only)
alphanum | Alpha-numeric characters (letters and numbers)
any      | Any common character: letters, numbers, periods (.), hyphens, underscores, percent-signs, equal signs, and whitespace
ext      | A common file extension (see below)
num      | Numeric characters (numbers only)
segment  | A common segment: letters, numbers, hyphens, and underscores
segments | A set of common segments (separated by slashes)

**Extensions checked for:** `aspx`, `asp`, `cfm`, `cgi`, `fcgi`, `dll`, `html`, `htm`, `shtml`, `shtm`, `jhtml`, `phtml`, `xhtm`, `xhtml`, `rbml`, `jspx`, `jsp`, `phps`, `php4`, and `php`

---

#### Capture Prevention

As the module makes use of expressions, there may be cases where you don’t want a parameter/wildcard to be captured for the Destination URI/URL.

Normally, when writing a regular expression with a non-capture part, you’d wrap it like so: `(?:expression)`. Because of the nature of the module, the syntax has changed to \<expression\>.

---

#### [Some examples](#examples)

Source                                 | Destination URI
------                                 | -----------
about-us.html                          | about/
page/`{page:segment}`.html             | `{page}`/
cms/`{page:segment}`.`{extension:ext}` | `{page}`/
index.php?page=`{page:segments}`       | `{page}`/
index.php/`{page:segments}`            | `{page}`/
products.aspx?ProdName=`{product:id}`  | products/`{product}`/
`<wp-admin|wp-login>{all}`             | http://www.gtfo.org/

---

#### Next: [Smart wildcards](Smart-Wildcards)
Smart wildcards are simply shorter wildcards with preset names that make assumptions about their type.

In other words, instead of declaring a wildcard with a name and a type, you'd just declare it with the name. For example, `{title:segment}` would become `{title}`.

**The following smart wildcards are available:**

Name | Assumes Type
---- | ------------
`all` | `all`
`ext` | `ext` (I mean, using `{ext:ext}` just looks mad)
`name`, `title`, `page`, `post`, `user`, `model`, and `entry` | `segment`
`path` and `segments` | `segments`
`year`, `month`, `day`, `id`, and `num` | `num`

---

#### Examples:

Source                             | Converts to                             | Destination URI
------                             | -----------                             | -----------
page/`{page}`.html                 | page/`{page:segment}`.html              | `{page}`/
cms/`{page}`.`{ext}`               | cms/`{page:segment}`.`{ext:ext}`        | `{page}`/
index.php?page=`{path}`            | index.php?page=`{path:segments}`        | `{path}`/
index.php/`{segments}`             | index.php/`{segments:segments}`         | `{segments}`/
products.aspx?ProdName=`{name}`    | products.aspx?ProdName=`{name:segment}` | products/`{name}`/

---

#### Next: [Mapping Collections](Mapping-Collections)
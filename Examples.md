For reference, here are some examples of the different use-cases:

| Description               | Source                        | Destination                                  |
|---------------------------|-------------------------------|----------------------------------------------|
| Basic                     | About Us.html                 | about-us/                                    |
| Wildcards                 | {page:segment}.html           | {page}/                                      |
| Smart Wildcards           | {page}.html                   | {page}/                                      |
|                           | {page}.{ext}                  | {page}/                                      |
| Mapping Collections       | product.php?id={id}           | products/{id|products}                       |
| Destination Selectors     | blog/{year}/{month}/{oldslug} | [[template=blog_single, old_slug={oldslug}]] |
| Optional trailing slashes | content/{path}/?              | {path}/                                      |
|                           | content/{path}[/]             | {path}/                                      |
| Page IDs                  | index.html                    | page:1                                       |
| URLs                      | fb                            | https://www.facebook.com/MyPage              |
|                           | fb/{!page}                    | https://www.facebook.com/{page}              |
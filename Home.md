## ProcessJumplinks Documentation

---

#### What it is

Jumplinks is a Process module intended for ProcessWire 2.5/2.6, and is an enhanced version of the original [ProcessRedirects](https://processwire.com/talk/topic/148-release-redirects/) by [Antti](https://twitter.com/apeisa).

---

#### What it does

The module manages your permanent and temporary redirects (jumplinks) - useful for when you're migrating over to ProcessWire from another CMS. Each jumplink supports standard and smart wildcards, so that you need not create multiple redirects for articles or blog entries.

> Unlike similar modules for other platforms, wildcards in Jumplinks are much easier to work with, as we don't expose Regular Expressions - instead, we use parameters/placeholders.

---

### Features

- Standard jumplinks, from one fixed URI to another URI/URL
- Wildcard-based jumplinks
- Mapping collections for converting ID-based URIs to their named-equivalents
- Selectors for finding pages containing legacy location information
- Timed activation (start and/or end at a specific time)
- Monitors 404-hits so you can later create jumplinks for them
- Remembers last hit on a jumplink, and notifies you if it has gone stale
- Support for legacy domains if you're migrating over slowly on a production server
- The ability to import your jumplinks from CSV or from ProcessRedirects

---

### Documentation Contents

1. [Registering, editing, deleting, and cleaning up stale jumplinks](Working-with-Jumplinks)
2. [How to use wildcards](Wildcards)
3. [... and smart wildcards](Smart-Wildcards)
5. [Mapping collections](Mapping-Collections)
6. [Destination Selectors](Destination-Selectors)
7. [Importing from CSV/ProcessRedirects](Importing)
8. [404 Monitor](404-Monitor)
9. [Module configuration](Configuration)
10. [Adding jumplinks via the API](Add-with-API)
11. [Adding mapping collections via the API](Add-Mapping-Collections-with-API)
12. **[See Examples](Examples)**
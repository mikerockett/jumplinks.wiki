#### How to register a new jumplink:

---

Under *Setup*, navigate to Jumplinks. If you haven't created any jumplinks, you'll be promted to create your first.

The page will present four fields to you:

- Source Path
- Select a Page
- Destination URI/URL
- Timed Activation

---

**1. In the Source Path field, enter the URI you'd like to match.**

Omit the leading forward slash.

Examples:

- about.php
- Welcome/default.aspx
- somepage.html
- facebook

---

**2. Then, either select a destination page, or enter your own URI/URL**

In most cases, you'll want to use the page selector, unless you're making use of [wildcards](Wildcards), [mapping collections](Mapping-Collections), or absolute URLs. As such, using the selector is optional.

When entering your own URI, please omit the leading slash. If you want to use an absolute URL, then plase enter the full URL scheme (i.e. "http://" or "ftp://").

Examples:

- about/
- welcome/
- some-page/
- https://www.facebook.com/my-page

---

**3. Timed Activation**

If you want your jumplink to only activate from a certain time (and/or, optionally, until a certain time), then enter the dates and times using the pickers provided.

Note that you can make use of *either/or* a start/end time. If you select a start time, but not an end time, then the jumplink will only activate after the start time. If you only select an end time, then the jumplink will de-activate at that time, unless you change it.

---

#### Editing/Deleting Jumplinks:

You can edit your jumplinks by clicking on their source paths under *Setup* > *Jumplinks*.

If you want to delete one, the option is provided at the bottom of the editing screen.

---

#### Next: [Making use of wildcards](Wildcards)
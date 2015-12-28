#### How to register a new jumplink:

---

Under *Setup*, navigate to Jumplinks. Click on "Register First/Another/New Jumplink"

The page that loads will present these fields to you:

- Source
- Destination
  - Specify a destination (manual)
  - Or select one using ... (auto)
    - Page Tree
    - Auto-Complete
- Timed Activation

---

**1. In the Source field, enter the URI you'd like to match.**

Omit the leading forward slash (slashes will be trimmed automatically if you use them).

**Examples:**

- about.php
- Welcome/default.aspx
- somepage.html
- facebook

---

**2. Then, either select a destination page, or enter your own URI/URL**

In most cases, you'll want to use the page selector or auto-complete field, unless you're making use of [wildcards](Wildcards), [mapping collections](Mapping-Collections), or absolute URLs to external sites. As such, using the selector is optional.

When entering your own URI, please omit the leading slash (this will be trimmed automatically, however). If you want to use an absolute URL, then enter the full URL scheme (i.e. "http://" or "ftp://").

**Examples:**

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

To clear the hits for a jumplink, check the relevant checkbox at the bottom of the editor, and save. The same can be said for deleting.

---

#### Cleaning up Stale Jumplinks:

Since 1.3.0, the date and time of the last hit on a jumplink is recorded. The date can be seen by hovering over its hit counter (which will be blue when there have been hits), or by opening the jumplink editor. Furthermore, if a jumplink hasn't been hit in the last 30 days, that jumplink will be highlighted in the table, and a message saying that it is safe to delete will appear when editing it.

---

#### Next: [Making use of wildcards](Wildcards)
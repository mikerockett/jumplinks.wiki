#### Importing from CSV

To import your redirects from CSV, switch to the *Import* tab under *Setup* > *Jumplinks* and click on *Import from CSV*.

You'll be presented with a form that contains two fields - one for your CSV data, and another for letting the module know if your data contains headers.

Paste in your old redirects into the text area, where each one is on its own line. You may use any standard delimeter you like (comma, colon, semi-colon, period, pipe, or tab), so long as it is consistent throughout. Any URI/URL that contains the delimter must be wrapped in double quotes.

> **Note:** If you only import one jumplink via CSV (what's the point?), it won't work. The CSV parser tries to determine the delimeter on its own, and cannot do so from only one line.

**Allowed Columns:** Source, Destination, Time Start, Time End. The last two columns are optional - when used, they should contain any valid date/time string. However, if they are used in one line, then all other lines should have blank entries for these columns.

**Example 1:**

    aboutus.html,about-us/
    services.html,solutions/

**Example 2:** (with timed activation - note how the last two columns are present, but empty, in the second entry)

    promo1,promotions/jan-sales/,2015-01-01 00:00:00,2015-01-15 12:59:00
    careers.html,careers-centre/,,

**Example 3:** (you can use different delimiters, and you can use quotes - which you should do if a path contains the delimiter being used)

    about.html;"company/about/"
    "services.html";"company/solutions/"

Then, click on *Import Data*, and your new jumplinks will be registered.

**Conversion Notes:**

1. Any encoded ampersands (`&amp;`) will be converted to `&`.
2. If the source or destination of a jumplink contains leading slashes, they will be stripped.

---

#### Importing from ProcessRedirects

To import your redirects from CSV, switch to the *Import* tab under *Setup* > *Jumplinks* and click on *Import from Redirects module*. (Note: this option obviously won't be available if you don't have ProcessRedirects installed.)

You'll be presented with a table that contains all the redirects you created with ProcessRedirects.

If you want to skip any redirects, uncheck the box in the first column.

Then, click on *Import Data*, and your new jumplinks will be registered.

> **Note:** The hit counter for each redirect will also be imported.

---

#### Next: [404 Monitor](404-Monitor)
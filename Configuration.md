Jumplinks comes with several configuration options:

* Wildcard Cleaning (and enhanced wildcard cleaning)
* Legacy Domain
* Debug Mode

#### Wildcard Cleaning

Because Jumplinks uses wildcards, you may find that they need to be cleaned in order to be compatible with ProcessWire's naming standards. You're given three different cleaning options:

* **Full Clean** (recommended) - this is the default setting (i.e. you probably won't need to change it). Simply put, all wildcards will be converted to lower-case, and word-separators will be converted to hyphens. As an example, `About Us` would be converted to `about-us`.
* **Clean, but don't change case** - Same as above, but the case won't be changed.
* **Don't clean at all** (not recommended) - This option is only there for the few developers who need paths to retain their integrity. 99% of folks won't use this.
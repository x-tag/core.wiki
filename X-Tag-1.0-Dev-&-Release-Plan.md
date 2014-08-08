### Work Completion: _September 29th 2014_
### Release Date: _November 6th 2014_

# Library

* Rewrite accessor linkage code
* Automatically dash accessor attributes based on capitalization of keys, if name is provided it will take priority.
* Remove the `xtag.ready()` method, no one uses it, was a one-off thing to help a crazy Moz app
* Refresh events to reduce code complexity
* Remove auto-delegation from event code
* Allow `.shadow` to work even if createShadowRoot doesn't exist.  Drop the content into innerHTML (appendChild).
* Allow pseudos to be defined on an element, for use only on the element.  Currently they're global.


# Site

* Move X-Tag off of Mozilla's dev servers
* Revamp the site with a new layout (based on Deck and Slidemenu)
* Add more demos
* Document every major object type, method, and feature of the library

# Miscellaneous

* Hack on a presentation-ready version of View and data binding
* Assemble all existing UI elements into a UI bundle for quick use by devs

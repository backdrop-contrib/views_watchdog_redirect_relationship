# Views Watchdog Redirect Relationship
<!--
The first paragraph of this file should be kept short as it will be used as the
project summary on BackdropCMS.org. Aim for about 240 characters (three lines at
80 characters each).

All lines in this file should be no more than 80 characters long for legibility,
unless including a URL or example that requires the line to not wrap.
|<- - - - - - - This line is exactly 80 characters for reference - - - - - - ->|

Detail in READMEs should be limited to the minimum required for installation and
getting started. More detailed documentation should be moved to a GitHub wiki
page; for example: https://github.com/backdrop-contrib/setup/wiki/Documentation.
-->
Views Watchdog Redirect Relationship extends the Views Watchdog module by adding
a relationship between Watchdog Log entries and Redirects. This will only be
applicable to Page Not Found (404) Log entries.

The main use case is to create more flexible screen to fix 404 pages using the
more flexible filtering options in Views. By adding a relationship to the table
of Redirects you can either filter the View to only show Page not found log
entries without a redirect or you can include information about existing
redirects against the log entries.

## Requirements <!-- Do not include this section if there are no requirements. -->
This module requires that the following modules are also enabled:

- [Views Watchdog](https://backdropcms.org/project/views_watchdog/)
- Redirect - part of Core, enabled by default.

## Installation
<!--
List the steps needed to install and configure the module. Add/remove steps as
necessary.
-->
- Install this module using the official Backdrop CMS instructions at
  https://docs.backdropcms.org/documentation/extend-with-modules.

## Usage
1. Add View of Log entries
2. Click to Add Relationship
3. Select Redirect, adjust config if needed and save.
4. You will now be able to add fields, filters and sorts based on the Redirect
fields.

An example of usage can be found in [Views Fix 404 Pages Filter Recipe](https://backdropcms.org/project/views_fix_404_pages_filter_recipe).

## Issues
<!--
Link to the repo's issue queue.
-->
Bugs and Feature Requests should be reported in the Issue Queue:
https://github.com/backdrop-contrib/views_watchdog_redirect_relationship/issues.

## Current Maintainers
<!--
List the current maintainer(s) of the module, and note if this module needs
new/additional maintainers.
-->
- [Martin Price](https://github.com/yorkshire-pudding) - [System Horizons Ltd](https://www.systemhorizons.co.uk)
- Collaboration welcome!

## Credits
<!--
Give credit where credit's due.
If this is a Drupal port, state who ported it, and who wrote the original Drupal
module. If this module is based on another project, or uses third-party
libraries, list them here. You can also mention any organisations/companies who
sponsored the module's development.
-->
- Created for Backdrop CMS by - [Martin Price](https://github.com/yorkshire-pudding) - [System Horizons Ltd](https://www.systemhorizons.co.uk).
- Development sponsored by [Olaf Grabienski](https://github.com/olafgrabienski).

## License
<!--
Mention what license this module is released under, and where people can find
it.
-->

This project is GPL v2 software.
See the LICENSE.txt file in this directory for complete text.
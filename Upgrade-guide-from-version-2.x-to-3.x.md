## Compatibility

React 15.x and older versions of React 16 are no longer supported. You will need to upgrade to at least React 16.3 to be able to use React-Calendar 3.x.

## Enhanced date formatting

Functions passed as `formatMonth`, `formatMonthYear` (along with a newly added `formatYear`) props are now used for tile rendering as well. Previously, they were only meant for Navigation component title bar. This means that if you used these functions to push additional text to Navigation component title bar, in React-Calendar 3.x it will affect the tiles, too.
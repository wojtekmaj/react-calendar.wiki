## React <16.3 is not supported

To make development of new features easier, React-Calendar 3.x drops support for React 15.x and older versions of React 16. You will need to upgrade to at least React 16.3 to be able to use React-Calendar 3.x.

## `formatMonth` and `formatMonthYear` functions will now be used more broadly

Functions passed as `formatMonth`, `formatMonthYear` (along with a newly added `formatYear`) props are now used for tile rendering as well. Previously, they were only meant for Navigation component title bar. This means that if you used these functions to push additional text to Navigation component title bar, in React-Calendar 3.x it will affect the tiles, too.

## `onActiveDateChange` is now renamed to `onActiveStartDateChange`

For better clarity on what this `onActiveDateChange` callback is for, it got renamed to `onActiveStartDateChange` for it to be in line with `activeStartDate` prop.
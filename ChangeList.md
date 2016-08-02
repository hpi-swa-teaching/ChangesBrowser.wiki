# The original `ChangeList`

One of the basic means of changes in Squeak is the so called `ChangeList`. The class is located in package `Tools-Changes` and provides different means for managing changes.

First of all a `ChangeList` holds changes (`ChangeRecords`, for more information see here: [ChangeRecord](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/ChangeRecord)) for specific period. It can hold changes from the very beginning of the image or the changes for the last 3 hours.

You can get it, by calling according class methods, like `browseRecentLog` which gives you all available changes from the current `ChangeFile`.

A normal `ChangeList` saves amoung other things the following:
* The changes (as `ChangeRecords`) in an `OrderedCollection`, ordered by their position in the `ChangeFile` in the instance variable `changeList`
* The textuale representation of every change, which is shown in the browser, as an `OrderedCollection` with the same sorting as the changes (the point above) in the instance variable `changes`
* The current selections. This is saved in an instance variable called `listSelections` which has the same order as the changes. If a changeEntry (e.g. the fifth) was selected by the user, the listSelection at the corresponding index (here: five) saves a `true`, otherwise an `false`.
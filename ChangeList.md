One of the basic means of managing changes in Squeak is the so-called `ChangeList`. The class is located in package `Tools-Changes` and provides different means for managing changes. It is also the GUI for the "Recover Changes" dialog in Squeak.

First of all, a `ChangeList` holds changes (`ChangeRecord`s, for more information see here: [ChangeRecord](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/ChangeRecord)) for specific period. It can hold changes from the very beginning of the image or the changes for the last 3 hours.

You can get it by calling class methods, like `browseRecentLog`, which gives you all available changes from the current `ChangeFile`.

A normal `ChangeList` saves among other things the following:
* The changes (as `ChangeRecords`) in an `OrderedCollection`, ordered by their position in the `ChangeFile` in the instance variable `changeList`
* The textual representation of every change, which is shown in the browser, as an `OrderedCollection` with the same sorting as the changes (the point above) in the instance variable `list`
* The current selections. This is saved in an instance variable called `listSelections` which has the same order as the changes. If a changeEntry (e.g. the fifth) was selected by the user, the `listSelection` at the corresponding index (here: five) saves a `true`, otherwise a `false`.

## Critics
The `ChangeList` is currently the easiest way to obtain and manage the `ChangeRecords` saved in the `ChangeFile`. Yet, it is also the GUI tool with the "Recover Changes" dialog. A separation of these concerns is preferable, but was not yet conducted. An idea is to extract the `ChangeRecord` management into a separate class like `ChangeRecordManager` which then could be used by tools like the `CRBrowser` or `ChangeList` to obtain the `ChangeRecords`.
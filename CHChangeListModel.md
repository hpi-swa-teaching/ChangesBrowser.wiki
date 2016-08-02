# The modified ChangeList: CHChangeListModel

We created a subclass of `ChangeList`, to use it in a more flexible way. More information about the original `ChangeList` you find here: [ChangeList](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/ChangeList).

Some of the main added features are:
* the use of filters, to select only a few changes - the corresponding functions are on the instance side (like `hideDoItChanges`)
* getting the ChangeList instead of opening a browser windows with the changes (like in `browseRecent:on:`)

The use of filters is described in an other place at the wiki.

The second point is very important. The normal `ChangeList` opens a browser window, which presents the changes. This happens, whenever one use a function, that reads changes from the `ChangeFile` into a `ChangeList`. But we didn't want this browser but the changes in the `CHChangeListModel` and thatswhy we had overwritten the following funtions to satisfy this needs:
* `browseRecent:on:`
* `browseRecentLogOn:`
* `browseRecentLogOn:startingFrom:`

All of the three functions provide similar functionalities:
* `browseRecent:on:` gives the opportunity to read a arbitrary number of the last charackters of the file `ChangeFile` which is specified in the second parameter. From the readed string, changes (`ChangeRecords`) are extracted and loaded in a `CHChangeListModel`
* `browseRecentLogOn:` gives the opportunity to read the whole `ChangeFile` which is specified in the parameter into the `CHChangeListModel`
* `browseRecentLogOn:startingFrom:` gives the same functionality, but one can specify a arbitrary starting position. So the reading doesn't start at the end of the `ChangeFile` but from that position.
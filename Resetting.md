# What possibilities exists?
Our tool provides serveral possibilities for resetting:
* Reset single changes
* Reset to an image state (represented by a `SNAPSHOT`)
* Reset to an arbitrary time
* Restoring all unsaved changes made before the last quit without save

# How does the resetting works in general?
The functionality for reset the image is located in the CHBrowserLogic
First of all, whenever a reset starts, it starts by calling `saveSnapshot`, to be able to reset to that `SNAPSHOT` if something went wrong, the user selected the wrong image state, ...
After a reset `refresh` is called, to update the view of the browser.

# How does reset to image state works?
`resetToSelectedVersion` resets the image to that `SNAPSHOT` which is currently selected in the browser. For that it uses `resetImageState:with:`

The main method is `resetImageState:with:`. The first parameter is a `CHChangeListModel` which holds all changes that was made in the image (from the browserLogic you can get it by `self imageStateListModel getChangeListForSelectedImageState`).
The second parameter is a `CHChangeListModel`, which holds all changes, which was made after this `SNAPSHOT`. This second information is needed to extract, what has to be done.

To do the resetting, the following things will be called:
* `resetClassesFrom:` takes as a parameter the `CHChangeListModel` that holds all changes after the `SNAPSHOT`. With this information added classes are extracted (`findAddedClassesRecordsIn:`) and removed (`resetAddedClasses:`) but also removed classes are extracted and (`findRemovedClassesRecordsIn:`) restored (``resetDeletedClasses:`).
* The removing of added classes is quite simple, the restoring of removed classes is described in the section below.
* After resetting the classes, the methods are resetted by `resetMethods:with:`. The first parameter is the `CHChangeListModel` that holds all changes after the `SNAPSHOT`, the second is the `CHChangeListModel` that holds all changes.

Inside this method, all ChangeRecords from the changes after the `SNAPSHOT` that belongs to methods are collected and after that sorted by `sortIntoStillExistingAndRemovedMethods:` and `removeInvalidMethodsFrom:WithChanges:` The sorting leads to methods, that
* existed already at the time of the `SNAPSHOT`
    * and are still exisiting at the current image state (before resetting)
    * were removed after the `SNAPSHOT`
* were created after that `SNAPSHOT`

`removeInvalidMethodsFrom:WithChanges:` removes new created methods.

In the following, methods, that existed at the moment of the `SNAPSHOT` with:
* `loadStillExistingMethodsFrom:With:` that reset the methods, that exisits even before the resetting
* `loadRemovedMethodsMethodsFrom:With:` to restore methods, that was removed after the `SNAPSHOT`

For that, the second parameter 'matchingVersions' holds all versions of this methods in the `ChangeFile` that belongs to the methods.

After that, the browser is refreshed and the image is resetted.

# How does reset to an arbitrary time works?

The main method is `resetToTime:`. The main idea behind it is, to reset to the nearest `SNAPSHOT` before the timeStamp given as the input parameter. After that, load all changes after that `SNAPSHOT` that are younger than the timeStamp.

To do so:

First load all changes into a `CHChangeListModel` (see above how it works), because we need them as an input for `resetImageState:with:`. After that, the index of the `SNAPSHOT`, that is nearest to the timeStamp (but not older) is determined by `getChangeListIndexTime:` in the `CHImageStateListModel` (available from the CHBrowserLogic by instance variable).
Then load all changes after that `SNAPSHOT` are extracted from the `ChangeFile` by `getChangeListForImageStateAt:` from the `CHImageStateListModel`.

With this parameters, the image is resetted by `resetImageState:with:` to the nearest `SNAPSHOT` (but not older).
The changes after that `SNAPSHOT` up to the given timeStamp is done by `resetChangesAfterStateUpTo:with:`.

In `resetChangesAfterStateUpTo:with:` the index of the `ChangeRecord` that is the last changeRecord younger than the given timeStamp is determined by calling `getIndexForTime:in:`.
After that, every `ChangeRecord` with an index <= that maximum index is filed in.
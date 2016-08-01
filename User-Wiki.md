# Welcome to the User Wiki of our Changes Browser!

This wiki explains how to use all the functions of our tool.

## General Explanations 

* **left list in our Tool:**
The left list in our tool shows all snapshots or quits ever performed on this image. We import them from the changefile of this image.

* **snapshot entry:**
A snapshot entry saves the state of the image at a fixed moment. If you select a snapshot in our tool you can see all changes, that were made to the image since the selected snapshot was taken. You can create snapshots manually by selecting the "_save_" command in the world menu.

* **quit entry:**
A quit entry has the same functionality as a snapshot. The name is different because it was created with the "_save and quit_" command in the world menu.

* **right list in our Tool:**
The right list in our tool shows all the actual changes: to methods, class comments and "_do it_" entries, that were done since the snapshot was taken.

* **"_method: method x_" entry:**
This entry in a snapshot shows a change to the method x. If you select this entry on the right list of our tool, you can see which changes were made in the workspace at the bottom.

* **"_do it:_" entry:**
This entry appears every time you perform an action with the "-do it_" command in the image or if you remove a class, category or method. 

* **bottom workspace:**
The workspace at the bottom of our tool window shows the changes, which are made to method x in a selected "_method: method x_" entry.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

## How to use our filters
Note that our filters work additively, that means whenever you click a filter all active filters and the new filter are active at the same time. So if you want to see only the method-changes of the selected snapshot, use the method filter first and the selected snapshot filter afterwards. If you want to see all changes again use the all filter.


* _all_: shows every entry added to the changelog since the selected snapshot
* _method_: only method-entries are shown in the right list
* _class comments_: only class method changes are shown in the right list
* _no do its_: all doIt-entries are removed from the right list
* _selected snapshot_: the right list only shows the changes between the selected and the next snapshot

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

## Reset a method to an earlier version
* **Problem:**
You made changes to a method and later notice that you made a huge mistake. You want to undo the changes to the method.


If you **do** know the date and time you implemented the state of the method that you want to restore:

1. Open our Changes Browser.
2. Select the snapshot, which was taken before you implemented the method in the way you want it to be restored.
3. Select the "_method: method x_" - entry on the right side (multiselection is possible if u want to restore several methods).
4. Click "_restore selected changes_" button.
5. Selected methods are now reset to the selected implementation.

If you **do not** know the date and time you implemented the state of the method that you want to restore:

1. Open our tool.
2. Click "_search image states_" button.
3. Insert the name of the method in the window or any other string that was present in the version you want to restore.
4. Now you can see all snapshots, which include the string you inserted before anywhere (eg. in the actual change, it's class, category or method name).
5. Then you can manually search for the snapshot that contains the state of the method you want.
6. Select the "_method: method x_" entry and push the "_restore selected changes_" button.
7. Selected methods are now reset to the selected implementation.
8. Click "_Reset search_" button, which replaced "_Search image states_" button to show all snapshots again.

Additionally you can still use the old recover changes tool to restore changes.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

##Reset the image to an earlier state
**Problem:**
You made several changes to the image and notice that you screwed it all up. 

Wouldn't it be nice if you could select an earlier image state and restore every change made since this moment? It would be - so we made it possible. Thereby, methods and classes are restored or deleted, so you will get exactly the same image as it was back then.

Execute the following steps:

1. Open our tool.
2. Select the snapshot you want to be restored.
3. Click "_reset to selected image state_".
4. Enjoy your new "old" image.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

##Reset the image to a chosen time
**Problem:**
You want to undo all changes you made since a chosen time.

Execute these steps:

1. Open our tool.
2. Click "_reset to time_" button.
3. Enter the time you want to reset to, in a format like this: '21 June 2016 2:29:00 pm'.
4. Click "_reset to selected time_".
5. Enjoy your new "old" image.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

##Restore all unsaved changes
**Problem:**
You worked hours and hours on your super nice new squeak tool/program. You close your image and then remember....you forgot to save. All your changes are deleted.

You can restore all changes which are not saved in the image by executing these steps:

1. Open our tool.
2. Just click the "_recover changes_" button.
3. All changes which were done, but not saved to the image, are recovered.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)


These are the core functions of our tool. We hope that it will simplify your usage of Squeak and spare you moments of frustration and sadness. If you are interested in the way our tool works just take a look at our **[Developer Wiki](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/Developer-wiki)**.
      
[Home](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki)
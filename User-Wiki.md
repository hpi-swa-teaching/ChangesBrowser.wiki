# Welcome to the User Wiki of our Changes Browser!

This wiki explains how to use all functions of our tool.

## General Explanations 

* **left list in our Tool:**
The left list in our tool shows all snapshots or quits ever performed by this image. We import them from the changefile of this image.

* **snapshot entry:**
A snapshot entry saves the state of the image at a fixed moment. If you select a snapshot in our tool you can see all changes, which are made to the image since the moment the selected snapshot was taken. You can create snapshots manually by selecting the "_save_" command in the world menu.

* **quit entry:**
A quit entry does have the same functionality like a snapshot. The name is different because it was created with the "_save and quit_" command in the world menu.

* **right list in our Tool:**
The right list in our tool shows all changes to methods and "_do it_" entries, which were created since the moment the snapshot was taken.

* **"_method: method x_" entry:**
This entry in a snapshot shows a change to the method x. If you select this entry on the right list of our tool, you can see which changes were made in the workspace at the bottom.

* **"_do it:_" entry:**
This entry appears every time you perform an action with the "-do it_" command in the image. It can help to find the change to a method you search, but is not relevant for your usage of the Changes Browser tool.

* **bottom workspace:**
The workspace at the bottom of our tool window shows the changes, which are made to method x in a selected "_method: method x_" entry.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

## How to use our filters

* _all_: shows every entry made in the changelog since moment of selected snapshot
* _no doIt_: every doIt-entry is removed from the right list
* _method_: only method-entries are shown in the right list
* _selected Snapshot_: the right list only shows the entries made since the selected snapshot till next snapshot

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
3. Insert the name of the method in the window.
4. You can see now all snapshots, which includes somewhere the string you inserted before.
5. You just have to search manually the snapshots for the state of the method you want.
6. Select the "_method: method x_" entry and push the "_restore selected changes_" button.
7. Selected methods are now reset to the selected implementation.
8. Click "_Reset search_" button, which replaced "_Search image states_" button.

Also you can still restore the changes at the methods with the old recover changes tool.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

##Reset the image to an earlier state
**Problem:**
You made several changes to the image and notice that you screwed it all up. 

Would it not be nice if you could select an earlier image state and restore every change made since this moment? It would be so we made it possible. Thereby, methods and classes are restored or deleted, so you will get exactly the same image as it was at this moment.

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
3. Enter the time you want to reset to, the format is '21 June 2016 2:29:00 pm'.
4. Click "_reset to selected time_".
5. Enjoy your new "old" image.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

##Restore all unsaved changes
**Problem:**
You worked hours and hours on your super nice new squeak tool/program. You close your image and then remember....you forgot to save. All your changes are deleted.

You can restore all changes which are not saved in the image by executing these steps:

1. Open our tool.
2. Just click "_recover changes_" button.
3. All changes which were done, but not saved to the image, are recovered.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)


These were the core functions of our tool. We hope that it will simplify your usage of Squeak and spare moments of frustration and sadness. If you are interested in the way our tool works just take a look at our **[Developer Wiki](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/Developer-wiki)**.
      
[Home](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki)
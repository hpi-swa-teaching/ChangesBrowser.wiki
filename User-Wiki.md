## Welcome to our User Wiki!

This wiki is used to explain you how to use all functions of our tool.

### Genereal Explanations 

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
This entry appearce every time you perform an action with the "-do it_" command in the image. It can help to find the change to a method you search, but is not relevant for your usage of the Changes Browser tool.

* **bottom workspace:**
The workspace at the bottom of our tool window shows the changes, which are made to method x in a selected "_method: method x_" entry.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

### Reset a method to an earlier version
* **Problem:**
You made changes to a method and notice now, that you made a huge Mistake. You want to restore the changes to the method.


You **do** know the date and time you implemented the state of the method, you want to be restored, do the followering steps:

1. open our Changes Browser
2. select the snapshot, which was taken before you implemented the method in the way you want it to be restored
3. select the "_method: method x_" - entry on the right side (multiselection is possible if u want to restore several methods)
4. click "_restore selected changes_" button
5. selected methods are now reset to the selected implementation

You **do not** know the date and time you implemented the state of the method, you want to be restored, do the followering steps:

1. open our tool
2. click "_search image states_" button
3. insert the name of the method in the window
4. you can see now all snapshots, which includes somewhere the string you inserted before
5. you just have to search manually the snapshots for the state of the method you want
6. select the "_method: method x_" entry and push the "_restore selected changes_" button
7. selected methods are now reset to the selected implementation
8. click "_Reset search_" button, which replaced "_Search image states_" button

Also you can still restore the changes at the methods with the old recover changes tool.

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

###Reset the image to an earlier state
**Problem:**
You made several changes to the image and now notice, that you screwed it all up. 

Would it not be nice if you could select an earlier image state and restore every change made since this moment? It would be so we made it possible. Thereby methods and classes are restored or deleted, so you will get exactly the same image as it was at this moment.

Execute the followering steps:

1. open our tool
2. select the snapshot you want to be restored
3. click "_reset to selected imgage state_"
4. enjoy your new "old" image

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

###Reset the image to an exactly choosen time
**Problem:**
You want to undo all changes you made since an exactly choosen time.

Execute these steps:

1. open our tool
2. click "_reset to time_" button
3. enter the time you want to reset to, the template is '21 June 2016 2:29:00 pm'
4. click "_reset to selected time_"
5. enjoy your new "old" image

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

###Restore all unsaved changes
**Problem:**
You worked hours and hours on your super nice new squeak tool/programm. You close your image and then remember....you forgot to save. All your changes are deleted.

You can restore all changes, which are not saved in the image by executing these steps:

1. open our tool
2. just click "_recover changes_" button
3. all changes, which were done, but not saved to the image are recovered

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)


These were the core functions of our tool. We hope that it will simplify your yousage of squeak and spare moments of frustration and sadness. If you are interested in the way our tool works just take a look at our **[Developer Wiki](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/Developer-wiki)**.
      
[Home](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki)
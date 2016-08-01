#Welcome to the Developer Wiki for our Changes Browser Tool!

## How to use Changes Browser in your squeak image:

1. Clone this repository: _https://github.com/HPI-SWA-Teaching/SWT16-Project-09.git_
2. Open the Monticello browser in your squeak image
3. Push "_+reposit_"-button
4. Select "_filetree://_"
5. Go to the path where you cloned the repository and select the subdirectory called "_packages_"
6. Open the created repository in the Monticello browser
7. Load "_BaselineOfChanges_", "_Changes-Core_" and "_Changes-Tests_" in your squeak image
8. Open our Changes Browser by "do it" `CHBrowser open` in workspace

##CHBrowser

CHBrowser implements the user interface of our tool. The following methods or method-categories provide the main-functionality:

* _open_ on class side: creates new toolbuiler instance, which will be used to create our Changes Browser
* methods from _building_ - category: these methods will manipulate the toolbuilder instance to contain all tools we need (lists, buttons with functionality)
* _intialize_: while the CHBrowser is initialized, he gets a new instance of CHBrwoserlogic assigned
* methods from _button actions_ - category: they call the functionalities from the CHBrowserLogic for every button
* methods from _filtering_ - category: provide filterfunctions for the list of entries from a snapshot

[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

##CHBrowserLogic

CHBrowserLogic implements the logic functionalities for our CHBrowser. The following methods or categories provide the main-functionalities:

* _initialize_: initializes the CHBrowserLogic, therefore it passes the instance variables and creates new instance of CHChangeListModel
* methods from _loading_ - category: loads all imagestate entries from changelog file and provides search function for these entries
* methods from _updating_ - category: provide functionality to refresh and update the imagestate list
* **all reset methods will soon be added here**



[Start of Page](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)

##CHChangeListModel

CHChangeListModel provides same functionalities as the old changeList class from the old recover changes tool. Instead of opening a list it contains the changeRecords of the changesFile and give access to them. So no GUI anymore - that's why we call it -Model. The following methods provide the main-functionalities:

* _initialize_: initializes the instance variables as OrderedCollections and the filter mode
* _buildNewDisplayList_: writes the changerecord entries from the changesfile, which passes the choosen filter in the OrderedCollection displayList

##CHImageStateListModel



[Home](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki)

[Home](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki)
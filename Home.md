# Welcome to the Changes Browser wiki!

The Changes Browser tool can be used to undo several changes on methods or classes in your squeak image and is planned to substitute or supplement the existing recover changes tool.

### How can you use our Changes Browser in your squeak image:

1. clone this repository: _https://github.com/HPI-SWA-Teaching/SWT16-Project-09.git_
2. open the monticello browser in your squeak image
3. push "_+reposit_"-button
4. select "_filetree://_"
5. go to the path where you cloned the repository and select the subdirectory called "_packages_"
6. open the created repository in the monticello browser
7. load "_BaselineOfChanges_", "_Changes-Core_" and "_Changes-Tests_" in your squeak image
8. open our Changes Browser by "do it" `_ChangesBrowser open_` in workspace


For more information we provide to different wikis:
* one for **[Users](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)**, where we explain how and in which cases you can use our tool
* one for **[Developers](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/Developer-wiki)**, where you will find several implementation details and explanations.
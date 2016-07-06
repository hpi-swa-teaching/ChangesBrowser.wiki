# Welcome to the Changes Browser wiki!

There are two different wikis: one for users and one for developers.

## User wiki
The Changes Browser tool can be used to undo several changes in your squeak image and is planned to substitute or supplement the recover changes tool. The following steps have to be executed to be able to use our tool:

1. clone this repository: _https://github.com/HPI-SWA-Teaching/SWT16-Project-09.git_
2. open the monticello browser in your squeak image
3. push _+reposit_ button
4. select _filetree://_
5. go to the path where you cloned the repository and select the subdirectory called _packages_
6. open this repository in the monticello browser
7. load _BaselineOfChanges_, _Changes-Core_ and _Changes-Tests_ in your squeak image
8. open our Changes Browser by "do it" _ChangesBrowser open_ in workspace

### How do I reset methods after I changed them?
You implemented a new method and saved the image. 
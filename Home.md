# Welcome to the ChangesReloaded Wiki!

Squeak's built-in "Recover Changes" tool (which can be found in <kbd>Extras</kbd> > <kbd>Recover Changes</kbd>) is really powerful.
But it's pretty complicated, so the ChangesReloaded project attempts to create a tool that can be used to recover or undo changes to methods or classes in your Squeak image. It's planned to substitute or supplement the existing Recover Changes tool.

Most people encounter the "Recover Changes" tool when their image crashed and they want to recover the lost changes. That's why, for now, the ChangesReloaded Browser focuses on this use case and simply offers a button to go back to the original tool when needed.

## How to use Changes Browser in your squeak image:

1. Clone this repository: _https://github.com/HPI-SWA-Teaching/SWT16-Project-09.git_
2. Open the Monticello browser in your squeak image
3. Push "_+reposit_"-button
4. Select "_filetree://_"
5. Go to the path where you cloned the repository and select the subdirectory called "_packages_"
6. Open the created repository in the Monticello browser
7. Load "_BaselineOfChanges_", "_Changes-Core_" and "_Changes-Tests_" in your squeak image
8. Open our Changes Browser by "do it" `CHBrowser open` in workspace


For more information we provide different wikis:
* For **[Users](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/User-Wiki)**, where we explain how and in which cases you can use our tool. This is the wiki to go if you don't want to know how our tool works but still want to use it.
* For **[Developers](https://github.com/HPI-SWA-Teaching/SWT16-Project-09/wiki/Developer-wiki)**, where you will find several implementation details and explanations. This is the wiki to go if you want to understand how our tool works.
# Welcome to the ChangesReloaded Wiki!

Squeak's built-in "Recover Changes" tool (which can be found in <kbd>Extras</kbd> > <kbd>Recover Changes</kbd>) is really powerful.
But it's pretty complicated, so the ChangesReloaded project attempts to create a tool that can be used to recover or undo changes to methods or classes in your Squeak image. It's planned to substitute or supplement the existing Recover Changes tool.

Most people encounter the "Recover Changes" tool when their image crashed and they want to recover the lost changes. That's why, for now, the ChangesReloaded Browser focuses on this use case and simply offers a button to go back to the original tool when needed.

---

This repository contains two sub-projects:

* The first attempt at a browser, the `CHBrowser`, located in the `Changes` package.
* The second attempt at a browser, the `CRBrowser`, located in the `ChangesReloaded` package.

## Why did we rewrite the browser?

The design of the first tool is confusing to users. In user studies, we discovered that users simply want a list of all changes, possibly enhanced with some powerful filter options. There's no need to divide them into multiple image states.
For the design, we were inspired by the Git Browser. Instead of selecting changes by clicking on them, we have an extra "pick/unpick" button for that, so you can select and view changes without changing the selection.

## Wiki for the `CHBrowser`

* For users, the [CHBrowser – User Wiki](https://github.com/hpi-swa-teaching/ChangesBrowser/wiki/CHBrowser-%E2%80%93-User-Wiki) explains how and in which cases you can use the `CHBrowser`. This is the wiki to go if you don't want to know the `CHBrowser` works but still want to use it.
* For developers, the [CHBrowser – Developer Wiki](https://github.com/hpi-swa-teaching/ChangesBrowser/wiki/CHBrowser-%E2%80%93-Developer-Wiki) explains where you will find several implementation details and explanations. This is the wiki to go if you want to understand how the `CHBrowser` works.
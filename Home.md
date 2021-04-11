# Welcome to the ChangesReloaded Wiki!

Squeak's built-in "Recover Changes" tool (which can be found in <kbd>Extras</kbd> > <kbd>Recover Changes</kbd>) is really powerful.
But it's pretty complicated, so the ChangesReloaded project attempts to create a tool that can be used to recover or undo changes to methods or classes in your Squeak image. It's planned to substitute or supplement the existing Recover Changes tool.

---

This repository contains two sub-projects:

* The first attempt at a browser, the `CHBrowser`, located in the `Changes` package. _(Legacy)_
* The second attempt at a browser, the `CRBrowser`, located in the `ChangesReloaded` package.

Both projects try to facilitate the workflow of the default "Recover Changes" tool. Most people encounter the "Recover Changes" tool when their image crashed and they want to recover the lost changes. The first attempt still offers a lot of features and is quite complicated for this most frequent use case. The ChangesReloaded Browser (`CRBrowser`) focuses on this use case and offers a button to go back to the `CHBrowser` if more features are needed.

Yet, both projects are very distinct, regarding user experience and code base. `CRBrowser` is the more recent tool that wraps a the System's changes functionality (see package `System-Changes`) to facilitate its use. `CHBrowser` was developed before, but not continued.

## Why did we rewrite the `CHBrowser`?

The design of the `CHBrowser` is confusing to users. In user studies, we discovered that users simply want a list of all changes, possibly enhanced with some powerful filter options. There's no need to divide them into multiple image states.
For the design, we were inspired by the Git Browser. Instead of selecting changes by clicking on them, we have an extra "pick/unpick" button for that, so you can select and view changes without changing the selection.

On the technical side, the `CHBrowser` does not fix the lacking seperation of concerns introduced by the "Recover Changes" tool. See [`ChangeList` > Critics](https://github.com/hpi-swa-teaching/ChangesBrowser/wiki/ChangeList) for details. The `CRBrowser` introduces a separation on a higher level, which makes it easier to extend.

## About this Wiki

There is no specific documentation for the `CRBrowser`, apart from the README in the repository and this page. Instead, one focussed on the documentation of the Squeak Internals regarding changes, like `ChangeList`, `ChangeRecord` and the general workflow of how changes are handled in Squeak, since this is what `ChangesReloaded` wraps around. These pages are helpful to provide basic knowledge if you want to get started at continuing development of `ChangesReloaded`.

Then, there is a separate (legacy) documentation of the `CHBrowser`:  
* For users, the [CHBrowser – User Wiki](https://github.com/hpi-swa-teaching/ChangesBrowser/wiki/CHBrowser-%E2%80%93-User-Wiki) explains how and in which cases you can use the `CHBrowser`. This is the wiki to go if you don't want to know the `CHBrowser` works but still want to use it.
* For developers, the [CHBrowser – Developer Wiki](https://github.com/hpi-swa-teaching/ChangesBrowser/wiki/CHBrowser-%E2%80%93-Developer-Wiki) explains where you will find several implementation details and explanations. This is the wiki to go if you want to understand how the `CHBrowser` works.
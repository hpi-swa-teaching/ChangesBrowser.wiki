Changes are an integral component in Squeak, so we'll try to give you a quick overview of how changes in Squeak work and how our project is integrated into the Squeak system as a whole.

First of all, what are _changes_, and can you eat them?

In software development, it's often common to save the changes done to some data instead of (or as well as) changing the data itself.
This automatically gives you a log of what happened and thus the ability to do rollbacks or revisit what happened.
Git works this way, databases often work with Write-Ahead-Logs, and Squeak, too, saves the current state of the image as well as a log of changes.

In your Squeak root folder, you probably have a `<name>.app` directory, which contains many files, including these interesting ones:

- `Contents/Resources/<name>.image`: The actual, current image state.
- `Contents/Resources/<image name>.sources`: A file containing all the changes that make up the image itself.
- `Contents/Resources/<name>.changes`: A changes file containing all the changes that you did since the image was installed. This is the most important file to the ChangesReloaded Browser, so we'll just call it _Changes File_ from now on.

If you do anything worthwhile in your image, like changing some code or executing `2 + 3` in a workspace, you'll see that these things get appended to the end of the Changes File. And that happens immediately, even before you actively save your image ("save" as in going to the top-left corner of your image and clicking "Save").

That's important to the ChangesReloaded Browser because it can use the Changes File to recover changes that happened before the image crashed.
Here's an attempt at an overview:

![here's how it works](https://user-images.githubusercontent.com/8601189/88043333-99b64100-cb4d-11ea-93a1-dc8b28d23bd4.png)

When talking about the concept of "changes", many classes are actually involved, some of which are pretty integral to Squeak itself:

- `SystemChangeNotifier`: When you make a change, several things happen. In all of them, the `SystemChangeNotifier` is notified and notifies all the objects that are interested in changes that happened. The `GitBrowser`, `SystemBrowser` etc. all notify the `SystemChangeNotifier` to change code.
- `ChangeSet`: Code that changes also ends up in a `ChangeSet`. We're not completely sure, but we think it was a way of exchanging changes with other people. You could add changes to the `ChangeSet`, then give the `ChangeSet` to other people via serializing it to a file, and they could load the `ChangeSet` into their image to get your programs. This is an ancient relict from the time of mailing lists and it's probably not relevant to you at all, but it's interesting to know in case you ever stumble upon that class.
- `ChangeRecord`: A representation of a change in the Changes File. Pretty important to you. [Read more](https://github.com/hpi-swa-teaching/ChangesBrowser/wiki/ChangeRecord)
- `ChangeList`: A class that can deserialize the Changes File into `ChangeRecord`s. Also pretty important. [Read more](https://github.com/hpi-swa-teaching/ChangesBrowser/wiki/ChangeList)
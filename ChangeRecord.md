# What is a `ChangeRecord`?
A `ChangeRecord` represents a single change or a 'do-it' in Squeak. A `ChangeRecord` is created after every change in the system, like saving a method, renaming a package, removing a class and even a 'do-it' creates such a `ChangeRecord`.

When it is created, a textual form (a string representation) of it is appended to the `ChangeFile`.

# What types can a `ChangeRecord` have?
The type of the `ChangeRecord` is saved as a symbol in the instance variable type.

There exists serveral types to represent serveral changes in the image:
* `method`: The change which is represented is a change on a method. This could be changing the implementation, creating it, changing the timeStamp...
* `classComment`: Represents a class comment.
* `doIt`: Could represent nearly everything else, like a SNAPSHOT, QUIT, removing a class, ...

The most important doIts:
* `SNAPSHOT`: Represents a special entry in the `ChangesFile`. It isn't a snapshot as known as in database systems, it is only an entry, to make the navigation to the user easier. The functionality to reset to an image state, represented by a `SNAPSHOT` hadn't exist before our project.
* `QUIT`: Represents the end of a session (the user closes the image)
* "remove Class": Whenever a class is removed, a `ChangeRecord` is created which starts with: "Smalltalk removeClassNamed:"
* "Subclass": Whenever you create or modify a subclass, a `ChangeRecord` with the following begin is created: "Superclass subclass: #Subclass"
* "removeSelector": Whenever a method (selector) is removed from a class, a `ChangeRecord` with the following content is created: "Class removeSelector: #selector"

# What is saved in a `ChangeRecord`?
Every `ChangeRecord` saves its position in the `ChangeFile` (in 'position') and the `ChangeFile` (in 'file')
That other information depends on its type:
* `method` and `classComment` always save a timeStamp (time and date) and the author (initials) in the instance variable 'stamp'
* `method` and `classComment` always save their corresponding class in the instance variable 'class'
* `method` and `classComment` always save a meta-info (whether they are meta) in 'meta'
* `method` saves the category of the method in 'category'
* for `classComment` and `doIt` is this always `nil`
* for `doIt` the instance variables 'class', 'category', 'meta' and 'stamp' are usually `nil`
* `doIt` usually doesn't saves a timeStamp, but in `QUIT` and `SNAPSHOT` entries the time is encoded in the textuale representation. You can get it, by calling `CHChangesBrowserLogic extractTimeStampFrom:` and passing the `ChangeRecord`

# How one can ue a `ChangeRecord`?
You can call `fileIn` on it, to load it and its change into the image.
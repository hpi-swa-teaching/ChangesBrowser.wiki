# What is a `ChangeRecord`?
A `ChangeRecord` represents a single change or a 'do-it' in Squeak. A `ChangeRecord` is created after every change in the system, like saving a method, renaming a package, removing a class and even a 'do-it' creates such a `ChangeRecord`.

When it is created, a textual form (a string representation) of it is appended to the `ChangeFile`.

# What types can a `ChangeRecord` have?
The type of the `ChangeRecord` is saved as a symbol in the instance variable type.

There exists serveral types to represent serveral changes in the image:
* `method`: The change which is represented is a change on a method. This could be changing the implementation, creating it, changing the timeStamp...
* `classComment`: Represents a class comment.
* `doIt`: Could represent nearly everything else

# What is saved in a `ChangeRecord`?
That the
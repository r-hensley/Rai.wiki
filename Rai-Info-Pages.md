### Levenshtein Distance 
In the edits module, there's an option for "Levenshtein Distance". This is a number which shows the distance between two strings (=it shows how different they are). For example, the distance between `hello` and `helo` is `1`, while the distance between `hello` and `h` is `4`. Any edits below this distance threshold will *not* be logged. This is to avoid logging simple typo fixes like `OH thanks!` --> `Oh thanks!`. If you set this to `0`, it will log all edits.

### Invite Tracking
In the joins module, this is an option to track which invite links people use when they enter a server. Due to the way Discord permissions work, using this feature requires you to give the `Manage Server` permission to Rai in order to view the list of invite links. 

### Readdition of previous roles
In the joins module, this is an option which will save the roles people had when they leave the server, and then give it back to them when they rejoin. The roles that have been added will be shown if you have `joins` logging enabled.
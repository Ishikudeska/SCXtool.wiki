# Notes: `resources`

The comments that used to sit in the source files of `resources`, moved here when the code dropped comments. Each note links to the line it annotated in commit [`779d097`](https://github.com/Ishikudeska/SCXtool/tree/779d09797a25c66e86f745a649dd7f033040b7df), the last version with comments in the code.

## `tutorial.json`

**[Line 2](https://github.com/Ishikudeska/SCXtool/blob/779d09797a25c66e86f745a649dd7f033040b7df/resources/tutorial.json#L2)** · `_comment` field

The guided tour. Each step names the page to show ('' keeps the current one) and the objectName of the item to spotlight ('' for none). Order here is tour order. Translations override title/description with tutorial.&lt;id>.title / .description in their ui.json. {app} is the app's name. Allowed side values: above, below, left, right, auto.

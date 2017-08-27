# **Error Checking**

Terraria Item Modifier is designed to output any XML related erros when they occur. Usually the error will be with XML being improperly formatting. Errors are saved to the <u>ItemModificationErrorLog.txt</u> file in your Terraria folder. They are labeled by the time and list a message that may help discern the reason for the error.

## Common Errors
Most likely, one of the following reasons is why you're not getting the intended results.

### XML Issues
* A tag isn't properly closed either due to incorrect name or just plain missing. You may have forgotten the `/`.
* A tag is closed in the incorrect order.
* A comment is never closed or has a closing but is never opened.
* Invalid characters inside an element. (Remember to use escape characters)

### Other Issues
* The element variable name is incorrect.
* The element variable inner text could not be parsed.
* The item ID is incorrect.
* An element with the same item ID is listed more than once.

***

### Previous: [[How to Modify Items]]
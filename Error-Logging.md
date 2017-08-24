# **Error Logging**

Terraria Item Modifier is designed to silently fail when there's an error. Usually the error will be with XML being improperly formatting. Errors are saved to the *ItemModificationErrorLog.txt* file in your Terraria folder. They are labeled by the time and list a message that may help discern the reason for the error.

### Warning

Terraria Item Modifier does not perform any error logging or error checking for setting item variables to something considered invalid by Terraria. Setting variables to an invalid value is highly likely to crash the game or cause unforeseen consequences.
# Static Methods

## BlatherInstance.Get(string key)
Gets a new instance for the given key.


# Dynamic Methods

## BlatherInstance SetContent(string variable, string content)
Sets the variable to a string value.
Returns itself.

## BlatherInstance SetContent(string variable, int content, string format = "N0")
Sets the variable to an integer value.
Returns itself.

## BlatherInstance SetContent(string variable, string content, string format = "N2")
Sets the variable to a float value.
Returns itself.

## BlatherInstance SetContent(string variable, bool content
Sets the variable to the specified content.
Returns itself.

## BlatherInstance SetContent(string variable, BlatherInstance content)
Sets the variable to another BlatherInstance.
Returns itself.

## BlatherContent GetContent(string variable)
Gets a BlatherContent to be updated outside 

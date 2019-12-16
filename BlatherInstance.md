# Usage
To user an instance, you need to retrieve it. You can specify the container it is in or dont specify a container. If no container is specified the default container will be used.
```csharp
BlatherInstance instance = BlatherInstance.Get(string key)
instance.SetContent("Highscore", 55).SetContent("Player", Player.Name);
BlatherContent highscoreContent = instance.GetContent("Highscore");

// Attach to a TextMeshPro Element or a Text Element
instance.Attach(this.GetComponent<TMP_Text>());
instance.Attach(this.GetComponent<UI.Text>());

// update a content value:
highscoreContent.Value = 1024;
```

# Methods
## Static Methods

### BlatherInstance.Get(string key)
Gets a new instance for the given key.


## Dynamic Methods

### BlatherInstance SetContent(string variable, string content)
Sets the variable to a string value.
Returns itself.

### BlatherInstance SetContent(string variable, int content, string format = "N0")
Sets the variable to an integer value.
Returns itself.

### BlatherInstance SetContent(string variable, string content, string format = "N2")
Sets the variable to a float value.
Returns itself.

### BlatherInstance SetContent(string variable, bool content
Sets the variable to the specified content.
Returns itself.

### BlatherInstance SetContent(string variable, BlatherInstance content)
Sets the variable to another BlatherInstance.
Returns itself.

### BlatherContent GetContent(string variable)
Gets a BlatherContent.
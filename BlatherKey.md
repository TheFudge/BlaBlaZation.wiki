The BlatherKey ist used to store the translation informations and translate the texts.
# Methods
## Static Methods

### BlatherKey.Get(string key)
Gets the BlatherKey for the given string.

### BlatherInstance BlatherKey.Instance(string key)
Gets a new instance, but shorter.


## Dynamic Methods
### BlatherInstance GetInstance()
Gets a new instance. Instances hold the specific informations about a key and its content.
```csharp
BlatherKey key = BlatherKey.Get("TestKey");
BlatherInstance instance = this.GetInstance();
```
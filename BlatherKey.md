The BlatherKey ist used to store the translation informations and translate the texts.
# Static Methods
## BlatherKey.Get(string key)
Gets the BlatherKey for the given string.
## BlatherInstance BlatherKey.Instance(string key)
Gets a new instance, but shorter.
# Instance Methods
## BlatherInstance GetInstance()
Gets a new instance. Instances hold the specific informations about a key and its content.
`
BlatherKey key = BlatherKey.Get("TestKey");
BlatherInstance instance = this.GetInstance();
`
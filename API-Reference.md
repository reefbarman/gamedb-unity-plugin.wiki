# WIP: API Reference

* [Generated Classes](#generated-classes)
    - [GameDB](#gamedb-class)
    - [Table](#table-class)
    - [Row](#row-class)
* [GameDBLibrary](#gamedblibrary)
    - [BinaryGameDB](#binarygamedb-class)
    - [JsonPatch](#jsonpatch-class)
    - [Utils](#utils-class)

## Generated Classes

### GameDB Class
The GameDB class is the top level class providing access to the data within your gameDB. It provides accessors for each table defined as well as various convenience methods for loading the data at runtime.

#### Properties ####

> The GameDB class has public properties for each of the tables within your gameDB. The accessors will provide an instance of the table class (see below for more info) for you table. This table class then provides the ability to get a row or the entire table to iterate over  
> ***@return {{TableType}}*** - Returns an instance of a table of type _TableType_ ie. LootTable

***{{TableType}} {{TableName}}Table*** *(ie. public LootTable LootTable)*

> OnDBLoaded is a callback triggered whenever the gameDB has been loaded or imported. This includes from initial load/import, from reloading via the GameDB Editor Window or OTA&ast; (Over The Air) updates  
> &ast; Pro version only

***Action OnDBLoaded***

> ScopeName is a string representing the Scope Name set when creating the gameDB  
> ***@return string***

***string ScopeName***

> Name is a string representing the name given to the instantiated instance of this gameDB on construction  
> ***@return string***

***string Name***

#### Methods ####

> GameDB constructor  
> ***@param string name*** - A string representing the name of this particular instance of the gameDB. Used to identify the gameDB in the GameDBEditor window during play mode.

***GameDB(string name)***


> Load (Free version) will take a path to a TextAsset in a Unity Resources folder and load the gameDB from that.  
> ***(Free version only)***  
> ***@param string path*** - A path to a TextAsset in a Unity Resources folder.  
> ***@param bool notify*** - true/false for whether to trigger the OnDBLoaded callback. (defaults to true)   
> ***@return Exception*** - returns an exception if the gameDB failed to load. null if successful.    

***Exception Load(string path, bool notify = true)***

> Load (Pro version) will take a path to a TextAsset saved as .bytes in a Unity Resources folder and load the gameDB from that.  
> ***(Pro version only)***  
> ***@param string path*** - A path to a Binary TextAsset in a Unity Resources folder.  
> ***@param bool notify*** - true/false for whether to trigger the OnDBLoaded callback. (defaults to true)    
> ***@param bool binary*** - true/false for whether the gameDB to load is binary serialized. (defaults to false)    
> ***@param string key*** - A string representing a strong key to use for decryption, it should be the same used to create the binary. gameDB.  
> (defaults to null, needs to be set if binary == true)  
> ***@param string salt*** - A string representing a strong salt to use for decryption, it should be the same used to create the binary gameDB.  
> (defaults to null, needs to be set if binary == true)  
> ***@return Exception*** - returns an exception if the gameDB failed to load. null if successful.     

***Exception Load(string path, bool notify = true, bool binary = false, string key = null, string salt = null)***

> Import will take json string a load the gameDB from it.  
> ***@param string jsonData*** - A string in json format.  
> ***@param bool notify*** - true/false for whether to trigger the OnDBLoaded callback. (defaults to true)  
> ***@return bool*** - true/false for whether the gameDB was loaded successfully.  

***bool Import(string jsonData, bool notify = true)***

> ImportFromServer will check the gameDB server for an update to the gameDB and download and load that otherwise it will try to load a cached version of an earlier download gameDB or one packaged with the app. (More info here) TODO  
> ***(Pro version only)***  
> ***@param string serverHost*** - A string representing a URL to a gameDB server.  
> ***@param string downloadHost*** - A string representing a URL to the download host to use.  
> ***@param string gameDBPath*** - A path to a TextAsset in a Unity Resources folder.   
> ***@param bool binary*** - true/false for whether the TextAsset is a binary gameDB.  
> ***@param string tag*** - A string representing a tag to identify a particular iteration of a gameDB. Recommended value is a version string for the app or similar.   
> ***@param string key*** - A string representing a strong key to use for decryption, it should be the same used to create the blob.  
> ***@param string salt*** - A string representing a strong salt to use for decryption, it should be the same used to create the blob.  
> ***@param string userID*** - (not in use) A string representing a userID used for A/B testing.   
> ***@param Action<Exception> onImport*** - a callback on import when the process is complete either returning null or an exception if something went wrong.  
> ***@return RequestUpdater*** - returns a RequestUpdater that is used to pump the update loop for the underlying network connection. will return null if an error occurred before the network connection.

***RequestUpdater ImportFromServer(string serverHost, string downloadHost, string gameDBPath, bool binary, string tag, string key, string salt, string userID, Action<Exception> onImport = null)***

### Table Class
A Table class is generated for every table in your gameDB. These generally are name {{TableName}}Table ie. LootTable. The Table class provides accessors for the rows in the table.

> GetByKey will take a key of the defined type such as a string and return an instances of the row (if found) matching that key.  
> ***@param {{KeyType}} key*** - A key of the configured type, generally a string representing the key or table reference or an enum.  
> ***@return {{RowType}}*** - returns an instance of the row or null if not found.  

***{{RowType}} GetByKey({{KeyType}} key)*** (ie. public Loot GetByKey(string key))

> GetRows will return a Dictionary keyed by KeyType and with values representing each of the rows in the table.  
> ***@return Dictionary<string, {{RowType}}>*** - returns a dictionary representing the table  

***Dictionary<string, {{RowType}}> GetRows()*** (ie. public Dictionary<string, Loot> GetRows())

### Row Class
A Row class is generated for each table in your gameDB. Named like {{TableName}} (ie. Loot) these provided accessors for every field contained within the table. A single instance of a Row class represents a single row in your table.

> The field val accessor will return a value of a particular field in your table of the type defined when creating the field. Fields of type string, int, bool, float & enum will have an accessor like this.  
> ***@return {{Type}}*** - returns the value for a particular field in the row  

***{{Type}} {{FieldName}}Val*** (ie. public Days DayVal)

> Field accessors for a Field of type _Table Reference_ provide two different accessors to get the raw key value or the linked row instances. This accessor return the key to the linked table.  
> ***@return {{KeyType}}*** - returns a value of KeyType allowing you to do GetByKey lookups on the associated table.

***{{KeyType}} {{FieldName}}KeyVal*** (ie. public string LootKeyVal)

> The second accessor for a Field of type _Table Reference_ provides the actual instance of the linked row.   
> ***@return {{RowType}}*** - returns an instance of the linked row in the associated table.

***{{RowType}} {{FieldName}}Val*** (ie. public Loot LootVal)

> Field accessors for a Field of type _Prefab_ provide two different accessors to get the path value or a resource loaded instance of the prefab.  This accessor provides the path to the asset in the resources folder.  
> ***@return string*** - returns a string representing the path to use when doing Resource.Load().

***string {{FieldName}}PathVal*** (ie. public string AssetPathVal)

> The second accessor for a Field of type _Prefab_ provides a Resource.Load()'ed UnityEngine.Object instance to the prefab.  
***(Only available when generating classes for Unity)***  
> ***@return UnityEngine.Object*** - returns an instance of the loaded prefab.

***UnityEngine.Object {{FieldName}}Val*** (ie. public UnityEngine.Object AssetVal)

## GameDBLibrary

### BinaryGameDB class
The BinaryGameDB class is provided as a utility for working with binary blobs (more info here) TODO. This is provided to allow advanced handling of your data, on top of other methods provided.  
***(Pro version only)***

> Serialize will take some json and convert it to a secure binary blob.  
> ***@param string json*** - A string to be converted to a binary blob.  
> ***@param string key*** - A string representing a strong key to use for encryption, recommended length 16 or more characters.  
> ***@param string salt*** - A string representing a strong salt to use for encryption, recommended length 16 or more characters.  
> ***@return byte[]*** - A byte array of the raw bytes representing the binary blob.

**byte[] Serialize(string json, string key, string salt)**

> Deserialize will take a previously converted binary blob and convert it back to a json string.  
> ***@param byte[] data*** - A byte array to be converted to string.   
> ***@param string key*** - A string representing a strong key to use for decryption, it should be the same used to create the blob.  
> ***@param string salt*** - A string representing a strong salt to use for decryption, it should be the same used to create the blob.  
> ***@return string*** - A string converted from the binary blob.

**string Deserialize(byte[] data, string key, string salt)**

***

### JsonPatch Class
The JsonPath class is provided as a utility for working with json files in the JSON Patch format <http://jsonpatch.com/>. This will apply a patch to a json file in order to patch one json file in an attempt to transform it into another.  
***(Pro version only)***

> Patch will take a json string and a JSON Patch formatted string and return the patched json  
> ***@param string originalJson*** - A json string to patch.  
> ***@param string patchJson*** - A json string in the JSON Patch format representing a diff between the two json files.  
> ***@return string*** - A patched json string.

***string Patch(string originalJson, string patchJson)***

### Utils Class
The Utils class provides various helper methods for working with the gameDBs and servers if you choose not to use the helper methods (such as ImportFromServer) on the GameDB class.  
***(Pro version only)***  

> GetChecksum will return a checksum string of the supplied bytes. Useful for checking if the json has changed between that stored on the server.  
> ***@param byte[] input*** - A byte array containing input data to create a checksum for.   
> ***@return string*** - A checksum of the supplied byte array.  

***string GetChecksum(byte[] input)***

> UrlCombine will combine to strings representing parts of a full URL, ie. "http://www.google.com" and "/testPath/test.html" which will result in "http://www.google.com/testPath/test.html".  

> ***@param string url1*** - A string representing the beginning of the URL to join.   
> ***@param string url2*** - A string representing the end of the URL to join.  
> ***@return string*** - A string representing the two join paths with path separators handled correctly.  

***string UrlCombine(string url1, string url2)***

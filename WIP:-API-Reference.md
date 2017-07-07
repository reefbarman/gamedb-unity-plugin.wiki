# WIP: API Reference

* [Generated Classes](#generated-classes)
    - [GameDB](#gamedb-class)
* [GameDBLibrary](#gamedblibrary)
    - [BinaryGameDB](#binarygamedb-class)
    - [JsonPatch](#jsonpatch-class)

## Generated Classes

### GameDB Class
The GameDB class is the top level class providing access to the data within your gameDB. It provides accessors for each table defined as well as various convenience methods for loading the data at runtime.

> Load will take a path to a TextAsset in a Unity Resources folder and load the gameDB from that.  
> ***@param string path*** - A path to a TextAsset in a Unity Resources folder  
> ***@return bool*** - true/false for whether the gameDB was loaded successfully  

***bool Load(string path)***

> LoadBinary will take a path to a TextAsset saved as .bytes in a Unity Resources folder and load the gameDB from that.  
> ***(Pro version only)***  
> ***@param string path*** - A path to a Binary TextAsset in a Unity Resources folder.  
> ***@param string key*** - A string representing a strong key to use for decryption, it should be the same used to create the blob.  
> ***@param string salt*** - A string representing a strong salt to use for decryption, it should be the same used to create the blob.  
> ***@return bool*** - true/false for whether the gameDB was loaded successfully

***bool LoadBinary(string path, string key, string salt)***

> Import will take json string a load the gameDB from it.  
> ***@param string jsonData*** - A string in json format.  
> ***@return bool*** - true/false for whether the gameDB was loaded successfully  

***bool Import(string jsonData)***

> ImportFromServer will check the gameDB server for an update to the gameDB and download and load that otherwise it will try to load a cached version of an earlier download gameDB or one packaged with the app. (More info here) TODO
> ***@param string serverHost*** - A string representing a URL to a gameDB server.  
> ***@param string downloadHost*** - A string representing a URL to the download host to use.  
> ***@param string gameDBPath*** - A path to a TextAsset in a Unity Resources folder.   
> ***@param bool binary*** - true/false for whether the TextAsset is a binary gameDB.  
> ***@param string tag*** - A string representing a tag to identify a particular iteration of a gameDB. Recommended value is a version string for the app or similar.   
> ***@param string key*** - A string representing a strong key to use for decryption, it should be the same used to create the blob.  
> ***@param string salt*** - A string representing a strong salt to use for decryption, it should be the same used to create the blob.  
> ***@param string userID*** - (not in use) A string representing a userID used for A/B testing

***void ImportFromServer(string serverHost, string downloadHost, string gameDBPath, bool binary, string tag, string key, string salt, string userID)***

TableAccessors

## GameDBLibrary

### BinaryGameDB class
The BinaryGameDB class is provided as a utility for working with binary blobs (more info here) TODO. This is provided to allow advanced handling of your data, on top of other methods provided.  
***(Pro version only)***

> Serialize will take some json and convert it to a secure binary blob  
> ***@param string json*** - A string to be converted to a binary blob  
> ***@param string key*** - A string representing a strong key to use for encryption, recommended length 16 or more characters  
> ***@param string salt*** - A string representing a strong salt to use for encryption, recommended length 16 or more characters  
> ***@return byte[]*** - A byte array of the raw bytes representing the binary blob

**byte[] Serialize(string json, string key, string salt)**

> Deserialize will take a previously converted binary blob and convert it back to a json string  
> ***@param byte[] data*** - A byte array to be converted to string   
> ***@param string key*** - A string representing a strong key to use for decryption, it should be the same used to create the blob  
> ***@param string salt*** - A string representing a strong salt to use for decryption, it should be the same used to create the blob  
> ***@return string*** - A string converted from the binary blob

**string Deserialize(byte[] data, string key, string salt)**

***

### JsonPatch class
The JsonPath class is provided as a utility for working with json files in the JSON Patch format <http://jsonpatch.com/>. This will apply a patch to a json file in order to patch one json file in an attempt to transform it into another.  
***(Pro version only)***

> Patch will take a json string and a JSON Patch formatted string and return the patched json  
> ***@param string originalJson*** - A json string to patch  
> ***@param string patchJson*** - A json string in the JSON Patch format representing a diff between the two json files  
> ***@return string*** - A patched json string

***string Patch(string originalJson, string patchJson)***
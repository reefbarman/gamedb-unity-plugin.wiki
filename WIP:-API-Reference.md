# WIP: API Reference

* [Generated Classes](#generated-classes)
* [GameDBLibrary](#gamedblibrary)
    - [BinaryGameDB](#binarygamedb)
    - [JsonPatch](#jsonpatch)

## Generated Classes

## GameDBLibrary

### BinaryGameDB Class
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

### JsonPatch
The JsonPath class is provided as a utility for working with json files in the JSON Patch format <http://jsonpatch.com/>. This will apply a patch to a json file in order to patch one json file in an attempt to transform it into another.  
***(Pro version only)***

> Patch will take a json string and a JSON Patch formatted string and return the patched json  
> ***@param string originalJson*** - A json string to patch  
> ***@param string patchJson*** - A json string in the JSON Patch format representing a diff between the two json files  
> ***@return string*** - A patched json string

***string Patch(string originalJson, string patchJson)***
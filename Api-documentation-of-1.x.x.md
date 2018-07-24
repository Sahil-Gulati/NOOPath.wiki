# NOOPath API Documentation.
<br/><br/><br/>


#### 1. Noopath.setPath(path)
> _This function will accept path as string. make sure this should be absolute path._

#### 2. Noopath.setIgnorePaths(paths[])

> _This function will accept array of paths where each path should be absolute path(String). It will add paths which you want to ignore while the creation of config object. This can be either directory or file. Note: Less paths less memory space._

#### 3. Noopath.setIgnoreExtensions(extension[])
> _This function will accept array of strings where each string should contain extension. Note: It should not contain `.` Use `extension` not `.extension`. This function will not allow module to add extensions to keys of config object._

#### 4. Noopath.getConfig()
> _This function will return file system in the form of an object._

#### 5. Noopath.getFromConfig(string)
> _This function will accept object oriented string path and return Object/String of path(s) on the basis of string used as input to the function._

#### 6. Noopath.load(filename)
> _This function will return complete filepath by digging inside complete config object. Input parameter filename should be an existing key, else it give false. Note: In case on multiple keys, It will return first encountered key within the object. It will work perfectly like a loader in case of unique filename._

#### 7. Noopath.loadByFilter(filename, filter_regex_string)
> _This function will return complete filepath by digging inside complete config object, but difference here is, It will gather all files with that name and return first matched filepath._

#### 8. Noopath.loadOrElse(...filenames)
> _This function will return first existing filename. We can pass variable no. of parameters to these functions. This function will sequencially check for each argument(filename)._

#### 9. Noopath.loadFromFolder(folder, filename)
> _(Added in v1.4.0) This function will help you retrieve filename on the basis of folder name and filename (both given as string)_<br/>
> _Note:_
> * `Parent folder can be at any level from bottom to top. Its not just stick to just parent folder.`

#### 10. Noopath.debug(bool)
> _(Added in v1.4.0) This function will help you get console logs for files loaded, filtered or retrieved through loading functions. It can be used for debugging purpose when you are not sure which file is loading._

#### 11. Noopath.getAll(filename)
> _It will return all filepaths by filename which can be gathered during filtering out._

#### 12 Noopath.clear()
> _(Added in v1.4.0) By default noopath holds first b structure retrieved and keep on performing loading, filtering operation on that particular object for preventing repeated calculations. There can be case when you want to re-retrieve folder structure within the running code. This will clear old object._<br/>
> _Note:_
> * `This function will clear previously obtained object. After cleaning object will re-initiated by reading folder structure again.`

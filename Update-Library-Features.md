The library feature is stored in the file `data/libraries.json`. The data is stored in as the object list format. Each object represents a library, and could have following properties.

| Properties              | Required? | Description                                                  |
| ----------------------- | --------- | ------------------------------------------------------------ |
| libname                 | Required  | Library name                                                 |
| url                     | Optional  | The link to the library                                      |
| function                | Optional  | The version check function, which will be invoked once the library is detected on the web page. |
| versionfile             | Optional  | A json file containing pTree information for library versions. If the version check function fails, the library version will be determined by pTree matching through this file. All version files are placed under `data/versions/`.|
| postfunction            | Optional  | The version post-check function. If both the version check function and the pTree matching fail, this function will be invoked. |
| feature1                | Required  | Feature to identify the library's existence. It is a property list, each list item represents a property path. e.g. ["core", "locale"] means `window.core.locale`. The library exists if all properties in the list are detected. |
| feature2, feature3, ... | Optional  | Optional more features. Sometimes, more than one feature is needed to identify a library, since the library structure changes a lot along with the version updating. The library exists if one of these features holds. |


Following is an example.

```(json)
{
    "libname": "core-js",
    "url": "https://cdnjs.com/libraries/core-js",
    "function": "test_corejs",
    "versionfile": "corejs.json",
    "postfunction": "post_test_corejs",
    "feature1": [["core", "locale"], ["core", "addLocale"]],
    "feature2": [["__core-js_shared__", "wks"], ["__core-js_shared__", "symbols"]]
},

```

The version check function (given in `function` field) and version post-check function (given in `postfunction` field) should be defined in the **VersionDetermine** class in `content_scripts/detect.js`. The function receives the `root` pointer as the argument. The version should be  returned as an instance of the **Version** class.

```(javascript)
test_corejs(root) {
    const core = root.core
    if (core) 
        return new Version([core.version])
    else
        return new Version([])   // unknown version
}
```
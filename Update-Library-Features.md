The library feature is stored in the file `data/libraries.json`. The data is stored in as the object list format. Each object could have following properties.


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

The `libname` field stores the library name. The `url` field stores the link to this library. `function` is an optional field
# Selection Path Syntax

To give a general idea, `yajs` selection path is heavly inspired on [jsonpath](http://goessner.net/articles/JsonPath/) while being a subset of it (i.e. not everything is supported).

* **Root Object**: Every `yajs` path starts with the `$` root object reference, for instance:

```bash
$ echo '{ "prop1": "value1" }' | yajs '$'
{"prop1":"value1"}
```

* **Path Separator**: Property path selections are separated by a `.`:

```bash
$ echo '{ "prop1": { "prop2": "nested" } }' | yajs '$.prop1.prop2'
"nested"
```

* **Array Values**: The syntax does not changes for an array value so a `.` should be used to address the properties of the object values (in contrast with `jsonpath` syntax):

```bash
$ echo '{ "prop1": [ { "prop2": "nested1" }, { "prop2": "nested2" } ] }' | yajs '$.prop1.prop2'
"nested1"
"nested2"
```

Note: this also means that there is no way to address an specific index inside an array.
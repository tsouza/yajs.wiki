# Input Formats

`yajs` will accept valid JSON as an input. It can either be a single root JSON object or a stream of newline delimited JSON objects.

## JSON (`application/json`)

The root object can either be:

* An object:

```json
{ "a": { "root": "object" } }
```

* An array:

```json
[ { "first": "object" }, { "second": "object" } ]
```

## Newline Delimited JSON (`application/ndjson`)

It can also process a stream of newlime delimited JSON objects:

```json
{ "a": { "root": "object" } }
[ { "first": "object" }, { "second": "object" } ]
{ "another": "object" }
```

## Triple Double-Quotes Syntax (experimental)

It also has (experimental) support for JSON objects with triple double-quotes such as:

```json
{ "string": """
  Some string with "quoted" stuff
"""}
```

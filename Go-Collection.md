# GoCollection Docs

Currently there is no brief docs for this module but here is some quickdocs for the gocollection core module!

## Structs

The struct which is returned by the Collection function!

```go
type CollectionConstructor struct {
	cache map[string]interface{}
}
```

A very basic dataset which consists of key and value fields!

```go
type Dataset struct {
	key   string
	value interface{}
}
```

## Methods

### Set

Sets a value for the key!

```go
func (self CollectionConstructor) Set(key string, value interface{})
```
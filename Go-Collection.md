# GoCollection Docs

Currently there is no brief docs for this module but here is some quickdocs for the gocollection core module!

## Structs

### CollectionConstructor

The struct which is returned by the Collection function!

```go
type CollectionConstructor struct {
	cache map[string]interface{}
}
```

### Dataset

A very basic dataset which consists of key and value fields!

```go
type Dataset struct {
	key   string
	value interface{}
}
```

### Collection

The main collection function which returns the collection constructor!

```go
func Collection() CollectionConstructor
```

## Methods

### Set

Sets a value for the key!

```go
func (self CollectionConstructor) Set(key string, value interface{})
```

### Get

Returns the value of the key but in tupule in the form of (value, found). Found will be a boolean stating is the value found or not. Value will be nil if no id has been registered already!

```go
func (self CollectionConstructor) Get(key string) (value interface{}, found bool)
```

### Delete

Deletes the value by the key!

```go
func (self CollectionConstructor) Delete(key string) 
```

### DeleteAll

Deletes everything what is registered

```go
func (self CollectionConstructor) DeleteAll()
```

### All

Returns an array of datasets containing all the registered keys and values!

```go
func (self CollectionConstructor) All() []Dataset
```

### Exists

Returns a boolean stating the key is registered or not!

```go
func (self CollectionConstructor) Exists(key string) bool
```

### Keys

Returns an array of strings containing all registered keys!

```go
func (self CollectionConstructor) Keys() []string
```

### Values

Returns an array of strings containing all registered values!

```go
func (self CollectionConstructor) Values() []interface{}
```

### Random

Returns a random dataset from CollectionConstructor.All()! If not even 1 key is registered will return "Dataset{ "nil", nil }"

```go
func (self CollectionConstructor) Random() Dataset
```

### Length

Returns the number of keys registered

```go
func (self CollectionConstructor) Length() int
```

### ForEach

Runs the callback function with each registered key and value

```go
func (self CollectionConstructor) ForEach(callback func(value interface{}, key string))
```

### Find

Runs the callback function with each registered key and value. If any dataset passes the test will return that key and value else will return false in the found tupule!

```go
func (self CollectionConstructor) Find(callback func(value interface{}, key string) bool) (value interface{}, found bool)
```

### Filter

Runs the callback on every registered key and value. Sends a new collection with the datasets which have passed the callback!

```go
func (self CollectionConstructor) Filter(callback func(value interface{}, key string) bool) CollectionConstructor
```

### Sweep

Runs the callback on every registered key and value. If it fails the callback, will delete it from the cache!

```go
func (self CollectionConstructor) Sweep(callback func(value interface{}, key string) bool)
```

### Map

Runs the callback on every registered key and value. Replaces the values of each key with the value returned by the callback!

```go
func (self CollectionConstructor) Map(callback func(value interface{}, key string) interface{}) CollectionConstructor
```

### Concat

Adds all the keys and values of other collections too!

```go
func (self CollectionConstructor) Concat(collections ...CollectionConstructor)
```
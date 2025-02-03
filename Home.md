Welcome to the anytype-client wiki!


# Install

Because `anytype` API is on being, `anytype-client` is not on pip yet. Because that you install `anytype-client` using 

``` bash
pip install git+https://github.com/charlesneimog/anytype-client
```

# Import 

After install, anytype-client can be imported using 

``` py
import anytype
``` 

# Auth

To auth and use `anytype.auth`, 
``` python
from anytype import Anytype

any = Anytype()
any.auth()
```


Anytype Desktop App **must** be running. On first `auth`, anytype will show you a code with 4 digits like this

![image](https://github.com/user-attachments/assets/addb0a2f-78cc-4888-b68c-848c8f8d4902)

on you terminal, you will be prompt **Enter the 4 digit code:**, here you type the code showed to you.

After that, you are already able to create `Spaces`, `Objects`, and others.

# Class and Methods

`anytype-client` tries to be structured as on anytype app. For that, I use diferent class for diferent things. For now, from Anytype API, just `Spaces`, `Objects`, `Types` and `Templates` are supported (no support to `Relations` for example). You can check how to use these classes in the subpages.

Got it! Here’s the documentation in the Markov block style, focusing on parameters, return, and usage:

---

## `Anytype`

### `auth`

#### Parameters:  
None  

#### Returns:  
None  

#### Usage:  
```python
anytype.auth()
```

---

### `create_space`

#### Parameters:  
- `name` (str): Name of the new space.

#### Returns:  
- `Space`: A `Space` object representing the created space.

#### Usage:  
```python
new_space = anytype.create_space("My New Space")
```

---

### `get_spaces`

#### Parameters:  
- `offset` (int, optional): Starting index for spaces. Default is `0`.  
- `limit` (int, optional): Number of spaces to return. Default is `10`.  

#### Returns:  
- `list[Space]`: A list of `Space` objects.

#### Usage:  
```python
spaces = anytype.get_spaces(offset=0, limit=10)
```

---

### `global_search`

#### Parameters:  
- `query` (str): Search query.  
- `offset` (int, optional): Starting index for results. Default is `0`.  
- `limit` (int, optional): Number of results to return. Default is `10`.  

#### Returns:  
- `list[Object]`: A list of `Object` objects.

#### Usage:  
```python
results = anytype.global_search("example", offset=0, limit=10)
```

Here’s the documentation in the Markov block style for the `Space` class:

---

## `Space`

### `get_object`

#### Parameters:  
- `objectId` (str): The ID of the object to retrieve.  
- `offset` (int, optional): Starting index for results. Default is `0`.  
- `limit` (int, optional): Number of results to return. Default is `100`.  

#### Returns:  
- `Object`: The `Object` associated with the given `objectId`.

#### Usage:  
```python
obj = space.get_object("objectId")
```

---

### `get_objects`

#### Parameters:  
- `offset` (int, optional): Starting index for objects. Default is `0`.  
- `limit` (int, optional): Number of objects to return. Default is `100`.  

#### Returns:  
- `list[Object]`: A list of `Object` objects.

#### Usage:  
```python
objects = space.get_objects(offset=0, limit=100)
```

---

### `get_types`

#### Parameters:  
- `offset` (int, optional): Starting index for types. Default is `0`.  
- `limit` (int, optional): Number of types to return. Default is `100`.  

#### Returns:  
- `list[Type]`: A list of `Type` objects.

#### Usage:  
```python
types = space.get_types(offset=0, limit=100)
```

---

### `get_type`

#### Parameters:  
- `type_name` (str): The name of the type to retrieve.  

#### Returns:  
- `Type`: The `Type` object matching the given `type_name`.

#### Usage:  
```python
type_obj = space.get_type("TypeName")
```

---

### `search`

#### Parameters:  
- `query` (str): The search query.  
- `offset` (int, optional): Starting index for results. Default is `0`.  
- `limit` (int, optional): Number of results to return. Default is `10`.  

#### Returns:  
- `list[Object]`: A list of `Object` objects matching the search query.

#### Usage:  
```python
search_results = space.search("search query", offset=0, limit=10)
```

---

### `create_object`

#### Parameters:  
- `obj` (Object): The `Object` to be created.  
- `type` (Type): The `Type` associated with the new object.

#### Returns:  
- `Object`: The newly created `Object`.

#### Usage:  
```python
new_obj = space.create_object(existing_object, some_type)
```






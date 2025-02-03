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

---
<h2><code>Space</code></h2>
<h3><code>get_object</code></h3>

Parameters | Type | Description
-- | -- | --
objectId | str | The ID of the object to retrieve.
offset | int (optional) | Starting index for results. Default is 0.
limit | int (optional) | Number of results to return. Default is 100.


<h4>Usage:</h4>
<pre><code class="language-python">anytype.auth()
</code></pre>
<hr>




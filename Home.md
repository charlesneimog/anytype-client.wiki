Welcome to the anytype-client wiki!

# Install

Because `anytype` API is on being, `anytype-client` is not on pip yet. You need to install `anytype-client` using 

``` bash
pip install git+https://github.com/charlesneimog/anytype-client
```

This require `Git`.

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

The `anytype-client` library is designed to mirror the structure of the Anytype app. To achieve this, I’ve created separate classes for different entities. Currently, the library supports interacting with the `Spaces`, `Objects`, `Types`, and `Templates` from the Anytype API. However, some features, like `Relations`, are not yet supported by the . You can find usage examples for each of these classes on the subpages.

## `Anytype`

The `Anytype` class manages the global state of the Anytype app itself. It's important to note that objects reside within spaces. Therefore, you'll need to retrieve or create spaces using this class first and then add objects to the appropriate space.

### `auth`

| **Description** | **Parameters** | **Returns** |
|-------- |----------------|-------------|
|Authentication for Anytype section| None           | None        |


```python
anytype.auth()
```

---

### `create_space`

| **Description** | **Parameters**                                      | **Returns**                                               |
|-----------------|-----------------------------------------------------|----------------------------------------------------------|
| Create a new Space you your Anytype. | `name` (str): Name of the new space.                | `Space`: A `Space` object representing the created space. |


```python
new_space = anytype.create_space("My New Space")
```

---

### `get_spaces`
<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><ul>
        <li><code>offset</code> (int, optional): Starting index for spaces. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of spaces to return. Default is <code>10</code>.</li>
      </ul></td>
      <td><code>list[Space]</code>: A list of <code>Space</code> objects.</td>
    </tr>
  </tbody>
</table>



```python
spaces = anytype.get_spaces(offset=0, limit=10)
```

---

### `global_search`

<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><ul>
        <li><code>query</code> (str): Search query.</li>
        <li><code>offset</code> (int, optional): Starting index for results. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of results to return. Default is <code>10</code>.</li>
      </ul></td>
      <td><code>list[Object]</code>: A list of <code>Object</code> objects.</td>
    </tr>
  </tbody>
</table>

```python
results = anytype.global_search("example", offset=0, limit=10)
```
## `Space`

The `Space` class allows you to create and delete objects within these spaces. In the future, it may also support editing objects within a space.

### `get_object`

<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><ul>
        <li><code>objectId</code> (str): ID of the object to retrieve.</li>
        <li><code>offset</code> (int, optional): Starting index for results. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of results to return. Default is <code>100</code>.</li>
      </ul></td>
      <td><code>Object</code>: An <code>Object</code> representing the retrieved object.</td>
    </tr>
  </tbody>
</table>

``` python
from anytype import Anytype

any = Anytype()
any.auth()

space = any.spaces[0]
space = space.get_object("1asdk141asdk1231h23...")
```
<br>

### `get_objects`

<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>Get a list of `Object` of some `Space`</td>
      <td><ul>
        <li><code>offset</code> (int, optional): Starting index for results. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of results to return. Default is <code>100</code>.</li>
      </ul></td>
      <td><code>list[Object]</code>: A list of <code>Object</code> objects.</td>
    </tr>
  </tbody>
</table>

``` py
objects = space.get_objects(offset=0, limit=100)
```

### `get_types`

<table>
  <thead>
    <tr>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><ul>
        <li><code>offset</code> (int, optional): Starting index for results. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of results to return. Default is <code>100</code>.</li>
      </ul></td>
      <td><code>list[Type]</code>: A list of <code>Type</code> objects.</td>
    </tr>
  </tbody>
</table>

### `get_type`

<table>
  <thead>
    <tr>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><ul>
        <li><code>type_name</code> (str): Name of the type to retrieve.</li>
      </ul></td>
      <td><code>Type</code>: A <code>Type</code> object representing the retrieved type.</td>
    </tr>
  </tbody>
</table>

### `search`

<table>
  <thead>
    <tr>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><ul>
        <li><code>query</code> (str): Search query.</li>
        <li><code>offset</code> (int, optional): Starting index for results. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of results to return. Default is <code>10</code>.</li>
      </ul></td>
      <td><code>list[Object]</code>: A list of <code>Object</code> objects matching the search query.</td>
    </tr>
  </tbody>
</table>

### `create_object`

<table>
  <thead>
    <tr>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><ul>
        <li><code>obj</code> (<code>Object</code>): The object to create.</li>
        <li><code>type</code> (<code>Type</code>): The type of the object being created.</li>
      </ul></td>
      <td><code>Object</code>: The newly created <code>Object</code>.</td>
    </tr>
  </tbody>
</table>


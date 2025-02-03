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

| **Parameters** | **Returns** |
|----------------|-------------|
| None           | None        |


```python
anytype.auth()
```

---

### `create_space`

| **Parameters**                                      | **Returns**                                               |
|-----------------------------------------------------|----------------------------------------------------------|
| `name` (str): Name of the new space.                | `Space`: A `Space` object representing the created space. |


```python
new_space = anytype.create_space("My New Space")
```

---

### `get_spaces`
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

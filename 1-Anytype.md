The `anytype-client` library is designed to mirror the structure of the Anytype app. To achieve this, I’ve created separate classes for different entities. Currently, the library supports interacting with the `Spaces`, `Objects`, `Types`, and `Templates` from the Anytype API. However, some features, like `Relations`, are not yet supported by the . You can find usage examples for each of these classes on the subpages.

# `Anytype`

The `Anytype` class manages the global state of the Anytype app itself. It's important to note that objects reside within spaces. Therefore, you'll need to retrieve or create spaces using this class first and then add objects to the appropriate space.

## `auth`

| **Description** | **Parameters** | **Returns** |
|-------- |----------------|-------------|
|Authentication for Anytype section| None           | None        |


```python
anytype.auth()
```

---

## `create_space`

| **Description** | **Parameters**                                      | **Returns**                                               |
|-----------------|-----------------------------------------------------|----------------------------------------------------------|
| Create a new Space you your Anytype. | `name` (str): Name of the new space.                | `Space`: A `Space` object representing the created space. |


```python
new_space = anytype.create_space("My New Space")
```

---

## `get_spaces`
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

## `global_search`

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

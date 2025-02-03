# `Space`

The `Space` class allows you to create and delete objects within these spaces. In the future, it may also support editing objects within a space.

## `get_object`

<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>Get Object by its `ID`</tr>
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

## `get_objects`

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
      <td>Get a list of `Object` of some `Space`</td>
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

## `get_types`

<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>Get all the types available in a space.</tr>
    <tr>
      <td><ul>
        <li><code>offset</code> (int, optional): Starting index for results. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of results to return. Default is <code>100</code>.</li>
      </ul></td>
      <td><code>list[Type]</code>: A list of <code>Type</code> objects.</td>
    </tr>
  </tbody>
</table>

## `get_type`

<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>Get a Type for its name</tr>
    <tr>
      <td><ul>
        <li><code>type_name</code> (str): Name of the type to retrieve.</li>
      </ul></td>
      <td><code>Type</code>: A <code>Type</code> object representing the retrieved type.</td>
    </tr>
  </tbody>
</table>

## `search`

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
      <td>Search for some object inside a space</td>
      <td><ul>
        <li><code>query</code> (str): Search query.</li>
        <li><code>offset</code> (int, optional): Starting index for results. Default is <code>0</code>.</li>
        <li><code>limit</code> (int, optional): Number of results to return. Default is <code>10</code>.</li>
      </ul></td>
      <td><code>list[Object]</code>: A list of <code>Object</code> objects matching the search query.</td>
    </tr>
  </tbody>
</table>

## `create_object`

<table>
  <thead>
    <tr>
      <th><strong>Description</strong></th>
      <th><strong>Parameters</strong></th>
      <th><strong>Returns</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>Create a new Object</tr>
    <tr>
      <td><ul>
        <li><code>obj</code> (<code>Object</code>): The object to create.</li>
        <li><code>type</code> (<code>Type</code>): The type of the object being created.</li>
      </ul></td>
      <td><code>Object</code>: The newly created <code>Object</code>.</td>
    </tr>
  </tbody>
</table>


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

### Class and Methods

`anytype-client` tries to be structured as on anytype app. For that, I use diferent class for diferent things. For now, from Anytype API, just `Spaces`, `Objects`, `Types` and `Templates` are supported (no support to `Relations` for example). You can check how to use these classes in the subpages.






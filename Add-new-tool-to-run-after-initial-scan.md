# Getting started
OrgASM let you easly add your tools after the initial scan completed. This will let you modify the res.result object that contains all the data of initial scans and previous runned tools.

## 1 - Add the script inside /tools
You need to create a .py script with an appealing name inside de tools folder.

## 2 - The script himslef
You first need to import basic lib of OrgASM :
```python
from lib.result import result
import lib.generics as gen
```

Then you can do whathever you want with the res object.

res object as an res.result and a res.deads

res.result is in this form **after the initial scan** :
```json
{
    "1.1.1.1":{
        "fqdns":{
            "example.com":{},
            "example2.com":{}
        }
    },
    "2.2.2.2":{
        "fqdns":{
            "example3.com":{},
            "example4.com":{}
        }
    }
}
```

res.result will be modified (normally) by all the tools that have runned before.

**You just need to return the res object**
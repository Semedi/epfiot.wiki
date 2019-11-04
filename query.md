
## examples

* getting informatio about my vms
```
query{
  getVms {
    id, name
  }
}
```
response:

```
{
  "data": {
    "getVms": [
      {
        "id": "9",
        "name": "TinyCore"
      },
      {
        "id": "10",
        "name": "void"
      }
    ]
  }
}
```

In the example we are receiving two vms (9,10), we are asking for the id and the name.


## examples

* getting informatio about my vms
```
query{
  getVms {
    id, name, state, things{
      name
    }
  }
}
```
response:

```
{
  "data": {
    "getVms": [
      {
        "id": "1",
        "name": "infra1",
        "state": "RUNNING",
        "things": [
          {
            "name": "sensor1"
          },
          {
            "name": "sensor2"
          },
          {
            "name": "sensor3"
          },
          {
            "name": "sensor4"
          }
        ]
      },
      {
        "id": "2",
        "name": "infra2",
        "state": "RUNNING",
        "things": [
          {
            "name": "sensor5"
          },
          {
            "name": "sensor6"
          }
        ]
      },
      {
        "id": "3",
        "name": "infra3",
        "state": "RUNNING",
        "things": [
          {
            "name": "sensor7"
          }
        ]
      }
    ]
  }
}
```

In the example we are receiving two vms (9,10), we are asking for the id and the name.

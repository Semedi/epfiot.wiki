
## examples

* Creating a VM
```
mutation{
    createVm( vm: {name: "myfirstVM", base: "ubuntu18.qcow2"}){

    owner {
      id
    }, name, base
  }

}
```
response:

```
{
  "data": {
    "createVm": {
      "owner": {
        "id": "3"
      },
      "name": "myfirstVM",
      "base": "ubuntu18.qcow2"
    }
  }
}
```

We want to create a machine with the name "MyfirstVM", for this we are taking the base image of an ubuntu18.

we ask for receive, the id of the owner (our id), the name of the machine and the selected base!

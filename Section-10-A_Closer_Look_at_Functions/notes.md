> In javascript we do not have pass by reference.

```Javascript
let obj = { name: "Ravi" };

function reassignReference(o) {
    // Reassigning the reference
    o = { name: "Arun" };
    console.log("Inside function: ", o.name);
}

reassignReference(obj);
console.log("Outside function: ", obj.name);
```

```bash
O/P :
Inside function:  Arun
Outside function:  Ravi
```

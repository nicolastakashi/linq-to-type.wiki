Returns the first element of a sequence.

**Return Value**

**Type:** TSource

The first element in the specified sequence.

**Type Parameters**
TSource

The type of the elements of source
## Exceptions
| Exception  | Condition                    |
|------------|------------------------------|
| Typeerror  | source is **null**.          |
| Typeerror  | The source sequence is empty |

## Remarks
The **First** method throws an exception if source contains no elements. To instead return a default value when the source sequence is empty, use the FirstOrDefault method.

## Example
```javascript
class User {
    public name: string;
    public age: number;

    constructor(name: string, age: number) {
        this.name = name;
        this.age = age;
    }
}

class LinqToTypeSample {
    public users: Array<User>;

    constructor() {
        this.users = new Array<User>(new User("Nicolas", 22), new User("Thammy", 26))
    }

    public firstSample() {
        return this.users.first(x => x.age > 22);
        // { name: 'Thammy', age:26 }
    }
}
```

![](http://i.giphy.com/l3vReLmFRdZELIPVm.gif)
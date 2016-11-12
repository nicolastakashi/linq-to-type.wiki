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
![](http://i.giphy.com/l3vReLmFRdZELIPVm.gif)
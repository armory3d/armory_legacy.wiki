This page contains some commonly made mistakes and their solutions when working with logic nodes. If you encounter weird behaviour in your logic node traits, first make sure that it isn't caused by anything explained on this page.

## Don't modify an array while iterating over it
If you add or delete elements from an array while iterating over it, the indices of the objects inside the array might change. This can lead to hard-to-find bugs where some elements are skipped or used twice. This problem does not only exist in logic trees, it can also happen in Haxe scripts (and in any other language).

There are a few ways around this issue, some might work better than others in different cases. Some of them are:
1. Add another array with all elements to add/delete. Then iterate over the new array instead.
2. If the order of elements is not important, you can append/remove from/at the first or last index for each element. This is faster than (1) and needs less memory.

## Passing values around does not necessarily copy the values
If you store a value inside a variable with the [`Set Variable` node](https://github.com/armory3d/armory/wiki/reference#set-variable) or pass it to a function, the value might not get copied in memory depending on its type which can cause unexpected side effects. This is because of two different kinds of types, [*mutable* and *immutable*](https://en.wikipedia.org/wiki/Immutable_object) types.

- Objects of *Immutable* types can't be modified after their creation. If you change the value(s) of an immutable object, a new object is created instead, so a change doesn't affect other places where this object is used. This has the same effect of a copy, independently of whether there actually is data copied in memory or not. Primitive types like `Bool`, `Float` and `Int` are immutable. The `String` type is immutable as well in Haxe, thus also when using logic nodes.

- Objects of *Mutable* types can be modified after they are created, and when storing them in variables or passing them to functions, there is no copy made by default. This means that if you change their values in one place, it will also change in every other place where this value is used. A common mutable type is the `Array` type: if you add an object to an array, it is also added to all other places where that array is used because it is the *same* array in the same place in memory.

  If you want to work on two different instances of an array or another mutable object, make sure to copy it first. For an array, this can be done using the [`Array Slice` node](https://github.com/armory3d/armory/wiki/reference#array-slice) with `Index` set to 0 and `End` set to the length of the array.

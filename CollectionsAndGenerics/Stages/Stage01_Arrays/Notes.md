# Stage 01 — Arrays and Collections

## 1. What is a Collection?

A **collection** is an object that groups multiple related elements together so that we can store, access, update, search, and iterate over them.

Examples:
- Employee names
- Product IDs
- Order details
- Student marks

An array is one type of collection in C#.

## 2. What is an Array?

An **array** is a fixed-size, indexed collection that stores elements of the same data type.

### Key characteristics

- Stores elements of the same data type.
- Has a fixed size after creation.
- Uses zero-based indexing.
- Supports direct access using an index.
- Is a reference type.
- Is mutable: existing elements can be modified.

### Declaration and initialization

```csharp
// Declaration
int[] numbers;

// Initialization
numbers = new int[5];

// Declaration + initialization
int[] marks = new int[5];

// Declaration + initialization with values
int[] ages = { 20, 25, 30, 35, 40 };

// Explicit initialization
int[] prices = new int[] { 100, 200, 300 };
```

**Important:** The shortened initializer syntax `{ }` can be used during declaration. For reassignment, use `new int[] { }`.

```csharp
int[] numbers = new int[3];

// Invalid syntax:
// numbers = { 10, 20, 30 };

// Valid syntax:
numbers = new int[] { 10, 20, 30 };
```

## 3. Array Indexing

Array indexing starts from `0`.

For an array containing 5 elements:

| Index | Element |
|---:|---:|
| 0 | 10 |
| 1 | 20 |
| 2 | 30 |
| 3 | 40 |
| 4 | 50 |

```csharp
int[] numbers = { 10, 20, 30, 40, 50 };

Console.WriteLine(numbers[0]); // 10
Console.WriteLine(numbers[4]); // 50
```

The last valid index is:

```csharp
array.Length - 1
```

Accessing an invalid index throws:

```text
IndexOutOfRangeException
```

## 4. Array Length

The `Length` property returns the total number of elements in an array.

```csharp
int[] numbers = { 10, 20, 30 };

Console.WriteLine(numbers.Length); // 3
```

An array's length cannot be changed after creation.

## 5. Fixed-Size vs Mutable vs Immutable

These terms describe different characteristics.

| Term | Meaning |
|---|---|
| Fixed-size | Number of elements cannot grow or shrink |
| Mutable | Existing values can be changed |
| Immutable | Existing state cannot be changed after creation |

An array is **fixed-size but mutable**.

```csharp
int[] numbers = { 10, 20, 30 };

numbers[0] = 100; // Allowed

// Adding another element directly is not supported.
```

## 6. How to Resize an Array?

An existing array cannot grow or shrink.

To increase its size:

1. Create a new array with the required size.
2. Copy the old elements.
3. Add the new elements.
4. Assign the new array to the original variable if required.

```csharp
string[] products = { "p1", "p2", "p3" };

string[] newProducts = new string[5];

Array.Copy(products, newProducts, products.Length);

newProducts[3] = "p4";
newProducts[4] = "p5";

products = newProducts;
```

The original array object is not resized. A new array object is created.

## 7. Arrays Are Reference Types

Arrays are reference types in C#.

When one array variable is assigned to another, the reference is copied, not the actual array contents.

```csharp
int[] a = { 10, 20, 30 };

int[] b = a;

b[0] = 100;

Console.WriteLine(a[0]); // 100
Console.WriteLine(b[0]); // 100
```

Both variables refer to the same array object.

### Copying elements into another array

Use `Array.Copy()` to copy elements into a separate array.

```csharp
int[] x = { 10, 20, 30 };

int[] y = new int[3];

Array.Copy(x, y, x.Length);

y[0] = 100;

Console.WriteLine(x[0]); // 10
Console.WriteLine(y[0]); // 100
```

Now `x` and `y` refer to separate arrays.

**Important:** `Array.Copy()` performs a shallow copy. If the array contains reference-type objects, it copies object references rather than creating independent copies of those objects.

## 8. Iterating Over Arrays

### Using `for`

Use `for` when you need the index or want to update elements by index.

```csharp
int[] numbers = { 10, 20, 30 };

for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine(numbers[i]);
}
```

### Using `foreach`

Use `foreach` when you want to iterate through elements without managing indexes.

```csharp
int[] numbers = { 10, 20, 30 };

foreach (int number in numbers)
{
    Console.WriteLine(number);
}
```

## 9. Common Array Operations

The `Array` class provides static methods for common operations.

| Operation | Method | Purpose |
|---|---|---|
| Sorting | `Array.Sort()` | Sorts elements in ascending order |
| Reverse | `Array.Reverse()` | Reverses the element order |
| Searching | `Array.IndexOf()` | Returns the index of an element |
| Copying | `Array.Copy()` | Copies elements into another array |
| Clearing | `Array.Clear()` | Resets elements to their default values |

Example:

```csharp
int[] numbers = { 45, 12, 78, 23, 56, 10 };

Array.Sort(numbers);

Console.WriteLine(Array.IndexOf(numbers, 23));

Array.Reverse(numbers);
```

Note: `Array.IndexOf()` returns `-1` if the element is not found.

## 10. Array vs List

| Feature | Array | List<T> |
|---|---|---|
| Size | Fixed | Dynamically grows and shrinks |
| Indexing | Zero-based | Zero-based |
| Element access | `O(1)` | `O(1)` |
| Number of elements | `Length` | `Count` |
| Internal storage | Fixed-size array | Backed by an internal array |
| Adding elements | Cannot directly add | `Add()` |
| Removing elements | Cannot directly remove | `Remove()` / `RemoveAt()` |

### Length vs Count vs Capacity

- `Array.Length`: Number of elements in an array.
- `List<T>.Count`: Number of elements currently stored in a list.
- `List<T>.Capacity`: Number of elements the list can hold before it needs to expand its internal storage.

For a list:

```text
Count <= Capacity
```

Example:

```csharp
List<int> numbers = new List<int>(10);

numbers.Add(100);
numbers.Add(200);

Console.WriteLine(numbers.Count);    // 2
Console.WriteLine(numbers.Capacity); // 10
```

## 11. Time Complexity — Arrays

| Operation | Time Complexity |
|---|---|
| Access by index | O(1) |
| Update by index | O(1) |
| Linear search | O(n) |
| Copying | O(n) |
| Insertion in the middle | O(n) |
| Creating a resized copy | O(n) |

`O(1)` means constant time, while `O(n)` means the operation's work grows with the number of elements.

## 12. When Should We Use Arrays?

Use arrays when:

- The number of elements is known in advance.
- The collection size does not need to change.
- You need indexed access.
- You want a straightforward fixed-size data structure.

Use `List<T>` when the number of elements may change during program execution.

## 13. Interview Revision

1. What is an array in C#?
2. Why is an array fixed-size?
3. Can we modify an existing array element?
4. What happens when we access an invalid index?
5. What is the difference between `Length`, `Count`, and `Capacity`?
6. What happens when one array variable is assigned to another?
7. How can we resize an array?
8. What is the difference between reference assignment and `Array.Copy()`?
9. Is a fixed-size array immutable?
10. When would you choose an array over a `List<T>`?

---

## Stage 01 Completion Checklist

- [ ] Understand array declaration and initialization.
- [ ] Understand zero-based indexing.
- [ ] Understand fixed-size vs mutable.
- [ ] Understand array resizing.
- [ ] Understand reference assignment.
- [ ] Understand `Array.Copy()` and shallow copying.
- [ ] Understand `for` and `foreach`.
- [ ] Understand common `Array` methods.
- [ ] Understand `Length` vs `Count` vs `Capacity`.
- [ ] Complete all five exercises.
- [ ] Review all ten interview questions.
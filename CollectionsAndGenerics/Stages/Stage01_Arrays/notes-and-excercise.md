Absolutely. Before moving to Stage 2, let's consolidate Stage 1 into two things:

1. **Study notes** – concepts, syntax, examples, and interview points.
2. **Practice exercises** – problems to solve independently and reinforce the concepts.

We'll keep these notes suitable for your Obsidian C# learning vault.

# **Stage 1 – Arrays vs Collections**

Completed

Notes + Exercises

C# / .NET 10

## **Part 1 – Study Notes**

### **1. What is a collection?**

A collection is a data structure that allows us to store and manage multiple related items together.

Instead of creating individual variables:

```
string employee1 = "Rahul";
string employee2 = "Amit";
string employee3 = "Raj";
```

We can group them:

```
string[] employees = { "Rahul", "Amit", "Raj" };
```

An array is one type of collection.

Other commonly used C# collections:

| Collection                | Purpose                          |
| ------------------------- | -------------------------------- |
| Array                     | Store fixed-size elements        |
| `List<T>`                 | Store dynamically sized elements |
| `Dictionary<TKey,TValue>` | Store key-value pairs            |
| `HashSet<T>`              | Store unique elements            |
| `Queue<T>`                | FIFO processing                  |
| `Stack<T>`                | LIFO processing                  |

### **2. What is an array?**

An array stores multiple elements of the same data type.

**Declaration:**

```
int[] numbers;
```

**Initialization:**

```
numbers = new int[5];
```

**Declaration + initialization:**

```
int[] numbers = new int[5];
```

**Direct initialization:**

```
int[] numbers = { 10, 20, 30, 40, 50 };
```

### **3. Array indexing**

- Array indexing starts at `0`.
- The last valid index is `Length - 1`.
- Accessing an invalid index throws `IndexOutOfRangeException`.

Example:

```
int[] numbers = { 10, 20, 30, 40, 50 };

Console.WriteLine(numbers[0]); // 10
Console.WriteLine(numbers[2]); // 30

Console.WriteLine(numbers.Length); // 5
```

**Index visualization**

**10**

Index 0

**20**

Index 1

**30**

Index 2

**40**

Index 3

**50**

Index 4

### **4. Updating array elements**

Arrays are mutable, meaning existing elements can be modified.

```
string[] employees = { "Rahul", "Amit", "Raj" };

employees[1] = "Amit Sharma";
```

The array size remains three, but its second element changes.

### **5. Fixed-size behaviour**

An array has a fixed length once created.

```
string[] employees = new string[3];

employees[0] = "Rahul";
employees[1] = "Amit";
employees[2] = "Raj";
```

This is invalid:

```
employees[3] = "Neha";
```

Reason: Valid indexes are `0`, `1`, and `2`.

To increase the size, we must create another array and copy the existing elements.

```
string[] newEmployees = new string[4];

Array.Copy(employees, newEmployees, employees.Length);

newEmployees[3] = "Neha";

employees = newEmployees;
```

**Important:** The original array is not resized. A new array is created.

### **6. Reference types and array assignment**

Arrays are reference types in C#.

Consider:

```
string[] a = { "A", "B", "C" };
string[] b = a;

b[0] = "X";
```

Result:

```
a[0] = X
b[0] = X
```

Both variables reference the same array object.

[C# Value Types and Reference Types | by Dasun Edirisinghe | Medium](https://images.openai.com/static-rsc-4/7adMoJA24qjoQrTf1uqxewO8Tad-Jr0l-F5FL2zI1ObCSbxNyUH8tD-xnvhegizq1074r3EvvZHBCBVMB-7FuC1eLdldsvPvhmuf4mA12k_LquZOHB4TUXh103NZ06MOGZQFb1RVAVKpnQIUgfXxMTy6q7z8BsiEgci2V1i04PU?purpose=inline)

[medium.com](https://medium.com/%40edirisinghe954/c-value-types-and-reference-types-80bb482b996a?utm_source=chatgpt.com)

**Separate array objects:**

```
string[] a = { "A", "B", "C" };
string[] b = new string[3];

Array.Copy(a, b, a.Length);

b[0] = "X";
```

Result:

```
a[0] = A
b[0] = X
```

Two separate arrays exist.

[How To Copy An Array In C#](https://images.openai.com/static-rsc-4/i-K3_D_hlR9svENtl_8oif6gg7LJSOFftmarcGYDGHYMrfvTPXCZvX9Id7UUnLYr0BHHCwVnsOkpgUX9azS5YdEoMcHD-Y1FjSya0D1N4k1bgM_qGt84c-RHBljxVuH9D9MpD5lPZ6WI5tmdPiL_bMLK-usYrxfUYe3RM85WMEI?purpose=inline)

[c-sharpcorner.com](https://www.c-sharpcorner.com/article/how-to-copy-an-array-in-c-sharp/?utm_source=chatgpt.com)

### **7. Fixed-size vs Immutable**

These concepts are different.

| Fixed-size                       | Immutable                         |
| -------------------------------- | --------------------------------- |
| Number of elements cannot change | State cannot be modified          |
| Existing elements can be updated | Existing values cannot be changed |
| Arrays are fixed-size            | Arrays are not immutable          |

Example:

```
string[] names = { "Rahul", "Amit" };

names[0] = "Rohan"; // Valid
```

The array is fixed-size but mutable.

### **8. Iterating over arrays**

**Using&#x20;**`for`**:**

```
for (int i = 0; i < employees.Length; i++)
{
    Console.WriteLine(employees[i]);
}
```

**Using&#x20;**`foreach`**:**

```
foreach (string employee in employees)
{
    Console.WriteLine(employee);
}
```

Use `for` when you need the index or need to update elements by index. Use `foreach` when you simply need to read each element.

### **9. Important array properties and operations**

| Property / Method | Purpose                           |
| ----------------- | --------------------------------- |
| `Length`          | Gets array length                 |
| `Array.Copy()`    | Copies elements                   |
| `Array.Sort()`    | Sorts elements                    |
| `Array.Reverse()` | Reverses elements                 |
| `Array.IndexOf()` | Finds an element's index          |
| `Array.Clear()`   | Resets elements to default values |

Example:

```
int[] numbers = { 30, 10, 20 };

Array.Sort(numbers);

// 10, 20, 30
```

### **10. When should we use arrays?**

Use arrays when:

- The number of elements is known and fixed.
- You need efficient index-based access.
- You are processing fixed-size data.
- You don't need dynamic addition or removal.

Use a dynamic collection such as `List<T>` when the number of elements changes during application execution.

## **Part 2 – Practice Exercises**

Complete these in your `CollectionsAndGenerics` project. Create a separate file or folder for exercises if needed, but don't create a new project.

Exercise 1 – Basic

**Array Creation and Iteration**

Create an integer array containing:

`10, 20, 30, 40, 50`

Requirements:

1. Print all elements using `for`.
2. Print all elements using `foreach`.
3. Print the total number of elements.
4. Print the first and last elements.

Expected output:

```
Elements: 10 20 30 40 50
Count: 5
First: 10
Last: 50
```

Exercise 2 – Basic

**Updating Array Elements**

Create an array:

```
string[] employees = { "Rahul", "Amit", "Raj", "Neha" };
```

Requirements:

1. Update Rahul to Rohan.
2. Update Neha to Priya.
3. Print the updated array.
4. Verify that the array length remains unchanged.

Exercise 3 – Intermediate

**Manual Array Resizing**

Create an array containing five product names.

Requirements:

1. Create an array of size five.
2. Add five products.
3. Create another array of size seven.
4. Copy all five products.
5. Add two new products.
6. Replace the original array reference.
7. Print all seven products.

Don't use `List<T>` or LINQ.

Exercise 4 – Intermediate

**Reference vs Independent Copy**

Implement both scenarios:

Scenario A:

```
int[] a = { 10, 20, 30 };
int[] b = a;
```

Scenario B:

```
int[] x = { 10, 20, 30 };
int[] y = new int[3];

Array.Copy(x, y, x.Length);
```

Requirements:

1. Modify the first element of `b`.
2. Print `a[0]` and `b[0]`.
3. Modify the first element of `y`.
4. Print `x[0]` and `y[0]`.
5. Explain the difference.

Exercise 5 – Intermediate

**Array Searching and Sorting**

Create an array:

```
int[] numbers = { 45, 12, 78, 23, 56, 10 };
```

Requirements:

1. Sort the array in ascending order.
2. Reverse the array.
3. Find the index of `23`.
4. Check the array length.
5. Print the final array.

Use `Array.Sort()`, `Array.Reverse()` and `Array.IndexOf()`.

## **Part 3 – Interview Preparation**

Try answering these without looking at the notes.

| No. | Interview question                                                           |
| --- | ---------------------------------------------------------------------------- |
| 1   | What is an array in C#?                                                      |
| 2   | Why are arrays fixed-size?                                                   |
| 3   | Can we modify elements of an array?                                          |
| 4   | What happens when we access an invalid index?                                |
| 5   | What is the difference between `Length` and `Count`?                         |
| 6   | What happens when one array variable is assigned to another?                 |
| 7   | How do you resize an array?                                                  |
| 8   | What is the difference between copying an array and assigning its reference? |
| 9   | What is the difference between fixed-size and immutable?                     |
| 10  | When would you choose an array over a `List<T>`?                             |

## **Part 4 – Important complexity reference**

We'll study Big O in detail in Stage 8. For now, remember:

| Operation            | Array complexity |
| -------------------- | ---------------- |
| Access by index      | O(1)             |
| Update by index      | O(1)             |
| Linear search        | O(n)             |
| Copy all elements    | O(n)             |
| Insert in the middle | O(n)             |
| Manual resizing      | O(n)             |

These are typical time complexities; actual performance can depend on the operation and implementation.

## **Stage 1 completion tracker**

**Practice progress**

# **0/6**

Exercise 1 – Array creation and iteration

Exercise 2 – Updating elements

Exercise 3 – Manual resizing

Exercise 4 – Reference vs independent copy

Exercise 5 – Searching and sorting

Interview questions – Answer all 10

This tracker is for your practice checklist.

## **Recommended order**

Don't solve all five exercises at once.

1. Complete Exercises 1 and 2.
2. Share your code for review.
3. Complete Exercises 3 and 4.
4. Share your code and explanations.
5. Complete Exercise 5.
6. Answer the interview questions.

**My recommendation:** Don't rush into Generics yet. Make sure you can independently work with arrays, references, copying, and iteration. These fundamentals will make the next stages considerably easier.
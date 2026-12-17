# Stage 01 — Arrays and Collections: Exercises

## Exercise 1 — Array Creation and Iteration

Create an integer array containing:

```csharp
int[] numbers = { 10, 20, 30, 40, 50 };
```

Perform the following operations:

1. Print all elements using a `for` loop.
2. Print all elements using a `foreach` loop.
3. Print the total number of elements.
4. Print the first element.
5. Print the last element.

**Concepts covered:** Array declaration, indexing, `Length`, `for`, and `foreach`.

---

## Exercise 2 — Updating Array Elements

Create an employee array:

```csharp
string[] employees = { "Rahul", "Amit", "Raj", "Neha" };
```

Perform the following operations:

1. Print the original array.
2. Replace `"Rahul"` with `"Rohan"`.
3. Replace `"Neha"` with `"Priya"`.
4. Print the updated array.
5. Print the array length before and after updating.

**Expected updated array:**

```text
Rohan
Amit
Raj
Priya
```

**Concepts covered:** Array indexing, updating elements, fixed-size behavior.

---

## Exercise 3 — Manual Array Resizing

Create an array containing five products:

```csharp
string[] products = { "p1", "p2", "p3", "p4", "p5" };
```

Perform the following operations:

1. Create a new array with a capacity of seven elements.
2. Copy the existing five products into the new array.
3. Add two more products: `"p6"` and `"p7"`.
4. Assign the new array to the original variable.
5. Print all products.

**Expected output:**

```text
p1
p2
p3
p4
p5
p6
p7
```

Also try copying the elements using both:

- A `for` loop.
- `Array.Copy()`.

**Concepts covered:** Fixed-size arrays, copying, resizing by creating a new array.

---

## Exercise 4 — Reference Assignment vs Array.Copy()

Create the following arrays:

```csharp
int[] a = { 10, 20, 30 };

int[] b = a;

int[] x = { 10, 20, 30 };

int[] y = new int[3];

Array.Copy(x, y, x.Length);
```

Perform these operations:

1. Change `b[0]` to `100`.
2. Print `a[0]` and `b[0]`.
3. Change `y[0]` to `100`.
4. Print `x[0]` and `y[0]`.
5. Explain why the results are different.

**Questions to answer:**

- Why does changing `b[0]` also affect `a[0]`?
- Why does changing `y[0]` not affect `x[0]`?
- Are `a` and `b` pointing to the same array?
- Are `x` and `y` separate array objects?

**Concepts covered:** Reference types, reference assignment, copying array elements.

---

## Exercise 5 — Searching and Sorting

Create the following array:

```csharp
int[] digits = { 45, 12, 78, 23, 56, 10 };
```

Perform the following operations:

1. Print the original array.
2. Find the index of `23` using `Array.IndexOf()`.
3. Sort the array using `Array.Sort()`.
4. Print the sorted array.
5. Find the index of `23` again.
6. Reverse the array using `Array.Reverse()`.
7. Print the reversed array.
8. Print the total number of elements.

**Expected sorted array:**

```text
10 12 23 45 56 78
```

**Expected reversed array:**

```text
78 56 45 23 12 10
```

**Concepts covered:** `Array.Sort()`, `Array.Reverse()`, `Array.IndexOf()`, `Length`.

---

# Interview Questions

Answer these in your own words before checking the notes.

1. What is an array in C#?
2. Why is an array fixed-size?
3. Can we modify an existing array element?
4. What exception occurs when we access an invalid array index?
5. What is the difference between `Length`, `Count`, and `Capacity`?
6. What happens when one array variable is assigned to another?
7. How can we resize an array?
8. What is the difference between reference assignment and `Array.Copy()`?
9. What is the difference between fixed-size and immutable? Is an array immutable?
10. When would you choose an array over a `List<T>`?

---

# Stage 01 — Self-Assessment

After completing the exercises, assess your understanding.

| Topic | Status |
|---|---|
| Array declaration and initialization | [ ] |
| Indexing and accessing elements | [ ] |
| Fixed-size vs mutable | [ ] |
| Array resizing | [ ] |
| Reference assignment | [ ] |
| `Array.Copy()` | [ ] |
| `for` vs `foreach` | [ ] |
| Array utility methods | [ ] |
| Array vs List | [ ] |
| Time complexity basics | [ ] |

## Completion Criteria

Stage 01 is complete when:

- All five exercises compile and produce the expected results.
- You can explain reference assignment without referring to notes.
- You can explain why an array is fixed-size but mutable.
- You can answer the ten interview questions confidently.

**Rule:** Do not move to Stage 02 until the current stage is understood and completed.
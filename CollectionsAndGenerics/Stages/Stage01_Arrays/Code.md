below is the code for excercises.

```csharp
public class Code
{
    public static void Main(string[] args)
    {


        Console.WriteLine("-----------Excercise 1-----------");

        int[] numbers = {10, 20, 30, 40, 50};
        Console.Write("Printing array using for loop: ");
        for(int i = 0; i < numbers.Length; i++)
        {
            Console.Write($"{numbers[i]}\t");
        }

        Console.Write("\nPrinting array using foreach loop: ");
        foreach(int number in numbers)
        {
            Console.Write($"{number}\t");
        }

        Console.WriteLine($"\ncount: {numbers.Length}");
        Console.WriteLine($"first element: {numbers[0]}");
        Console.WriteLine($"last element: {numbers[numbers.Length-1]}");




        Console.WriteLine("\n-----------Excercise 2-----------");

        string[] employees = { "Rahul", "Amit", "Raj", "Neha"};
        Console.WriteLine($"length at start: {employees.Length}");

        Console.WriteLine("Employees before updating:");

        foreach(string employee in employees)
        {
            Console.Write($"{employee}\t");
        }

        employees[0] = "Rohan";
        employees[3] = "Priya";

        Console.WriteLine("\nEmployees after updating:");
        foreach(string employee in employees)
        {
            Console.Write($"{employee}\t");
        }

        Console.WriteLine($"\nlength at end: {employees.Length}");




        Console.WriteLine("\n-----------Excercise 3-----------");

        // below is not valid syntax, we cannot initialize array after declaring it.
        // string[] products = new string[5];
        // products = { "p1", "p2", "p3", "p4", "p5" };

        string[] products = { "p1", "p2", "p3", "p4", "p5" };

        string[] newProducts = new string[7];
        // Array.Copy(products, newProducts, products.Length);

        for(int i = 0; i < products.Length; i++)
        {
            newProducts[i] = products[i];
        }
        newProducts[5] = "p6";
        newProducts[6] = "p7";

        products = newProducts;

        foreach(string product in products)
        {
            Console.WriteLine(product);
        }







        Console.WriteLine("\n-----------Excercise 4-----------");

        int[] a = { 10, 20, 30 };
        int[] b = a;

        int[] x = { 10, 20, 30 };
        int[] y = new int[3];

        Array.Copy(x, y, x.Length);


        b[0] = 100;
        Console.WriteLine($"a[0]: {a[0]}");
        Console.WriteLine($"b[0]: {b[0]}");

        y[0] = 100;
        Console.WriteLine($"x[0]: {x[0]}");
        Console.WriteLine($"y[0]: {y[0]}");




        Console.WriteLine("\n-----------Excercise 5-----------");

        int[] digits = { 45, 12, 78, 23, 56, 10 };


        Console.WriteLine("digits before sorting");
        foreach(int digit in digits)
        {
            Console.Write($"{digit}\t");
        }


        Console.WriteLine($"\nIndex of 23 before sorting: {Array.IndexOf(digits, 23)}");
        Array.Sort(digits);
        Console.WriteLine($"Index of 23 after sorting: {Array.IndexOf(digits, 23)}");

        Console.WriteLine($"Length: {digits.Length}");

        Console.WriteLine("digits after sorting");
        foreach(int digit in digits)
        {
            Console.Write($"{digit}\t");
        }

        Console.WriteLine("\ndigits after reversing");
        Array.Reverse(digits);
        foreach(int digit in digits)
        {
            Console.Write($"{digit}\t");
        }




    }
}
```

#ValueTypesAndReferenc# Advanced C# - Revision Notes

## Value Types vs Reference Types

### Value Types

- Variable directly stores the data.
- Assignment creates a copy of the value.
- Changes to one variable do not affect the other.

Examples:
- int
- double
- decimal
- bool
- DateTime
- enum
- struct

### Example

```csharp
int a = 10;
int b = a;

b = 20;

Console.WriteLine(a); // 10
```

Memory:

```
a = 10
b = 20
```

---

### Reference Types

- Variable stores a reference to an object.
- Assignment copies the reference.
- Multiple variables can point to the same object.

Examples:
- class
- string
- array
- delegate
- interface

### Example

```csharp
Person p1 = new Person();
p1.Name = "John";

Person p2 = p1;

p2.Name = "Mike";

Console.WriteLine(p1.Name); // Mike
```

Memory:

```
p1 ----\
         ---> Person Object
p2 ----/
```

---

## Stack vs Heap

### Stack

Typically contains:

- Local variables
- Method parameters
- References to heap objects

Example:

```csharp
int x = 10;
Employee emp = new Employee();
```

Conceptually:

```
Stack
-----
x = 10
emp ---> Heap Object
```

---

### Heap

Stores objects created using `new`.

```csharp
Employee emp = new Employee();
```

```
Heap
----
Employee Object
```

---

### Interview Point

❌ Value types are always on the stack

❌ Reference types are always on the heap

✅ Correct Answer:

Storage depends on where the value is contained.

Example:

```csharp
struct Point
{
    public int X;
}

class Shape
{
    public Point Location;
}
```

`Location` is a value type stored inside a heap object.

---

## Struct Copying

Structs are value types.

Assignment copies the entire struct.

```csharp
struct Point
{
    public int X;
}

Point p1 = new Point();
p1.X = 10;

Point p2 = p1;

p2.X = 20;

Console.WriteLine(p1.X); // 10
```

Memory:

```
p1 = { X = 10 }
p2 = { X = 20 }
```

---

## Structs Can Contain References

```csharp
struct Address
{
    public string City;
}
```

Copying the struct copies the reference field.

```csharp
Address a1 = new Address();
a1.City = "Chennai";

Address a2 = a1;
```

Memory:

```
a1.City ----\
             ---> "Chennai"
a2.City ----/
```

Therefore:

```csharp
ReferenceEquals(a1.City, a2.City)
```

returns:

```text
true
```

---

## Method Parameter Passing

### Important Rule

By default, C# passes parameters by value.

This applies to:

- Value types
- Reference types

---

## Passing Value Types

```csharp
void Change(int n)
{
    n = 20;
}

int x = 10;

Change(x);

Console.WriteLine(x); // 10
```

Reason:

```
x copied into n
```

---

## Passing Reference Types

```csharp
class Employee
{
    public int Age;
}

void Change(Employee e)
{
    e.Age = 50;
}
```

```csharp
Employee emp = new Employee();
emp.Age = 25;

Change(emp);

Console.WriteLine(emp.Age); // 50
```

Reason:

The reference is copied.

```
emp ----\
         ---> Employee Object
e   ----/
```

Both point to the same object.

---

## Reassigning Reference Parameters

```csharp
void Change(Employee e)
{
    e = new Employee();
    e.Age = 50;
}
```

```csharp
Employee emp = new Employee();
emp.Age = 25;

Change(emp);

Console.WriteLine(emp.Age); // 25
```

Reason:

Only the local copy of the reference changes.

Before:

```
emp ----\
         ---> Employee(25)
e   ----/
```

After:

```
emp ---> Employee(25)

e   ---> Employee(50)
```

---

## ref Keyword

### Pass Variable By Reference

```csharp
void Change(ref int n)
{
    n = 20;
}

int x = 10;

Change(ref x);

Console.WriteLine(x); // 20
```

Reason:

`n` becomes an alias for `x`.

```
x
↑
|
n
```

---

### ref With Reference Types

```csharp
void Change(ref Employee e)
{
    e = new Employee();
    e.Age = 50;
}
```

```csharp
Employee emp = new Employee();
emp.Age = 25;

Change(ref emp);

Console.WriteLine(emp.Age); // 50
```

Reason:

Reassigning `e` also reassigns `emp`.

---

## Common Interview Questions

### Are reference types passed by reference?

❌ No

✅ Reference types are passed by value by default.

The copied value is the reference itself.

---

### Why can a method modify an object's properties?

Because both variables hold references to the same object.

---

### Are structs always stored on the stack?

❌ No

A struct can exist inside a heap object.

---

### What is copied during reference assignment?

```csharp
Person p2 = p1;
```

The reference is copied.

The object is not copied.

---

### What is copied during struct assignment?

```csharp
Point p2 = p1;
```

The entire struct value is copied.

---

## Golden Rule

Value Type Assignment:

```csharp
b = a;
```

Copies the data.

Reference Type Assignment:

```csharp
p2 = p1;
```

Copies the reference.

ref Parameter:

```csharp
Change(ref x);
```

Passes the actual variable itself.
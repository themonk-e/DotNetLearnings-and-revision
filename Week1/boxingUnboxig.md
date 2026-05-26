# C# Boxing & Unboxing - Quick Revision Notes

## What is Boxing?

Boxing is the process of converting a **value type** into a **reference type** (`object` or interface).

### Example

```csharp
int x = 10;

object obj = x; // Boxing
```

### What Happens Internally?

1. CLR allocates memory on the heap
2. Creates an object
3. Copies the value into the object
4. Stores the reference in `obj`

Conceptually:

```text
Stack
-----
x = 10

obj ----> Heap Object
           Value = 10
```

---

## What is Unboxing?

Unboxing is extracting a value type from a boxed object.

### Example

```csharp
object obj = 10;

int x = (int)obj; // Unboxing
```

### What Happens Internally?

1. CLR checks the boxed type
2. Extracts the value
3. Copies it into the destination variable

---

## Boxing vs Unboxing

### Boxing

```csharp
int x = 10;

object obj = x;
```

Result:

```text
Value Type -> Reference Type
```

---

### Unboxing

```csharp
object obj = 10;

int x = (int)obj;
```

Result:

```text
Reference Type -> Value Type
```

---

## Unboxing Requires Explicit Cast

Correct:

```csharp
object obj = 10;

int x = (int)obj;
```

Incorrect:

```csharp
object obj = 10;

int x = obj; // Compile Error
```

---

## Invalid Unboxing

```csharp
object obj = 10;

long value = (long)obj;
```

Throws:

```text
InvalidCastException
```

Reason:

The boxed type is `Int32`, not `Int64`.

Correct:

```csharp
long value = (int)obj;
```

---

## When Does Boxing Occur?

### Assignment To object

```csharp
int x = 10;

object obj = x;
```

✅ Boxing

---

### Assignment To Interface

```csharp
int x = 10;

IComparable c = x;
```

✅ Boxing

Reason:

Value type converted to interface reference.

---

### ArrayList

```csharp
ArrayList list = new();

list.Add(10);
```

✅ Boxing

Reason:

ArrayList stores objects.

```csharp
Add(object value)
```

---

## When Boxing Does NOT Occur

### Value Copy

```csharp
int x = 10;

int y = x;
```

❌ No Boxing

---

### Generic Collections

```csharp
List<int> list = new();

list.Add(10);
```

❌ No Boxing

Reason:

Generics store `int` directly.

---

## Why Boxing Is Expensive

Each boxing operation may:

- Allocate memory on heap
- Copy value
- Create garbage for GC
- Reduce performance

Example:

```csharp
for(int i = 0; i < 1000000; i++)
{
    object obj = i;
}
```

Potentially creates 1 million boxed objects.

---

## Nullable<T> Boxing

### Nullable With Value

```csharp
int? x = 10;

object obj = x;
```

✅ Boxing occurs

Special Rule:

CLR boxes the underlying value (`Int32`), not the `Nullable<int>` wrapper.

```csharp
Console.WriteLine(obj.GetType().Name);
```

Output:

```text
Int32
```

---

### Nullable With Null

```csharp
int? x = null;

object obj = x;
```

Result:

```text
obj == null
```

No boxed object is created.

---

## ReferenceEquals With Boxed Values

```csharp
object a = 10;
object b = 10;

Console.WriteLine(ReferenceEquals(a, b));
```

Output:

```text
False
```

Reason:

```text
a ---> Box #1 (10)

b ---> Box #2 (10)
```

Different heap objects.

---

## Interview Questions

### Is Boxing a Compile-Time or Runtime Operation?

Runtime operation.

---

### Does Boxing Allocate Memory?

Yes, on the heap.

---

### Why Were Generics Introduced?

One major reason:

Avoid boxing/unboxing overhead.

```csharp
List<int>
```

stores integers directly without boxing.

---

## Golden Interview Answer

> Boxing is the process of converting a value type into an object or interface reference. The CLR allocates a heap object and copies the value into it. Unboxing extracts the value type from the boxed object and requires an explicit cast. Excessive boxing can hurt performance because it creates heap allocations and increases garbage collection pressure.

---

## Quick Rules To Remember

### Boxing

```csharp
Value Type -> object/interface
```

### Unboxing

```csharp
object/interface -> Value Type
```

### Boxing Creates

- Heap allocation
- Object creation
- GC pressure

### Generics

```csharp
List<int>
```

Avoid boxing.

### Nullable<int>

```csharp
int? x = 10;
object obj = x;
```

Boxes underlying `Int32`.

### ReferenceEquals

Two boxed values are different objects:

```csharp
object a = 10;
object b = 10;

ReferenceEquals(a, b) // False
```
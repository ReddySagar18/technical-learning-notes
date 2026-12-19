# Python — Built-in Data Structures

## 1. Introduction

Python provides built-in data structures to store, organize and manipulate collections of data.

The four commonly used data structures are:

- List
- Tuple
- Set
- Dictionary

## 2. Lists

A list is an ordered, mutable collection that allows duplicate elements and supports indexing.

### Creating a List

```python
numbers = [10, 20, 30, 20]
```

### Common Operations

```python
numbers = [10, 20, 30]

numbers.append(40)       # Add element at the end
numbers.insert(1, 15)    # Insert at a specific index
numbers.remove(20)       # Remove first matching element
numbers.pop()            # Remove and return last element

print(numbers)
```

### Important List Methods

| Method | Description | Average Time Complexity |
|---|---|---|
| `append()` | Adds an element at the end | O(1) amortized |
| `insert()` | Inserts an element at an index | O(n) |
| `remove()` | Removes the first matching element | O(n) |
| `pop()` | Removes and returns an element | O(1) at end |
| `index()` | Finds the first matching element | O(n) |
| `count()` | Counts occurrences of an element | O(n) |
| `sort()` | Sorts the list in place | O(n log n) |
| `reverse()` | Reverses the list in place | O(n) |

### List Slicing

Slicing is used to access a portion of a list.

**Syntax:** `list[start:stop:step]`

```python
numbers = [10, 20, 30, 40, 50]

print(numbers[1:4])   # [20, 30, 40]
print(numbers[::-1])  # [50, 40, 30, 20, 10]
```

## 3. Tuples

A tuple is an ordered, immutable collection that allows duplicate elements and supports indexing.

### Creating a Tuple

```python
coordinates = (10, 20, 30)
```

### Accessing Elements

```python
print(coordinates[0])
print(coordinates[-1])
```

**Output:**
```text
10
30
```

### Important Characteristics

- Tuples cannot be modified after creation.
- They allow duplicate elements.
- They support indexing and slicing.
- They can contain different data types.
- A single-element tuple requires a trailing comma.

```python
single_value = (10,)
```

### Tuple Methods

| Method | Description | Time Complexity |
|---|---|---|
| `count()` | Counts occurrences of an element | O(n) |
| `index()` | Returns the first matching index | O(n) |

## 4. Sets

A set is an unordered collection of unique elements. It does not support indexing and is useful for removing duplicates and performing mathematical set operations.

### Creating a Set

```python
numbers = {10, 20, 30, 20}

print(numbers)
```

The resulting set contains only `10`, `20` and `30`. Its display order is not guaranteed.

### Common Operations

```python
numbers = {10, 20, 30}

numbers.add(40)
numbers.remove(20)
numbers.discard(50)
```

### Set Operations

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a.union(b))
print(a.intersection(b))
print(a.difference(b))
print(a.symmetric_difference(b))
```

| Operation | Description |
|---|---|
| Union | Combines elements from both sets |
| Intersection | Returns common elements |
| Difference | Returns elements present in the first set but not the second |
| Symmetric difference | Returns elements present in either set, but not both |

### Important Set Methods

| Method | Description |
|---|---|
| `add()` | Adds an element |
| `remove()` | Removes an element; raises KeyError if absent |
| `discard()` | Removes an element without raising an error if absent |
| `pop()` | Removes and returns an arbitrary element |
| `clear()` | Removes all elements |

Set elements must be hashable.

## 5. Dictionaries

A dictionary stores data in key-value pairs. It is mutable, preserves insertion order and uses unique keys.

### Creating a Dictionary

```python
employee = {
    "name": "Sagar",
    "age": 20,
    "department": "Engineering"
}
```

### Accessing and Modifying Values

```python
print(employee["name"])

employee["age"] = 21
employee["city"] = "Chennai"
```

### Common Dictionary Methods

| Method | Description | Average Time Complexity |
|---|---|---|
| `get()` | Retrieves a value using a key | O(1) |
| `keys()` | Returns a view of dictionary keys | O(1) |
| `values()` | Returns a view of dictionary values | O(1) |
| `items()` | Returns a view of key-value pairs | O(1) |
| `update()` | Adds or updates entries | O(k) |
| `pop()` | Removes an entry using its key | O(1) |
| `clear()` | Removes all entries | O(n) |

Dictionary keys must be hashable. Values can be of any data type.

## 6. Comparison of Data Structures

| Property | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Ordered | Yes | Yes | No guaranteed order | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | No | Keys: No |
| Indexing | Yes | Yes | No | Access by key |
| Main purpose | General collection | Fixed collection | Unique elements | Key-value mapping |

## 7. Choosing the Right Data Structure

- **List:** When an ordered collection needs modification.
- **Tuple:** When an ordered collection should remain unchanged.
- **Set:** When unique elements or efficient membership checks are required.
- **Dictionary:** When data needs to be stored and retrieved using keys.

## 8. Important Interview Concepts

1. List vs Tuple.
2. List vs Set.
3. Set vs Dictionary.
4. Mutable vs Immutable collections.
5. How dictionaries use hashing.
6. Why dictionary keys must be hashable.
7. Why set membership checks are generally O(1) on average.
8. Difference between `remove()`, `pop()` and `discard()`.

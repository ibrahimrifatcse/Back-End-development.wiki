Sure! Here are the code examples for each scenario:

1. Take input from the user for list, tuple, set, and dictionary:

```python
# Example 1: Take input from user for list
user_input_list = input("Enter elements separated by spaces: ").split()
print("List:", user_input_list)

# Example 2: Take input from user for tuple
user_input_tuple = tuple(input("Enter elements separated by spaces: ").split())
print("Tuple:", user_input_tuple)

# Example 3: Take input from user for set
user_input_set = set(input("Enter elements separated by spaces: ").split())
print("Set:", user_input_set)

# Example 4: Take input from user for dictionary
user_input_dict = {}
while True:
    key = input("Enter key (or 'done' to stop): ")
    if key == 'done':
        break
    value = input("Enter value for key '{}': ".format(key))
    user_input_dict[key] = value
print("Dictionary:", user_input_dict)
```

2. Take input from the user for nested list, nested tuple, nested set, and nested dictionary:

```python
# Example 1: Take input from user for nested list
nested_list = [[int(num) for num in input("Enter elements of inner list separated by spaces: ").split()] for _ in range(int(input("Enter the number of inner lists: ")))]
print("Nested List:", nested_list)

# Example 2: Take input from user for nested tuple
nested_tuple = tuple((int(num) for num in input("Enter elements separated by spaces: ").split()) for _ in range(int(input("Enter the number of tuples: "))))
print("Nested Tuple:", nested_tuple)

# Example 3: Take input from user for nested set
nested_set = {frozenset(input("Enter elements of inner set separated by spaces: ").split()) for _ in range(int(input("Enter the number of inner sets: ")))}
print("Nested Set:", nested_set)

# Example 4: Take input from user for nested dictionary
nested_dict = {}
while True:
    inner_dict = {}
    while True:
        key = input("Enter key for inner dictionary (or 'done' to stop): ")
        if key == 'done':
            break
        value = input("Enter value for key '{}': ".format(key))
        inner_dict[key] = value
    dict_name = input("Enter name for the inner dictionary (or 'done' to stop): ")
    if dict_name == 'done':
        break
    nested_dict[dict_name] = inner_dict
print("Nested Dictionary:", nested_dict)
```

3. Using loops, take input from the user for list, tuple, set, and dictionary:

```python
# Example 1: Take input from user for list using loop
user_input_list = input("Enter elements separated by spaces: ").split()
user_input_list = [int(element) for element in user_input_list]
print("List:", user_input_list)

# Example 2: Take input from user for tuple using loop
user_input_tuple = tuple(int(num) for num in input("Enter elements separated by spaces: ").split())
print("Tuple:", user_input_tuple)

# Example 3: Take input from user for set using loop
user_input_set = set(int(num) for num in input("Enter elements separated by spaces: ").split())
print("Set:", user_input_set)

# Example 4: Take input from user for dictionary using loop
user_input_dict = {}
while True:
    key = input("Enter key (or 'done' to stop): ")
    if key == 'done':
        break
    value = int(input("Enter value for key '{}': ".format(key)))
    user_input_dict[key] = value
print("Dictionary:", user_input_dict)
```

4. Using loops, take input from the user for nested list, nested tuple, nested set, and nested dictionary:

```python
# Example 1: Take input from user for nested list using loops
nested_list = []
inner_list_size = int(input("Enter the size of inner lists: "))
num_inner_lists = int(input("Enter the number of inner lists: "))
for _ in range(num_inner_lists):
    inner_list = [int(num) for num in input("Enter elements of inner list separated by spaces: ").split()]
    nested_list.append(inner_list)
print("Nested List:", nested_list)

# Example 2: Take input from user for nested tuple using loops
nested_tuple = ()
num_tuples = int(input("Enter the number of tuples: "))
for _ in range(num_tuples):
    inner_tuple = tuple(int(num) for num in input("Enter elements separated by spaces: ").split())
    nested_tuple += (inner_tuple,)
print("Nested Tuple:", nested_tuple)

# Example 3: Take input from user for nested set using loops
nested_set = set()
num_inner_sets = int(input("Enter the number of inner sets: "))
for _ in range(num_inner_sets):
    inner_set = frozenset(input("Enter elements of inner set separated by spaces: ").split())
    nested_set.add(inner_set)
print("Nested Set:", nested_set)

# Example 4: Take input from user for nested dictionary using loops
nested_dict = {}
while True:
    inner_dict = {}
    while True:
        key = input("Enter key for inner dictionary (or 'done' to stop): ")
        if key == 'done':
            break
        value = int(input("Enter value for key '{}': ".format(key)))
        inner_dict[key] = value
    dict_name = input("Enter name for the inner dictionary (or 'done' to stop): ")
    if dict_name == 'done':
        break
    nested_dict[dict_name] = inner_dict
print("Nested Dictionary:", nested_dict)
```
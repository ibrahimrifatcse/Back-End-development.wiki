  
```python
# Topic: Dictionary

# In a normal dictionary, to locate a word, you look it up
# by the first letter and then use the alphabetical
# ordering system to find its location:
# c
# compile
# compost
# computer

# Dictionaries access values based on keys and not on index
# position.

sample_dict = {1: 'coffe', 2: 'apple', 3: 'orange'}
print(sample_dict[1])

# I can change items in the dictionary
sample_dict[1] = 'nut'

## Example:
employee_dict = {
    12345: {
        "id": "12345",
        "name": "John",
        "department": "Kitchen"
    },
    12458: {
        "id": "12458",
        "name": "Paul",
        "department": "House Floor"
    }
}

def get_employee_from_dict(id):
    return employee_dict[id]

print(get_employee_from_dict(12458))
## OUTPUT:
# {'id': 12458, 'name': 'Paul', 'department': 'House Floor'}

print(sample_dict)

del sample_dict[3]

print(sample_dict)

# We can use three different methods to iterate over the dictionary:
# 1. Iterating
# 2. Using the items() function
# 3. Using the values() function

my_d = {}

print(type(my_d))

my_a = {1: 'rifat', 'Name': 'rifat', 'rifat': '221902333'}
print(my_a['rifat'])
# Assign value
my_a['rifat'] = 'student name'

print(my_a['rifat'])

del my_a['rifat']

for x in my_a:
    print(x)

for key, value in my_a.items():
    print(str(key) + " : " + value)
```

 
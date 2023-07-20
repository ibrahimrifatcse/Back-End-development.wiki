## variables scope
* **Built-in scope**
* **Global scope**
* **Enclosing scope**
* **local scope**



![image](https://github.com/ibrahimrifatcse/Back-End-development/assets/101995954/e3eb793c-6355-4c34-9b6d-c250e3581cfe)

## Built-in Scope

```python
# Built-in scope example
print(len([1, 2, 3]))  # len() is a built-in function to get the length of a list


2. **Global Scope:**

```markdown
## Global Scope

```python
# Global scope example
global_var = 10

def my_function():
    global global_var
    global_var += 5

print(global_var)  # Output: 10
my_function()
print(global_var)  # Output: 15



3. **Enclosing Scope:**

```markdown
## Enclosing Scope

```python
# Enclosing scope example
def outer_function():
    x = 10

    def inner_function():
        nonlocal x
        x += 5
        print("Inner x:", x)

    inner_function()
    print("Outer x:", x)

outer_function()




4. **Local Scope:**

```markdown
## Local Scope

```python
# Local scope example
def my_function():
    local_var = 20
    print(local_var)

my_function()  # Output: 20
# print(local_var)  # This will raise an error since local_var is not accessible outside the function.


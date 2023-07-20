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

def get_total(a, b):
    #enclosed variable declared inside a function
    total = a + b

    def double_it():
        #local variable
        double = total * 2
        print(double)

    double_it()
    #double variable will not be accessible
    #print(double)

    return total
    
get_total(3,4)




3. **Enclosing Scope:**

def get_total(a, b):
    #enclosed variable declared inside a function
    total = a + b

    def double_it():
        #local variable
        double = total * 2
        print(double)

    double_it()
    #double variable will not be accessible
    #print(double)

    return total
    
get_total(3,4)





4. **Local Scope:**

def get_total(a, b):
    #local variable declared inside a function
    total = a + b;
    return total

print(get_total(5, 2))
7

# Accessing variable outside of the function:
print(5)
#NameError: name 'total' is not defined

```python

#we can store any kind of data type in list
list1 = [1,3,4,5,6,]
list2 = ['A','B','C']
list3 =['hellow',1,3,True]

for i in list1:
    print(i,end=" ")
# to print out entire list using asterisk sign
print(*list3)

print(list1, sep="  ")

list1.insert(len(list1),9)

print(list1,sep="")


#  example :
employee_list = [{"id":12345,"name":"ibrahim rifat",'dprt':"cse"},{'id':1236,'name':'tanveer','dprt':'cse'}]

def get_employee(id):
    for employee in employee_list:
        if employee['id'] == id:
           return employee
    
print(get_employee(12345))

# if I want add anything else in list at any time I can use append

list1.append(100);

print(*list1)     #output like : 1,2,3,4,5,6
print(list1,sep="") #output like [1,2,3,4,5,6]

# list extend using extend keyword
list1.extend([12,80,54,52])
print(*list1)     #output like : 1,2,3,4,5,6

# pop anything from list 
list1.pop(6)
print(*list1)

list1.insert(1,2)
print(*list1)

# we can delete anything using 'del' keyword

del list1[7]
print(*list1)

del list1

try:  
    print(*list1)
except NameError:
    print('list1 not found')
    
    
for i in list2:
    print(i,sep=" ")
`
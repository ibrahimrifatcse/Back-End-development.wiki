`'''in normal dictionary to locate a word  you look it
up by the first letter and then use the alphabetical
ordering system to find its location
c
compile 
compost
computer
'''
'''
dictionaries access values based on keys and not on index
position
'''

sample_dict ={1:'coffe', 2:'apple',3:'orange'}
print(sample_dict[1])

# i can change item in dictionary
sample_dict[1] = 'nut'

print(sample_dict)

del sample_dict[3]

print(sample_dict)

# we can use three difference methods to iterate over the dictionary
# iterating
#  standard
# Items()  function
# Values()  function

my_d = {}

print(type(my_d))

my_a = {1:'rifat','Name':'rifat','rifat':'221902333'}
print(my_a['rifat'])
#assign  value 
my_a['rifat'] = 'student name'

print(my_a['rifat'])

del my_a['rifat']

for x in my_a:
    print(x)
    
    
for key, value in my_a.items():
    print(str(key) +" : " + value)

`
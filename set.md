`# set don't allow duplicate values
set_a = {1,2,3,4,5,5}
print(set_a)

set_a.add(6)
set_a.add(5)

print(set_a)

set_b = {1,2,3,3,5,12,14,15}
#union operation
print(set_a.union(set_b))
#for the other option for union operation we can use "|" vertical symbol
print(set_a | set_b)

#intersection operation
print(set_a.intersection(set_b))

# for intersection operation we can use &
print(set_a & set_b)

print(set_a.difference(set_b))

# we can use difference by '-' symbol
print(set_a - set_b)

#symetric difference 
print(set_a.symmetric_difference(set_b))

#symetric difference using ^ operator
symmetric_diff = set_a ^ set_b
print(symmetric_diff)

# set doesn't contain an ordered index of all elements inside
#print(set_a[0])

`
`# kwargs or keyword args
# using that you could pass in any amouts of
# non-keyword arguments.

def sum_of(*args):
    sum = 0
    for x in args:
        sum+=x
    return sum
 


print(sum_of(5,6,3))

print(sum_of(2,4,5,6,43,2,2,4,2))

def sum_oo(**kargs):
    sum = 0
    for k, v in kargs.items():
        sum += v
    return round(sum,2)


print(sum_oo(coffe=2.66, cake = 43.5, juice= 2.57))`
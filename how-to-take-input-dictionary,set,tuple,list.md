`# Taking set input from the user
input_set = set(input("Enter elements separated by space: ").split())
print(input_set)

# Taking dictionary input from the user
input_dict = {}
while True:
    key = input("Enter key (or 'done' to finish): ")
    if key == 'done':
        break
    value = input("Enter value: ")
    input_dict[key] = value
print(input_dict)



# Taking tuple input from the user
input_tuple = tuple(input("Enter elements separated by space: ").split())
print(input_tuple)


# Taking list input from the user
input_list = input("Enter elements separated by space: ").split()
print(input_list)

`
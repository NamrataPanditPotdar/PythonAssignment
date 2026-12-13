Assign2Q3
a = 10
b = 10

print(id(a))

print(id(b))
 In above case a and b both refers to same integer object. Both variables have same id()
print(a is b) This returns true

a = [10]
b = [10]

print(id(a))

print(id(b))
Here a and b create two separate list objects though both list contains same value 10. They occupy different object identities. Both variable have different ids.
print(a is b) so this returns false

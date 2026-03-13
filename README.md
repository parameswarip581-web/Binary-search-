# Binary-search-
Practice program 
arr = [10, 20, 30, 40, 50]
key = int(raw_input("Enter number to search: "))
low = 0
high = len(arr) - 1
found = False
while low <= high:
    mid = (low + high) / 2
    if arr[mid] == key:
        print "Element found at position", mid
        found = True
        break
    elif arr[mid] < key:
        low = mid + 1
    else:
        high = mid - 1
if found == False:
print "Element not found"
OUTPUT:

Enter number to search: 40
Element found at position 3

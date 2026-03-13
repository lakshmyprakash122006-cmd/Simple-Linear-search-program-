# Simple-Linear-search-program-
Data structure practical program 
# Linear Search in a list

def linear_search(arr, key):
    for i in range(len(arr)):
        if arr[i] == key:
            return i  # return index if found
    return -1  # return -1 if not found

# Example usage
arr = [10, 20, 30, 40, 50]
key = int(input("Enter element to search: "))

index = linear_search(arr, key)
if index != -1:
    print(f"Element {key} found at index {index}")
else:
    print(f"Element {key} not found")

output:
    Enter element to search: 30
Element 30 found at index 2

# Arrays

## Overview
Arrays are the most fundamental data structure in programming. They store elements of the same type in contiguous memory locations, allowing efficient access by index.

## Key Concepts
- **Index-based access**: Elements accessed using numerical indices starting from 0
- **Fixed size**: Traditional arrays have a predetermined size
- **Contiguous memory**: Elements stored in adjacent memory locations
- **Random access**: O(1) time complexity for accessing any element

## Ruby Implementation

```ruby
# Creating arrays in Ruby
numbers = [1, 2, 3, 4, 5]
fruits = %w[apple banana cherry]
empty_array = []

# Array operations
puts numbers[0]        # Access first element: 1
puts numbers[-1]        # Access last element: 5
puts numbers.length     # Get array size: 5

# Adding elements
numbers << 6           # Add to end: [1, 2, 3, 4, 5, 6]
numbers.push(7)        # Add to end: [1, 2, 3, 4, 5, 6, 7]
numbers.unshift(0)     # Add to beginning: [0, 1, 2, 3, 4, 5, 6, 7]

# Removing elements
numbers.pop            # Remove last: [0, 1, 2, 3, 4, 5, 6]
numbers.shift          # Remove first: [1, 2, 3, 4, 5, 6]

# Array rotation example
def rotate_array(arr, k)
  n = arr.length
  k = k % n  # Handle cases where k > n
  arr[-k..-1] + arr[0...n-k]
end

# Example usage
original = [1, 2, 3, 4, 5]
rotated = rotate_array(original, 2)
puts rotated.inspect  # [4, 5, 1, 2, 3]

# Finding maximum subarray sum (Kadane's Algorithm)
def max_subarray_sum(arr)
  max_ending_here = max_so_far = arr[0]
  
  (1...arr.length).each do |i|
    max_ending_here = [arr[i], max_ending_here + arr[i]].max
    max_so_far = [max_so_far, max_ending_here].max
  end
  
  max_so_far
end

# Example
numbers = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
puts max_subarray_sum(numbers)  # 6 (from subarray [4, -1, 2, 1])
```

## Time & Space Complexity
- **Access**: O(1) - Direct index access
- **Search**: O(n) - Linear search through elements
- **Insertion**: O(n) - May need to shift elements
- **Deletion**: O(n) - May need to shift elements
- **Space**: O(n) - Stores n elements

## Use Cases
- **Data storage**: Storing collections of similar items
- **Mathematical operations**: Vectors, matrices
- **Caching**: Temporary storage of computed values
- **Buffer management**: Managing data streams
- **Lookup tables**: Fast access to indexed data

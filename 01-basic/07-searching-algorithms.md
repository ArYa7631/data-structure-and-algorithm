# Searching Algorithms

## Overview
Searching algorithms find the location of a target value within a data structure. The efficiency depends on whether the data is sorted and the structure being searched.

## Key Concepts
- **Linear search**: Sequential checking of elements
- **Binary search**: Divide and conquer approach for sorted data
- **Ternary search**: Three-way division for unimodal functions
- **Search space**: The range where the target might exist

## Ruby Implementation

```ruby
# Linear Search - O(n) time, O(1) space
def linear_search(arr, target)
  arr.each_with_index do |element, index|
    return index if element == target
  end
  -1
end

# Binary Search - O(log n) time, O(1) space (iterative)
def binary_search(arr, target)
  left = 0
  right = arr.length - 1
  
  while left <= right
    mid = (left + right) / 2
    
    if arr[mid] == target
      return mid
    elsif arr[mid] < target
      left = mid + 1
    else
      right = mid - 1
    end
  end
  
  -1
end

# Binary Search - O(log n) time, O(log n) space (recursive)
def binary_search_recursive(arr, target, left = 0, right = nil)
  right ||= arr.length - 1
  return -1 if left > right
  
  mid = (left + right) / 2
  
  if arr[mid] == target
    mid
  elsif arr[mid] < target
    binary_search_recursive(arr, target, mid + 1, right)
  else
    binary_search_recursive(arr, target, left, mid - 1)
  end
end

# Find first occurrence in sorted array
def find_first_occurrence(arr, target)
  left = 0
  right = arr.length - 1
  result = -1
  
  while left <= right
    mid = (left + right) / 2
    
    if arr[mid] == target
      result = mid
      right = mid - 1  # Continue searching left
    elsif arr[mid] < target
      left = mid + 1
    else
      right = mid - 1
    end
  end
  
  result
end

# Find last occurrence in sorted array
def find_last_occurrence(arr, target)
  left = 0
  right = arr.length - 1
  result = -1
  
  while left <= right
    mid = (left + right) / 2
    
    if arr[mid] == target
      result = mid
      left = mid + 1  # Continue searching right
    elsif arr[mid] < target
      left = mid + 1
    else
      right = mid - 1
    end
  end
  
  result
end

# Count occurrences in sorted array
def count_occurrences(arr, target)
  first = find_first_occurrence(arr, target)
  return 0 if first == -1
  
  last = find_last_occurrence(arr, target)
  last - first + 1
end

# Ternary Search - O(log₃ n) time, O(1) space
def ternary_search(arr, target)
  left = 0
  right = arr.length - 1
  
  while left <= right
    mid1 = left + (right - left) / 3
    mid2 = right - (right - left) / 3
    
    if arr[mid1] == target
      return mid1
    elsif arr[mid2] == target
      return mid2
    elsif target < arr[mid1]
      right = mid1 - 1
    elsif target > arr[mid2]
      left = mid2 + 1
    else
      left = mid1 + 1
      right = mid2 - 1
    end
  end
  
  -1
end

# Jump Search - O(√n) time, O(1) space
def jump_search(arr, target)
  n = arr.length
  step = Math.sqrt(n).to_i
  prev = 0
  
  # Find the block where target might be
  while arr[[step, n].min - 1] < target
    prev = step
    step += Math.sqrt(n).to_i
    return -1 if prev >= n
  end
  
  # Linear search in the block
  while arr[prev] < target
    prev += 1
    return -1 if prev == [step, n].min
  end
  
  arr[prev] == target ? prev : -1
end

# Interpolation Search - O(log log n) average, O(n) worst
def interpolation_search(arr, target)
  left = 0
  right = arr.length - 1
  
  while left <= right && target >= arr[left] && target <= arr[right]
    return left if left == right && arr[left] == target
    
    # Calculate position using interpolation formula
    pos = left + ((target - arr[left]) * (right - left)) / (arr[right] - arr[left])
    
    if arr[pos] == target
      return pos
    elsif arr[pos] < target
      left = pos + 1
    else
      right = pos - 1
    end
  end
  
  -1
end

# Search in rotated sorted array
def search_rotated_array(arr, target)
  left = 0
  right = arr.length - 1
  
  while left <= right
    mid = (left + right) / 2
    
    if arr[mid] == target
      return mid
    end
    
    # Check which half is sorted
    if arr[left] <= arr[mid]  # Left half is sorted
      if target >= arr[left] && target < arr[mid]
        right = mid - 1
      else
        left = mid + 1
      end
    else  # Right half is sorted
      if target > arr[mid] && target <= arr[right]
        left = mid + 1
      else
        right = mid - 1
      end
    end
  end
  
  -1
end

# Example usage
sorted_array = [1, 3, 5, 7, 9, 11, 13, 15, 17, 19]
rotated_array = [4, 5, 6, 7, 0, 1, 2]

puts "Linear Search: #{linear_search(sorted_array, 7)}"           # 3
puts "Binary Search: #{binary_search(sorted_array, 7)}"          # 3
puts "Binary Search Recursive: #{binary_search_recursive(sorted_array, 7)}"  # 3
puts "Ternary Search: #{ternary_search(sorted_array, 7)}"       # 3
puts "Jump Search: #{jump_search(sorted_array, 7)}"             # 3
puts "Interpolation Search: #{interpolation_search(sorted_array, 7)}"  # 3
puts "Search Rotated: #{search_rotated_array(rotated_array, 0)}" # 4

# Search in array with duplicates
duplicate_array = [1, 2, 2, 2, 3, 4, 5]
puts "First occurrence: #{find_first_occurrence(duplicate_array, 2)}"  # 1
puts "Last occurrence: #{find_last_occurrence(duplicate_array, 2)}"    # 3
puts "Count occurrences: #{count_occurrences(duplicate_array, 2)}"     # 3
```

## Time & Space Complexity
- **Linear Search**: O(n) time, O(1) space
- **Binary Search**: O(log n) time, O(1) space
- **Ternary Search**: O(log₃ n) time, O(1) space
- **Jump Search**: O(√n) time, O(1) space
- **Interpolation Search**: O(log log n) average, O(n) worst case

## Use Cases
- **Sorted arrays**: Binary search for efficient lookup
- **Unsorted arrays**: Linear search for simple cases
- **Large datasets**: Jump search for better performance than linear
- **Uniformly distributed data**: Interpolation search for optimal performance
- **Rotated arrays**: Modified binary search for circular data

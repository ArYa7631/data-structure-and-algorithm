# Sorting Algorithms

## Overview
Sorting algorithms arrange elements in a specific order (ascending or descending). Different algorithms have different time complexities and are suitable for different scenarios based on data size and characteristics.

## Key Concepts
- **Comparison-based**: Most sorting algorithms compare elements
- **Stable sorting**: Maintains relative order of equal elements
- **In-place**: Uses constant extra memory
- **Adaptive**: Performance improves with partially sorted data

## Ruby Implementation

```ruby
# Bubble Sort - O(n²) time, O(1) space
def bubble_sort(arr)
  n = arr.length
  (0...n).each do |i|
    swapped = false
    (0...n-i-1).each do |j|
      if arr[j] > arr[j+1]
        arr[j], arr[j+1] = arr[j+1], arr[j]
        swapped = true
      end
    end
    break unless swapped  # Early termination if no swaps
  end
  arr
end

# Selection Sort - O(n²) time, O(1) space
def selection_sort(arr)
  n = arr.length
  (0...n-1).each do |i|
    min_idx = i
    (i+1...n).each do |j|
      min_idx = j if arr[j] < arr[min_idx]
    end
    arr[i], arr[min_idx] = arr[min_idx], arr[i] if min_idx != i
  end
  arr
end

# Insertion Sort - O(n²) time, O(1) space, stable
def insertion_sort(arr)
  (1...arr.length).each do |i|
    key = arr[i]
    j = i - 1
    
    while j >= 0 && arr[j] > key
      arr[j + 1] = arr[j]
      j -= 1
    end
    
    arr[j + 1] = key
  end
  arr
end

# Merge Sort - O(n log n) time, O(n) space, stable
def merge_sort(arr)
  return arr if arr.length <= 1
  
  mid = arr.length / 2
  left = merge_sort(arr[0...mid])
  right = merge_sort(arr[mid...arr.length])
  
  merge(left, right)
end

def merge(left, right)
  result = []
  i = j = 0
  
  while i < left.length && j < right.length
    if left[i] <= right[j]
      result << left[i]
      i += 1
    else
      result << right[j]
      j += 1
    end
  end
  
  result.concat(left[i...left.length])
  result.concat(right[j...right.length])
  result
end

# Quick Sort - O(n log n) average, O(n²) worst, O(log n) space
def quick_sort(arr, low = 0, high = arr.length - 1)
  if low < high
    pivot_index = partition(arr, low, high)
    quick_sort(arr, low, pivot_index - 1)
    quick_sort(arr, pivot_index + 1, high)
  end
  arr
end

def partition(arr, low, high)
  pivot = arr[high]
  i = low - 1
  
  (low...high).each do |j|
    if arr[j] <= pivot
      i += 1
      arr[i], arr[j] = arr[j], arr[i]
    end
  end
  
  arr[i + 1], arr[high] = arr[high], arr[i + 1]
  i + 1
end

# Heap Sort - O(n log n) time, O(1) space
def heap_sort(arr)
  n = arr.length
  
  # Build max heap
  (n / 2 - 1).downto(0) do |i|
    heapify(arr, n, i)
  end
  
  # Extract elements from heap
  (n - 1).downto(1) do |i|
    arr[0], arr[i] = arr[i], arr[0]
    heapify(arr, i, 0)
  end
  
  arr
end

def heapify(arr, n, i)
  largest = i
  left = 2 * i + 1
  right = 2 * i + 2
  
  largest = left if left < n && arr[left] > arr[largest]
  largest = right if right < n && arr[right] > arr[largest]
  
  if largest != i
    arr[i], arr[largest] = arr[largest], arr[i]
    heapify(arr, n, largest)
  end
end

# Counting Sort - O(n + k) time, O(k) space, stable
def counting_sort(arr, max_value = nil)
  max_value ||= arr.max
  count = Array.new(max_value + 1, 0)
  
  # Count occurrences
  arr.each { |num| count[num] += 1 }
  
  # Build output array
  output = []
  count.each_with_index do |freq, num|
    freq.times { output << num }
  end
  
  output
end

# Radix Sort - O(d * (n + k)) time, O(n + k) space, stable
def radix_sort(arr)
  max_num = arr.max
  exp = 1
  
  while max_num / exp > 0
    counting_sort_by_digit(arr, exp)
    exp *= 10
  end
  
  arr
end

def counting_sort_by_digit(arr, exp)
  n = arr.length
  output = Array.new(n)
  count = Array.new(10, 0)
  
  # Count occurrences
  arr.each { |num| count[(num / exp) % 10] += 1 }
  
  # Change count to positions
  (1...10).each { |i| count[i] += count[i - 1] }
  
  # Build output array
  (n - 1).downto(0) do |i|
    digit = (arr[i] / exp) % 10
    output[count[digit] - 1] = arr[i]
    count[digit] -= 1
  end
  
  # Copy output back to original array
  arr.replace(output)
end

# Example usage
numbers = [64, 34, 25, 12, 22, 11, 90]

puts "Original: #{numbers}"
puts "Bubble Sort: #{bubble_sort(numbers.dup)}"
puts "Selection Sort: #{selection_sort(numbers.dup)}"
puts "Insertion Sort: #{insertion_sort(numbers.dup)}"
puts "Merge Sort: #{merge_sort(numbers.dup)}"
puts "Quick Sort: #{quick_sort(numbers.dup)}"
puts "Heap Sort: #{heap_sort(numbers.dup)}"
puts "Counting Sort: #{counting_sort(numbers.dup)}"
puts "Radix Sort: #{radix_sort(numbers.dup)}"
```

## Time & Space Complexity
- **Bubble Sort**: O(n²) time, O(1) space
- **Selection Sort**: O(n²) time, O(1) space
- **Insertion Sort**: O(n²) time, O(1) space
- **Merge Sort**: O(n log n) time, O(n) space
- **Quick Sort**: O(n log n) average, O(n²) worst, O(log n) space
- **Heap Sort**: O(n log n) time, O(1) space
- **Counting Sort**: O(n + k) time, O(k) space
- **Radix Sort**: O(d * (n + k)) time, O(n + k) space

## Use Cases
- **Small datasets**: Insertion sort for nearly sorted data
- **General purpose**: Quick sort for average performance
- **Stable sorting**: Merge sort when stability is required
- **Memory constrained**: Heap sort for in-place sorting
- **Integer sorting**: Counting/Radix sort for specific ranges

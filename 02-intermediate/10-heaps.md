# Heaps

## Overview
A heap is a complete binary tree that satisfies the heap property. In a max-heap, parent nodes are greater than or equal to their children. In a min-heap, parent nodes are smaller than or equal to their children.

## Key Concepts
- **Complete binary tree**: All levels filled except possibly the last
- **Heap property**: Parent-child relationship maintained
- **Max-heap**: Parent ≥ children
- **Min-heap**: Parent ≤ children
- **Array representation**: Efficient storage using array indices

## Ruby Implementation

```ruby
# Min Heap implementation
class MinHeap
  def initialize
    @heap = []
  end
  
  # Insert element into heap
  def insert(val)
    @heap << val
    heapify_up(@heap.length - 1)
  end
  
  # Extract minimum element
  def extract_min
    return nil if @heap.empty?
    
    min = @heap[0]
    @heap[0] = @heap.pop
    
    heapify_down(0) unless @heap.empty?
    min
  end
  
  # Get minimum without removing
  def peek
    @heap.first
  end
  
  # Check if heap is empty
  def empty?
    @heap.empty?
  end
  
  # Get heap size
  def size
    @heap.length
  end
  
  private
  
  def heapify_up(index)
    return if index == 0
    
    parent = (index - 1) / 2
    if @heap[index] < @heap[parent]
      @heap[index], @heap[parent] = @heap[parent], @heap[index]
      heapify_up(parent)
    end
  end
  
  def heapify_down(index)
    smallest = index
    left = 2 * index + 1
    right = 2 * index + 2
    
    if left < @heap.length && @heap[left] < @heap[smallest]
      smallest = left
    end
    
    if right < @heap.length && @heap[right] < @heap[smallest]
      smallest = right
    end
    
    if smallest != index
      @heap[index], @heap[smallest] = @heap[smallest], @heap[index]
      heapify_down(smallest)
    end
  end
end

# Max Heap implementation
class MaxHeap
  def initialize
    @heap = []
  end
  
  def insert(val)
    @heap << val
    heapify_up(@heap.length - 1)
  end
  
  def extract_max
    return nil if @heap.empty?
    
    max = @heap[0]
    @heap[0] = @heap.pop
    
    heapify_down(0) unless @heap.empty?
    max
  end
  
  def peek
    @heap.first
  end
  
  def empty?
    @heap.empty?
  end
  
  def size
    @heap.length
  end
  
  private
  
  def heapify_up(index)
    return if index == 0
    
    parent = (index - 1) / 2
    if @heap[index] > @heap[parent]
      @heap[index], @heap[parent] = @heap[parent], @heap[index]
      heapify_up(parent)
    end
  end
  
  def heapify_down(index)
    largest = index
    left = 2 * index + 1
    right = 2 * index + 2
    
    if left < @heap.length && @heap[left] > @heap[largest]
      largest = left
    end
    
    if right < @heap.length && @heap[right] > @heap[largest]
      largest = right
    end
    
    if largest != index
      @heap[index], @heap[largest] = @heap[largest], @heap[index]
      heapify_down(largest)
    end
  end
end

# Priority Queue using heap
class PriorityQueue
  def initialize
    @heap = []
  end
  
  def enqueue(element, priority)
    @heap << { element: element, priority: priority }
    heapify_up(@heap.length - 1)
  end
  
  def dequeue
    return nil if @heap.empty?
    
    return @heap.pop[:element] if @heap.length == 1
    
    max = @heap[0][:element]
    @heap[0] = @heap.pop
    heapify_down(0)
    max
  end
  
  def peek
    @heap.empty? ? nil : @heap[0][:element]
  end
  
  def empty?
    @heap.empty?
  end
  
  private
  
  def heapify_up(index)
    return if index == 0
    
    parent = (index - 1) / 2
    if @heap[index][:priority] > @heap[parent][:priority]
      @heap[index], @heap[parent] = @heap[parent], @heap[index]
      heapify_up(parent)
    end
  end
  
  def heapify_down(index)
    largest = index
    left = 2 * index + 1
    right = 2 * index + 2
    
    if left < @heap.length && @heap[left][:priority] > @heap[largest][:priority]
      largest = left
    end
    
    if right < @heap.length && @heap[right][:priority] > @heap[largest][:priority]
      largest = right
    end
    
    if largest != index
      @heap[index], @heap[largest] = @heap[largest], @heap[index]
      heapify_down(largest)
    end
  end
end

# Heap Sort implementation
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

# Find kth largest element
def find_kth_largest(nums, k)
  min_heap = MinHeap.new
  
  nums.each do |num|
    min_heap.insert(num)
    min_heap.extract_min if min_heap.size > k
  end
  
  min_heap.peek
end

# Merge k sorted arrays
def merge_k_sorted_arrays(arrays)
  pq = PriorityQueue.new
  result = []
  
  # Initialize priority queue with first element from each array
  arrays.each_with_index do |arr, i|
    pq.enqueue([arr[0], i, 0], -arr[0]) if arr.any?
  end
  
  while !pq.empty?
    val, arr_idx, elem_idx = pq.dequeue
    result << val
    
    # Add next element from the same array
    if elem_idx + 1 < arrays[arr_idx].length
      pq.enqueue([arrays[arr_idx][elem_idx + 1], arr_idx, elem_idx + 1], 
                 -arrays[arr_idx][elem_idx + 1])
    end
  end
  
  result
end

# Example usage
min_heap = MinHeap.new
[3, 1, 4, 1, 5, 9, 2, 6].each { |val| min_heap.insert(val) }

puts "Min heap elements:"
while !min_heap.empty?
  print "#{min_heap.extract_min} "
end
puts

max_heap = MaxHeap.new
[3, 1, 4, 1, 5, 9, 2, 6].each { |val| max_heap.insert(val) }

puts "Max heap elements:"
while !max_heap.empty?
  print "#{max_heap.extract_max} "
end
puts

# Priority queue example
pq = PriorityQueue.new
pq.enqueue("Task A", 3)
pq.enqueue("Task B", 1)
pq.enqueue("Task C", 5)

puts "Priority queue:"
while !pq.empty?
  puts pq.dequeue
end

# Heap sort example
numbers = [64, 34, 25, 12, 22, 11, 90]
puts "Heap sorted: #{heap_sort(numbers.dup)}"

# Find kth largest
puts "3rd largest: #{find_kth_largest([3, 1, 4, 1, 5, 9, 2, 6], 3)}"

# Merge k sorted arrays
arrays = [[1, 4, 7], [2, 5, 8], [3, 6, 9]]
puts "Merged: #{merge_k_sorted_arrays(arrays)}"
```

## Time & Space Complexity
- **Insert**: O(log n) time
- **Extract min/max**: O(log n) time
- **Peek**: O(1) time
- **Heapify**: O(log n) time
- **Heap sort**: O(n log n) time
- **Space**: O(n) for storing n elements

## Use Cases
- **Priority queues**: Task scheduling systems
- **Heap sort**: In-place sorting algorithm
- **Top K problems**: Finding largest/smallest elements
- **Median maintenance**: Running median calculation
- **Graph algorithms**: Dijkstra's shortest path

# Queues

## Overview
A queue is a linear data structure that follows the FIFO (First In, First Out) principle. Elements are added at the rear and removed from the front, similar to a line of people waiting.

## Key Concepts
- **FIFO principle**: First element added is the first to be removed
- **Front/Rear**: Elements added at rear, removed from front
- **Enqueue**: Add element to the rear
- **Dequeue**: Remove element from the front
- **Peek**: View front element without removing it

## Ruby Implementation

```ruby
# Queue implementation using array
class Queue
  def initialize
    @elements = []
  end
  
  # Add element to rear
  def enqueue(element)
    @elements.push(element)
  end
  
  # Remove element from front
  def dequeue
    @elements.shift
  end
  
  # View front element without removing
  def front
    @elements.first
  end
  
  # Check if queue is empty
  def empty?
    @elements.empty?
  end
  
  # Get queue size
  def size
    @elements.length
  end
  
  # Display queue contents
  def display
    @elements
  end
end

# Example usage
queue = Queue.new
queue.enqueue(1)
queue.enqueue(2)
queue.enqueue(3)

puts queue.front       # 1
puts queue.dequeue     # 1
puts queue.display     # [2, 3]

# Circular Queue implementation
class CircularQueue
  def initialize(capacity)
    @capacity = capacity
    @elements = Array.new(capacity)
    @front = @rear = 0
    @count = 0
  end
  
  def enqueue(element)
    return false if full?
    
    @elements[@rear] = element
    @rear = (@rear + 1) % @capacity
    @count += 1
    true
  end
  
  def dequeue
    return nil if empty?
    
    element = @elements[@front]
    @elements[@front] = nil
    @front = (@front + 1) % @capacity
    @count -= 1
    element
  end
  
  def front
    empty? ? nil : @elements[@front]
  end
  
  def empty?
    @count == 0
  end
  
  def full?
    @count == @capacity
  end
  
  def size
    @count
  end
end

# Priority Queue implementation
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
    left = 2 * index + 1
    right = 2 * index + 2
    largest = index
    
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

# Example usage of priority queue
pq = PriorityQueue.new
pq.enqueue("Task 1", 3)
pq.enqueue("Task 2", 1)
pq.enqueue("Task 3", 5)

puts pq.dequeue  # "Task 3" (highest priority)
puts pq.dequeue  # "Task 1"
puts pq.dequeue  # "Task 2"

# Breadth-First Search using queue
def bfs(graph, start)
  visited = Set.new
  queue = Queue.new
  result = []
  
  queue.enqueue(start)
  visited.add(start)
  
  while !queue.empty?
    current = queue.dequeue
    result << current
    
    graph[current]&.each do |neighbor|
      unless visited.include?(neighbor)
        visited.add(neighbor)
        queue.enqueue(neighbor)
      end
    end
  end
  
  result
end

# Example graph
graph = {
  'A' => ['B', 'C'],
  'B' => ['A', 'D', 'E'],
  'C' => ['A', 'F'],
  'D' => ['B'],
  'E' => ['B', 'F'],
  'F' => ['C', 'E']
}

puts bfs(graph, 'A').inspect  # ["A", "B", "C", "D", "E", "F"]
```

## Time & Space Complexity
- **Enqueue**: O(1) - Add to end of array
- **Dequeue**: O(1) - Remove from beginning (with circular queue)
- **Front**: O(1) - Access first element
- **Search**: O(n) - Linear search through elements
- **Space**: O(n) - Stores n elements

## Use Cases
- **Process scheduling**: Operating system task scheduling
- **Breadth-first search**: Graph traversal algorithms
- **Print spooling**: Managing print jobs
- **Call center systems**: Customer service queues
- **Buffer management**: Data streaming applications

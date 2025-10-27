# Linked Lists

## Overview
Linked lists are dynamic data structures where elements (nodes) are stored in sequence, but not necessarily in contiguous memory locations. Each node contains data and a reference to the next node.

## Key Concepts
- **Nodes**: Each element contains data and a pointer to the next node
- **Dynamic size**: Can grow and shrink during runtime
- **Sequential access**: Must traverse from head to reach any element
- **Memory efficiency**: Only allocates memory as needed

## Ruby Implementation

```ruby
# Node class for linked list
class Node
  attr_accessor :data, :next
  
  def initialize(data)
    @data = data
    @next = nil
  end
end

# Linked List implementation
class LinkedList
  attr_accessor :head
  
  def initialize
    @head = nil
  end
  
  # Add element to the beginning
  def prepend(data)
    new_node = Node.new(data)
    new_node.next = @head
    @head = new_node
  end
  
  # Add element to the end
  def append(data)
    new_node = Node.new(data)
    
    if @head.nil?
      @head = new_node
      return
    end
    
    current = @head
    current = current.next while current.next
    current.next = new_node
  end
  
  # Delete element by value
  def delete(data)
    return if @head.nil?
    
    if @head.data == data
      @head = @head.next
      return
    end
    
    current = @head
    while current.next && current.next.data != data
      current = current.next
    end
    
    current.next = current.next.next if current.next
  end
  
  # Search for an element
  def find(data)
    current = @head
    index = 0
    
    while current
      return index if current.data == data
      current = current.next
      index += 1
    end
    
    -1
  end
  
  # Display the list
  def display
    current = @head
    elements = []
    
    while current
      elements << current.data
      current = current.next
    end
    
    elements.join(" -> ")
  end
  
  # Reverse the linked list
  def reverse
    prev = nil
    current = @head
    
    while current
      next_node = current.next
      current.next = prev
      prev = current
      current = next_node
    end
    
    @head = prev
  end
end

# Example usage
list = LinkedList.new
list.append(1)
list.append(2)
list.append(3)
list.prepend(0)

puts list.display  # 0 -> 1 -> 2 -> 3

list.delete(2)
puts list.display  # 0 -> 1 -> 3

puts list.find(1)  # 1 (index)
puts list.find(5)  # -1 (not found)

list.reverse
puts list.display  # 3 -> 1 -> 0

# Detect cycle in linked list (Floyd's algorithm)
def has_cycle?(head)
  return false if head.nil? || head.next.nil?
  
  slow = fast = head
  
  while fast && fast.next
    slow = slow.next
    fast = fast.next.next
    
    return true if slow == fast
  end
  
  false
end
```

## Time & Space Complexity
- **Access**: O(n) - Must traverse from head
- **Search**: O(n) - Linear search through nodes
- **Insertion**: O(1) - At head, O(n) - At specific position
- **Deletion**: O(1) - At head, O(n) - At specific position
- **Space**: O(n) - Stores n nodes

## Use Cases
- **Dynamic memory allocation**: When size is unknown
- **Implementation of other data structures**: Stacks, queues
- **Undo functionality**: Maintaining history
- **Music playlists**: Sequential data with easy insertion/deletion
- **Browser history**: Back/forward navigation

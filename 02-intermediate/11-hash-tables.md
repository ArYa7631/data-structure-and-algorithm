# Hash Tables

## Overview
Hash tables are data structures that store key-value pairs using a hash function to compute an index into an array of buckets. They provide average O(1) time complexity for insertions, deletions, and lookups.

## Key Concepts
- **Hash function**: Maps keys to array indices
- **Collision**: When two keys hash to the same index
- **Load factor**: Ratio of stored elements to table size
- **Chaining**: Store collided elements in linked lists
- **Open addressing**: Find next available slot for collided elements

## Ruby Implementation

```ruby
# Hash Table with chaining
class HashTable
  def initialize(initial_capacity = 16)
    @capacity = initial_capacity
    @buckets = Array.new(@capacity) { [] }
    @size = 0
    @load_factor = 0.75
  end
  
  # Hash function
  def hash(key)
    key.hash.abs % @capacity
  end
  
  # Insert key-value pair
  def put(key, value)
    if @size >= @capacity * @load_factor
      resize
    end
    
    index = hash(key)
    bucket = @buckets[index]
    
    # Check if key already exists
    bucket.each do |pair|
      if pair[0] == key
        pair[1] = value
        return
      end
    end
    
    # Add new key-value pair
    bucket << [key, value]
    @size += 1
  end
  
  # Get value by key
  def get(key)
    index = hash(key)
    bucket = @buckets[index]
    
    bucket.each do |pair|
      return pair[1] if pair[0] == key
    end
    
    nil
  end
  
  # Delete key-value pair
  def delete(key)
    index = hash(key)
    bucket = @buckets[index]
    
    bucket.each_with_index do |pair, i|
      if pair[0] == key
        bucket.delete_at(i)
        @size -= 1
        return pair[1]
      end
    end
    
    nil
  end
  
  # Check if key exists
  def contains?(key)
    !get(key).nil?
  end
  
  # Get all keys
  def keys
    result = []
    @buckets.each do |bucket|
      bucket.each { |pair| result << pair[0] }
    end
    result
  end
  
  # Get all values
  def values
    result = []
    @buckets.each do |bucket|
      bucket.each { |pair| result << pair[1] }
    end
    result
  end
  
  # Get table size
  def size
    @size
  end
  
  # Check if table is empty
  def empty?
    @size == 0
  end
  
  private
  
  # Resize table when load factor exceeded
  def resize
    old_buckets = @buckets
    @capacity *= 2
    @buckets = Array.new(@capacity) { [] }
    @size = 0
    
    old_buckets.each do |bucket|
      bucket.each { |pair| put(pair[0], pair[1]) }
    end
  end
end

# Hash Table with open addressing (linear probing)
class OpenAddressingHashTable
  def initialize(initial_capacity = 16)
    @capacity = initial_capacity
    @keys = Array.new(@capacity)
    @values = Array.new(@capacity)
    @size = 0
    @load_factor = 0.75
  end
  
  def hash(key)
    key.hash.abs % @capacity
  end
  
  def put(key, value)
    if @size >= @capacity * @load_factor
      resize
    end
    
    index = find_slot(key)
    @keys[index] = key
    @values[index] = value
    @size += 1
  end
  
  def get(key)
    index = find_key_index(key)
    index ? @values[index] : nil
  end
  
  def delete(key)
    index = find_key_index(key)
    return nil unless index
    
    @keys[index] = nil
    @values[index] = nil
    @size -= 1
    
    # Rehash remaining elements
    rehash
  end
  
  def contains?(key)
    !find_key_index(key).nil?
  end
  
  def size
    @size
  end
  
  def empty?
    @size == 0
  end
  
  private
  
  def find_slot(key)
    index = hash(key)
    
    while @keys[index] && @keys[index] != key
      index = (index + 1) % @capacity
    end
    
    index
  end
  
  def find_key_index(key)
    index = hash(key)
    original_index = index
    
    while @keys[index]
      return index if @keys[index] == key
      index = (index + 1) % @capacity
      break if index == original_index
    end
    
    nil
  end
  
  def resize
    old_keys = @keys
    old_values = @values
    
    @capacity *= 2
    @keys = Array.new(@capacity)
    @values = Array.new(@capacity)
    @size = 0
    
    old_keys.each_with_index do |key, i|
      put(key, old_values[i]) if key
    end
  end
  
  def rehash
    old_keys = @keys.dup
    old_values = @values.dup
    
    @keys = Array.new(@capacity)
    @values = Array.new(@capacity)
    @size = 0
    
    old_keys.each_with_index do |key, i|
      put(key, old_values[i]) if key
    end
  end
end

# LRU Cache using hash table and doubly linked list
class LRUCache
  class Node
    attr_accessor :key, :value, :prev, :next
    
    def initialize(key = nil, value = nil)
      @key = key
      @value = value
      @prev = nil
      @next = nil
    end
  end
  
  def initialize(capacity)
    @capacity = capacity
    @cache = {}
    @head = Node.new
    @tail = Node.new
    @head.next = @tail
    @tail.prev = @head
  end
  
  def get(key)
    node = @cache[key]
    return -1 unless node
    
    move_to_head(node)
    node.value
  end
  
  def put(key, value)
    node = @cache[key]
    
    if node
      node.value = value
      move_to_head(node)
    else
      new_node = Node.new(key, value)
      
      if @cache.size >= @capacity
        tail = pop_tail
        @cache.delete(tail.key)
      end
      
      @cache[key] = new_node
      add_node(new_node)
    end
  end
  
  private
  
  def add_node(node)
    node.prev = @head
    node.next = @head.next
    
    @head.next.prev = node
    @head.next = node
  end
  
  def remove_node(node)
    prev_node = node.prev
    next_node = node.next
    
    prev_node.next = next_node
    next_node.prev = prev_node
  end
  
  def move_to_head(node)
    remove_node(node)
    add_node(node)
  end
  
  def pop_tail
    last_node = @tail.prev
    remove_node(last_node)
    last_node
  end
end

# Two Sum problem using hash table
def two_sum(nums, target)
  hash_map = {}
  
  nums.each_with_index do |num, index|
    complement = target - num
    
    if hash_map.key?(complement)
      return [hash_map[complement], index]
    end
    
    hash_map[num] = index
  end
  
  []
end

# Group anagrams using hash table
def group_anagrams(strs)
  groups = {}
  
  strs.each do |str|
    key = str.chars.sort.join
    groups[key] ||= []
    groups[key] << str
  end
  
  groups.values
end

# Example usage
hash_table = HashTable.new
hash_table.put("apple", 5)
hash_table.put("banana", 3)
hash_table.put("cherry", 8)

puts "Value for 'apple': #{hash_table.get('apple')}"  # 5
puts "Contains 'banana': #{hash_table.contains?('banana')}"  # true
puts "Keys: #{hash_table.keys}"  # ["apple", "banana", "cherry"]
puts "Size: #{hash_table.size}"  # 3

hash_table.delete("banana")
puts "After deletion - Size: #{hash_table.size}"  # 2

# LRU Cache example
lru = LRUCache.new(2)
lru.put(1, 1)
lru.put(2, 2)
puts "Get 1: #{lru.get(1)}"  # 1
lru.put(3, 3)
puts "Get 2: #{lru.get(2)}"  # -1 (evicted)

# Two Sum example
puts "Two Sum: #{two_sum([2, 7, 11, 15], 9)}"  # [0, 1]

# Group Anagrams example
puts "Group Anagrams: #{group_anagrams(['eat', 'tea', 'tan', 'ate', 'nat', 'bat'])}"
```

## Time & Space Complexity
- **Insert**: O(1) average, O(n) worst case
- **Search**: O(1) average, O(n) worst case
- **Delete**: O(1) average, O(n) worst case
- **Resize**: O(n) time
- **Space**: O(n) for storing n key-value pairs

## Use Cases
- **Database indexing**: Fast key-based lookups
- **Caching**: LRU cache implementation
- **Symbol tables**: Compiler implementations
- **Set operations**: Union, intersection, difference
- **Frequency counting**: Word frequency analysis

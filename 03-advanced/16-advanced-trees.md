# Advanced Trees

## Overview
Advanced tree data structures provide efficient solutions for range queries, prefix operations, and complex hierarchical problems. These structures are essential for competitive programming and system optimization.

## Key Concepts
- **Segment Tree**: Range queries and updates in O(log n)
- **Fenwick Tree**: Prefix sums and point updates
- **Trie**: Prefix tree for string operations
- **Suffix Tree**: Efficient string pattern matching
- **B-Tree**: Balanced tree for database systems

## Ruby Implementation

```ruby
# Segment Tree for range sum queries
class SegmentTree
  def initialize(arr)
    @n = arr.length
    @tree = Array.new(4 * @n)
    build(arr, 1, 0, @n - 1)
  end
  
  def build(arr, node, start, end_idx)
    if start == end_idx
      @tree[node] = arr[start]
    else
      mid = (start + end_idx) / 2
      build(arr, 2 * node, start, mid)
      build(arr, 2 * node + 1, mid + 1, end_idx)
      @tree[node] = @tree[2 * node] + @tree[2 * node + 1]
    end
  end
  
  def update(pos, value, node = 1, start = 0, end_idx = @n - 1)
    if start == end_idx
      @tree[node] = value
    else
      mid = (start + end_idx) / 2
      if pos <= mid
        update(pos, value, 2 * node, start, mid)
      else
        update(pos, value, 2 * node + 1, mid + 1, end_idx)
      end
      @tree[node] = @tree[2 * node] + @tree[2 * node + 1]
    end
  end
  
  def query(l, r, node = 1, start = 0, end_idx = @n - 1)
    return 0 if r < start || l > end_idx
    return @tree[node] if l <= start && end_idx <= r
    
    mid = (start + end_idx) / 2
    query(l, r, 2 * node, start, mid) + 
    query(l, r, 2 * node + 1, mid + 1, end_idx)
  end
end

# Fenwick Tree (Binary Indexed Tree)
class FenwickTree
  def initialize(size)
    @n = size
    @tree = Array.new(@n + 1, 0)
  end
  
  def update(index, delta)
    index += 1  # 1-indexed
    while index <= @n
      @tree[index] += delta
      index += index & -index
    end
  end
  
  def query(index)
    index += 1  # 1-indexed
    sum = 0
    while index > 0
      sum += @tree[index]
      index -= index & -index
    end
    sum
  end
  
  def range_query(l, r)
    query(r) - query(l - 1)
  end
end

# Trie (Prefix Tree)
class Trie
  class TrieNode
    attr_accessor :children, :is_end_of_word
    
    def initialize
      @children = {}
      @is_end_of_word = false
    end
  end
  
  def initialize
    @root = TrieNode.new
  end
  
  def insert(word)
    node = @root
    word.each_char do |char|
      node.children[char] ||= TrieNode.new
      node = node.children[char]
    end
    node.is_end_of_word = true
  end
  
  def search(word)
    node = @root
    word.each_char do |char|
      return false unless node.children[char]
      node = node.children[char]
    end
    node.is_end_of_word
  end
  
  def starts_with(prefix)
    node = @root
    prefix.each_char do |char|
      return false unless node.children[char]
      node = node.children[char]
    end
    true
  end
  
  def get_all_words_with_prefix(prefix)
    node = @root
    prefix.each_char do |char|
      return [] unless node.children[char]
      node = node.children[char]
    end
    
    words = []
    collect_words(node, prefix, words)
    words
  end
  
  private
  
  def collect_words(node, current_word, words)
    words << current_word if node.is_end_of_word
    
    node.children.each do |char, child_node|
      collect_words(child_node, current_word + char, words)
    end
  end
end

# Suffix Array
class SuffixArray
  def initialize(text)
    @text = text
    @n = text.length
    @suffix_array = build_suffix_array
  end
  
  def build_suffix_array
    suffixes = []
    (0...@n).each do |i|
      suffixes << { index: i, suffix: @text[i..-1] }
    end
    
    suffixes.sort_by { |s| s[:suffix] }.map { |s| s[:index] }
  end
  
  def search(pattern)
    left = 0
    right = @n - 1
    
    while left <= right
      mid = (left + right) / 2
      suffix = @text[@suffix_array[mid]..-1]
      
      if suffix.start_with?(pattern)
        # Find all occurrences
        start = mid
        while start > 0 && @text[@suffix_array[start - 1]..-1].start_with?(pattern)
          start -= 1
        end
        
        end_idx = mid
        while end_idx < @n - 1 && @text[@suffix_array[end_idx + 1]..-1].start_with?(pattern)
          end_idx += 1
        end
        
        return @suffix_array[start..end_idx]
      elsif suffix < pattern
        left = mid + 1
      else
        right = mid - 1
      end
    end
    
    []
  end
end

# B-Tree Node
class BTreeNode
  attr_accessor :keys, :children, :leaf
  
  def initialize(leaf = false)
    @keys = []
    @children = []
    @leaf = leaf
  end
end

class BTree
  def initialize(min_degree)
    @min_degree = min_degree
    @root = BTreeNode.new(true)
  end
  
  def search(key, node = @root)
    i = 0
    while i < node.keys.length && key > node.keys[i]
      i += 1
    end
    
    if i < node.keys.length && node.keys[i] == key
      return node
    end
    
    return nil if node.leaf
    search(key, node.children[i])
  end
  
  def insert(key)
    root = @root
    
    if root.keys.length == 2 * @min_degree - 1
      new_root = BTreeNode.new
      new_root.children << root
      split_child(new_root, 0)
      @root = new_root
    end
    
    insert_non_full(@root, key)
  end
  
  private
  
  def split_child(parent, index)
    child = parent.children[index]
    new_child = BTreeNode.new(child.leaf)
    
    # Move keys
    (@min_degree - 1).times do |i|
      new_child.keys << child.keys[@min_degree + i]
    end
    
    # Move children if not leaf
    unless child.leaf
      @min_degree.times do |i|
        new_child.children << child.children[@min_degree + i]
      end
    end
    
    # Update child
    child.keys = child.keys[0...@min_degree - 1]
    child.children = child.children[0...@min_degree] unless child.leaf
    
    # Insert new child
    parent.children.insert(index + 1, new_child)
    parent.keys.insert(index, child.keys[@min_degree - 1])
  end
  
  def insert_non_full(node, key)
    i = node.keys.length - 1
    
    if node.leaf
      node.keys << nil
      while i >= 0 && key < node.keys[i]
        node.keys[i + 1] = node.keys[i]
        i -= 1
      end
      node.keys[i + 1] = key
    else
      while i >= 0 && key < node.keys[i]
        i -= 1
      end
      i += 1
      
      if node.children[i].keys.length == 2 * @min_degree - 1
        split_child(node, i)
        if key > node.keys[i]
          i += 1
        end
      end
      
      insert_non_full(node.children[i], key)
    end
  end
end

# Example usage
puts "=== Segment Tree ==="
arr = [1, 3, 5, 7, 9, 11]
st = SegmentTree.new(arr)
puts "Range sum [1, 3]: #{st.query(1, 3)}"  # 15
st.update(1, 10)
puts "After update [1, 3]: #{st.query(1, 3)}"  # 22

puts "\n=== Fenwick Tree ==="
ft = FenwickTree.new(6)
[1, 3, 5, 7, 9, 11].each_with_index { |val, i| ft.update(i, val) }
puts "Prefix sum [0, 3]: #{ft.range_query(0, 3)}"  # 16
ft.update(1, 5)  # Add 5 to position 1
puts "After update [0, 3]: #{ft.range_query(0, 3)}"  # 21

puts "\n=== Trie ==="
trie = Trie.new
words = ["apple", "app", "application", "apply", "banana", "band"]
words.each { |word| trie.insert(word) }

puts "Search 'app': #{trie.search('app')}"  # true
puts "Search 'apps': #{trie.search('apps')}"  # false
puts "Starts with 'app': #{trie.starts_with('app')}"  # true
puts "Words with prefix 'app': #{trie.get_all_words_with_prefix('app')}"

puts "\n=== Suffix Array ==="
text = "banana"
sa = SuffixArray.new(text)
puts "Suffix array for '#{text}': #{sa.instance_variable_get(:@suffix_array)}"
puts "Search 'ana': #{sa.search('ana')}"

puts "\n=== B-Tree ==="
btree = BTree.new(3)
[10, 20, 5, 6, 12, 30, 7, 17].each { |key| btree.insert(key) }
puts "Search 6: #{btree.search(6) ? 'Found' : 'Not found'}"
puts "Search 15: #{btree.search(15) ? 'Found' : 'Not found'}"
```

## Time & Space Complexity
- **Segment Tree**: O(log n) query/update, O(n) space
- **Fenwick Tree**: O(log n) query/update, O(n) space
- **Trie**: O(m) insert/search (m = word length), O(ALPHABET_SIZE × N × M) space
- **Suffix Array**: O(n log n) construction, O(log n) search, O(n) space
- **B-Tree**: O(log n) operations, O(n) space

## Use Cases
- **Range queries**: Segment trees for sum/min/max queries
- **Prefix operations**: Fenwick trees for cumulative operations
- **String processing**: Tries for autocomplete and word games
- **Pattern matching**: Suffix arrays for text search
- **Database systems**: B-trees for indexing and storage

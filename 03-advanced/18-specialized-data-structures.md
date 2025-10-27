# Specialized Data Structures

## Overview
Specialized data structures solve specific problems efficiently. These structures are optimized for particular use cases and provide better performance than general-purpose alternatives.

## Key Concepts
- **Union-Find**: Disjoint set operations with path compression
- **Sparse Table**: Range queries on static arrays
- **Mo's Algorithm**: Offline range queries optimization
- **Persistent Data Structures**: Maintaining multiple versions
- **Rolling Hash**: Efficient string hashing

## Ruby Implementation

```ruby
# Union-Find (Disjoint Set Union) with path compression
class UnionFind
  def initialize(n)
    @parent = (0...n).to_a
    @rank = Array.new(n, 0)
    @size = Array.new(n, 1)
  end
  
  def find(x)
    @parent[x] = find(@parent[x]) if @parent[x] != x
    @parent[x]
  end
  
  def union(x, y)
    root_x = find(x)
    root_y = find(y)
    
    return if root_x == root_y
    
    if @rank[root_x] < @rank[root_y]
      root_x, root_y = root_y, root_x
    end
    
    @parent[root_y] = root_x
    @size[root_x] += @size[root_y]
    
    if @rank[root_x] == @rank[root_y]
      @rank[root_x] += 1
    end
  end
  
  def connected?(x, y)
    find(x) == find(y)
  end
  
  def size(x)
    @size[find(x)]
  end
  
  def components
    roots = Set.new
    (0...@parent.length).each { |i| roots.add(find(i)) }
    roots.length
  end
end

# Sparse Table for Range Minimum Query
class SparseTable
  def initialize(arr)
    @n = arr.length
    @k = Math.log2(@n).ceil
    @table = Array.new(@n) { Array.new(@k + 1) }
    
    # Initialize for range of length 1
    (0...@n).each { |i| @table[i][0] = arr[i] }
    
    # Build sparse table
    (1..@k).each do |j|
      (0...@n - (1 << j) + 1).each do |i|
        @table[i][j] = [@table[i][j - 1], @table[i + (1 << (j - 1))][j - 1]].min
      end
    end
  end
  
  def query(l, r)
    length = r - l + 1
    k = Math.log2(length).floor
    [@table[l][k], @table[r - (1 << k) + 1][k]].min
  end
end

# Mo's Algorithm for offline range queries
class MosAlgorithm
  def initialize(arr, queries)
    @arr = arr
    @queries = queries.map.with_index { |q, i| { l: q[0], r: q[1], index: i } }
    @block_size = Math.sqrt(@arr.length).ceil
    @answers = Array.new(queries.length)
  end
  
  def solve
    # Sort queries by block, then by right endpoint
    @queries.sort_by! { |q| [q[:l] / @block_size, q[:r]] }
    
    current_l = 0
    current_r = -1
    current_answer = 0
    
    @queries.each do |query|
      l, r = query[:l], query[:r]
      
      # Expand range
      while current_l > l
        current_l -= 1
        current_answer += @arr[current_l]
      end
      
      while current_r < r
        current_r += 1
        current_answer += @arr[current_r]
      end
      
      # Contract range
      while current_l < l
        current_answer -= @arr[current_l]
        current_l += 1
      end
      
      while current_r > r
        current_answer -= @arr[current_r]
        current_r -= 1
      end
      
      @answers[query[:index]] = current_answer
    end
    
    @answers
  end
end

# Rolling Hash for string matching
class RollingHash
  def initialize(base = 256, mod = 1_000_000_007)
    @base = base
    @mod = mod
    @power = [1]
  end
  
  def hash(str)
    hash_value = 0
    str.each_char do |char|
      hash_value = (hash_value * @base + char.ord) % @mod
    end
    hash_value
  end
  
  def build_prefix_hashes(str)
    n = str.length
    prefix = Array.new(n + 1, 0)
    
    (0...n).each do |i|
      prefix[i + 1] = (prefix[i] * @base + str[i].ord) % @mod
    end
    
    prefix
  end
  
  def substring_hash(prefix, l, r)
    power = get_power(r - l + 1)
    (prefix[r + 1] - prefix[l] * power) % @mod
  end
  
  private
  
  def get_power(length)
    while @power.length <= length
      @power << (@power.last * @base) % @mod
    end
    @power[length]
  end
end

# Persistent Stack
class PersistentStack
  class Node
    attr_accessor :value, :parent
    
    def initialize(value, parent = nil)
      @value = value
      @parent = parent
    end
  end
  
  def initialize
    @versions = [nil]  # Version 0 is empty stack
  end
  
  def push(version, value)
    new_root = Node.new(value, @versions[version])
    @versions << new_root
    @versions.length - 1
  end
  
  def pop(version)
    return nil if @versions[version].nil?
    
    new_root = @versions[version].parent
    @versions << new_root
    @versions.length - 1
  end
  
  def top(version)
    @versions[version]&.value
  end
  
  def empty?(version)
    @versions[version].nil?
  end
  
  def to_array(version)
    result = []
    current = @versions[version]
    
    while current
      result << current.value
      current = current.parent
    end
    
    result.reverse
  end
end

# Segment Tree with Lazy Propagation
class LazySegmentTree
  def initialize(arr)
    @n = arr.length
    @tree = Array.new(4 * @n, 0)
    @lazy = Array.new(4 * @n, 0)
    build(arr, 1, 0, @n - 1)
  end
  
  def range_update(l, r, value, node = 1, start = 0, end_idx = @n - 1)
    push_lazy(node, start, end_idx)
    
    return if l > end_idx || r < start
    
    if l <= start && end_idx <= r
      @lazy[node] += value
      push_lazy(node, start, end_idx)
      return
    end
    
    mid = (start + end_idx) / 2
    range_update(l, r, value, 2 * node, start, mid)
    range_update(l, r, value, 2 * node + 1, mid + 1, end_idx)
    
    push_lazy(2 * node, start, mid)
    push_lazy(2 * node + 1, mid + 1, end_idx)
    @tree[node] = @tree[2 * node] + @tree[2 * node + 1]
  end
  
  def range_query(l, r, node = 1, start = 0, end_idx = @n - 1)
    push_lazy(node, start, end_idx)
    
    return 0 if l > end_idx || r < start
    return @tree[node] if l <= start && end_idx <= r
    
    mid = (start + end_idx) / 2
    range_query(l, r, 2 * node, start, mid) +
    range_query(l, r, 2 * node + 1, mid + 1, end_idx)
  end
  
  private
  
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
  
  def push_lazy(node, start, end_idx)
    if @lazy[node] != 0
      @tree[node] += @lazy[node] * (end_idx - start + 1)
      
      if start != end_idx
        @lazy[2 * node] += @lazy[node]
        @lazy[2 * node + 1] += @lazy[node]
      end
      
      @lazy[node] = 0
    end
  end
end

# Example usage
puts "=== Union-Find ==="
uf = UnionFind.new(5)
uf.union(0, 1)
uf.union(2, 3)
uf.union(1, 4)
puts "Connected 0-4: #{uf.connected?(0, 4)}"  # true
puts "Connected 0-2: #{uf.connected?(0, 2)}"  # false
puts "Size of 0's component: #{uf.size(0)}"  # 3
puts "Number of components: #{uf.components}"  # 2

puts "\n=== Sparse Table ==="
arr = [1, 3, 2, 7, 9, 11, 4, 6, 8]
st = SparseTable.new(arr)
puts "RMQ [1, 5]: #{st.query(1, 5)}"  # 2
puts "RMQ [3, 7]: #{st.query(3, 7)}"  # 4

puts "\n=== Mo's Algorithm ==="
arr = [1, 2, 3, 4, 5]
queries = [[0, 2], [1, 3], [2, 4]]
mos = MosAlgorithm.new(arr, queries)
puts "Range sums: #{mos.solve}"  # [6, 9, 12]

puts "\n=== Rolling Hash ==="
rh = RollingHash.new
text = "hello world"
pattern = "world"
text_hash = rh.hash(text)
pattern_hash = rh.hash(pattern)
puts "Text hash: #{text_hash}"
puts "Pattern hash: #{pattern_hash}"

prefix = rh.build_prefix_hashes(text)
puts "Substring hash [6, 10]: #{rh.substring_hash(prefix, 6, 10)}"

puts "\n=== Persistent Stack ==="
ps = PersistentStack.new
v1 = ps.push(0, 1)  # Version 1: [1]
v2 = ps.push(v1, 2)  # Version 2: [1, 2]
v3 = ps.push(v2, 3)  # Version 3: [1, 2, 3]
v4 = ps.pop(v3)     # Version 4: [1, 2]

puts "Version 3: #{ps.to_array(v3)}"  # [1, 2, 3]
puts "Version 4: #{ps.to_array(v4)}"  # [1, 2]

puts "\n=== Lazy Segment Tree ==="
lst = LazySegmentTree.new([1, 2, 3, 4, 5])
puts "Initial sum [0, 4]: #{lst.range_query(0, 4)}"  # 15
lst.range_update(1, 3, 2)  # Add 2 to positions 1-3
puts "After update [0, 4]: #{lst.range_query(0, 4)}"  # 21
```

## Time & Space Complexity
- **Union-Find**: O(α(n)) per operation, O(n) space
- **Sparse Table**: O(n log n) construction, O(1) query, O(n log n) space
- **Mo's Algorithm**: O(n√n) time, O(n) space
- **Rolling Hash**: O(n) construction, O(1) query, O(n) space
- **Persistent Stack**: O(1) per operation, O(n) space
- **Lazy Segment Tree**: O(log n) per operation, O(n) space

## Use Cases
- **Connectivity**: Union-Find for dynamic connectivity
- **Range queries**: Sparse tables for static arrays
- **Offline algorithms**: Mo's algorithm for range queries
- **String matching**: Rolling hash for pattern matching
- **Version control**: Persistent structures for undo operations

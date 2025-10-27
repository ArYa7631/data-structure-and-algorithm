# Advanced Data Structures

## Overview
Advanced data structures provide sophisticated solutions for complex problems requiring efficient operations, persistence, and specialized optimizations. These structures are essential for competitive programming and high-performance systems.

## Key Concepts
- **Persistent Data Structures**: Maintaining multiple versions
- **Heavy-Light Decomposition**: Tree path queries
- **Centroid Decomposition**: Tree optimization
- **Link-Cut Trees**: Dynamic tree operations
- **Sparse Tables**: Range queries on static data

## Ruby Implementation

```ruby
# Persistent Segment Tree
class PersistentSegmentTree
  class Node
    attr_accessor :left, :right, :sum
    
    def initialize(sum = 0)
      @sum = sum
      @left = nil
      @right = nil
    end
  end
  
  def initialize(arr)
    @n = arr.length
    @versions = [build_tree(arr, 0, @n - 1)]
  end
  
  def build_tree(arr, start, end_idx)
    node = Node.new
    
    if start == end_idx
      node.sum = arr[start]
    else
      mid = (start + end_idx) / 2
      node.left = build_tree(arr, start, mid)
      node.right = build_tree(arr, mid + 1, end_idx)
      node.sum = node.left.sum + node.right.sum
    end
    
    node
  end
  
  def update(version, pos, value)
    new_root = update_node(@versions[version], pos, value, 0, @n - 1)
    @versions << new_root
    @versions.length - 1
  end
  
  def query(version, l, r)
    query_node(@versions[version], l, r, 0, @n - 1)
  end
  
  private
  
  def update_node(node, pos, value, start, end_idx)
    new_node = Node.new(node.sum)
    
    if start == end_idx
      new_node.sum = value
    else
      mid = (start + end_idx) / 2
      if pos <= mid
        new_node.left = update_node(node.left, pos, value, start, mid)
        new_node.right = node.right
      else
        new_node.left = node.left
        new_node.right = update_node(node.right, pos, value, mid + 1, end_idx)
      end
      new_node.sum = new_node.left.sum + new_node.right.sum
    end
    
    new_node
  end
  
  def query_node(node, l, r, start, end_idx)
    return 0 if l > end_idx || r < start
    return node.sum if l <= start && end_idx <= r
    
    mid = (start + end_idx) / 2
    query_node(node.left, l, r, start, mid) +
    query_node(node.right, l, r, mid + 1, end_idx)
  end
end

# Heavy-Light Decomposition
class HeavyLightDecomposition
  def initialize(tree)
    @tree = tree
    @n = tree.length
    @parent = Array.new(@n, -1)
    @depth = Array.new(@n, 0)
    @size = Array.new(@n, 0)
    @heavy = Array.new(@n, -1)
    @head = Array.new(@n, 0)
    @pos = Array.new(@n, 0)
    @current_pos = 0
    
    dfs_size(0)
    decompose(0, 0)
  end
  
  def dfs_size(v)
    @size[v] = 1
    max_child_size = 0
    
    @tree[v].each do |u|
      next if u == @parent[v]
      
      @parent[u] = v
      @depth[u] = @depth[v] + 1
      child_size = dfs_size(u)
      @size[v] += child_size
      
      if child_size > max_child_size
        max_child_size = child_size
        @heavy[v] = u
      end
    end
    
    @size[v]
  end
  
  def decompose(v, h)
    @head[v] = h
    @pos[v] = @current_pos
    @current_pos += 1
    
    if @heavy[v] != -1
      decompose(@heavy[v], h)
    end
    
    @tree[v].each do |u|
      next if u == @parent[v] || u == @heavy[v]
      decompose(u, u)
    end
  end
  
  def query_path(u, v)
    res = 0
    
    while @head[u] != @head[v]
      if @depth[@head[u]] > @depth[@head[v]]
        u, v = v, u
      end
      
      # Query segment from @pos[@head[v]] to @pos[v]
      res += query_segment(@pos[@head[v]], @pos[v])
      v = @parent[@head[v]]
    end
    
    if @depth[u] > @depth[v]
      u, v = v, u
    end
    
    res += query_segment(@pos[u], @pos[v])
    res
  end
  
  def query_segment(l, r)
    # Simplified segment query
    (l..r).sum
  end
end

# Centroid Decomposition
class CentroidDecomposition
  def initialize(tree)
    @tree = tree
    @n = tree.length
    @centroid_tree = Array.new(@n) { [] }
    @centroid_parent = Array.new(@n, -1)
    @decomposed = Array.new(@n, false)
    
    decompose(0)
  end
  
  def find_centroid(root)
    @size = Array.new(@n, 0)
    dfs_size(root, -1)
    
    total_size = @size[root]
    current = root
    
    loop do
      heavy_child = -1
      @tree[current].each do |child|
        next if @decomposed[child]
        next if child == @parent[current]
        
        if @size[child] > total_size / 2
          heavy_child = child
          break
        end
      end
      
      break if heavy_child == -1
      current = heavy_child
    end
    
    current
  end
  
  def dfs_size(v, parent)
    @parent = parent
    @size[v] = 1
    
    @tree[v].each do |u|
      next if u == parent || @decomposed[u]
      @size[v] += dfs_size(u, v)
    end
    
    @size[v]
  end
  
  def decompose(root)
    centroid = find_centroid(root)
    @decomposed[centroid] = true
    
    @tree[centroid].each do |child|
      next if @decomposed[child]
      
      child_centroid = decompose(child)
      @centroid_tree[centroid] << child_centroid
      @centroid_parent[child_centroid] = centroid
    end
    
    centroid
  end
  
  def query_distance(u, v)
    # Find distance in centroid tree
    lca = find_lca_centroid(u, v)
    distance_to_lca(u, lca) + distance_to_lca(v, lca)
  end
  
  private
  
  def find_lca_centroid(u, v)
    path_u = get_path_to_root(u)
    path_v = get_path_to_root(v)
    
    lca = -1
    (0...[path_u.length, path_v.length].min).each do |i|
      break if path_u[i] != path_v[i]
      lca = path_u[i]
    end
    
    lca
  end
  
  def get_path_to_root(v)
    path = []
    current = v
    
    while current != -1
      path << current
      current = @centroid_parent[current]
    end
    
    path
  end
  
  def distance_to_lca(v, lca)
    distance = 0
    current = v
    
    while current != lca
      distance += 1
      current = @centroid_parent[current]
    end
    
    distance
  end
end

# Link-Cut Tree (Simplified)
class LinkCutTree
  class Node
    attr_accessor :value, :sum, :left, :right, :parent, :flip
    
    def initialize(value)
      @value = value
      @sum = value
      @left = nil
      @right = nil
      @parent = nil
      @flip = false
    end
  end
  
  def initialize(n)
    @nodes = (0...n).map { |i| Node.new(0) }
  end
  
  def link(u, v)
    make_root(u)
    @nodes[u].parent = @nodes[v]
  end
  
  def cut(u, v)
    make_root(u)
    expose(@nodes[v])
    @nodes[v].left.parent = nil
    @nodes[v].left = nil
  end
  
  def make_root(v)
    expose(@nodes[v])
    splay(@nodes[v])
    @nodes[v].flip = !@nodes[v].flip
  end
  
  def expose(v)
    last = nil
    current = v
    
    while current
      splay(current)
      current.right = last
      update(current)
      last = current
      current = current.parent
    end
    
    splay(v)
  end
  
  def splay(v)
    while v.parent
      p = v.parent
      g = p.parent
      
      if g
        if (g.left == p) == (p.left == v)
          rotate(p)
        else
          rotate(v)
        end
      end
      rotate(v)
    end
  end
  
  def rotate(v)
    p = v.parent
    g = p.parent
    
    if p.left == v
      p.left = v.right
      v.right.parent = p if v.right
      v.right = p
    else
      p.right = v.left
      v.left.parent = p if v.left
      v.left = p
    end
    
    p.parent = v
    v.parent = g
    
    if g
      if g.left == p
        g.left = v
      else
        g.right = v
      end
    end
    
    update(p)
    update(v)
  end
  
  def update(v)
    v.sum = v.value
    v.sum += v.left.sum if v.left
    v.sum += v.right.sum if v.right
  end
  
  def path_sum(u, v)
    make_root(u)
    expose(@nodes[v])
    @nodes[v].sum
  end
end

# Sparse Table for Range Queries
class SparseTable
  def initialize(arr, operation = :min)
    @n = arr.length
    @operation = operation
    @k = Math.log2(@n).ceil
    @table = Array.new(@n) { Array.new(@k + 1) }
    
    # Initialize for range of length 1
    (0...@n).each { |i| @table[i][0] = arr[i] }
    
    # Build sparse table
    (1..@k).each do |j|
      (0...@n - (1 << j) + 1).each do |i|
        case @operation
        when :min
          @table[i][j] = [@table[i][j - 1], @table[i + (1 << (j - 1))][j - 1]].min
        when :max
          @table[i][j] = [@table[i][j - 1], @table[i + (1 << (j - 1))][j - 1]].max
        when :gcd
          @table[i][j] = gcd(@table[i][j - 1], @table[i + (1 << (j - 1))][j - 1])
        end
      end
    end
  end
  
  def query(l, r)
    length = r - l + 1
    k = Math.log2(length).floor
    
    case @operation
    when :min
      [@table[l][k], @table[r - (1 << k) + 1][k]].min
    when :max
      [@table[l][k], @table[r - (1 << k) + 1][k]].max
    when :gcd
      gcd(@table[l][k], @table[r - (1 << k) + 1][k])
    end
  end
  
  private
  
  def gcd(a, b)
    b == 0 ? a : gcd(b, a % b)
  end
end

# Example usage
puts "=== Persistent Segment Tree ==="
arr = [1, 2, 3, 4, 5]
pst = PersistentSegmentTree.new(arr)
puts "Initial sum [0, 4]: #{pst.query(0, 0, 4)}"

v1 = pst.update(0, 2, 10)  # Update position 2 to 10
puts "After update, sum [0, 4]: #{pst.query(v1, 0, 4)}"
puts "Original sum [0, 4]: #{pst.query(0, 0, 4)}"

puts "\n=== Heavy-Light Decomposition ==="
tree = [[1, 2], [0, 3, 4], [0], [1], [1]]
hld = HeavyLightDecomposition.new(tree)
puts "HLD query path 0-4: #{hld.query_path(0, 4)}"

puts "\n=== Centroid Decomposition ==="
cd = CentroidDecomposition.new(tree)
puts "Centroid tree structure: #{cd.instance_variable_get(:@centroid_tree)}"
puts "Distance between 0 and 4: #{cd.query_distance(0, 4)}"

puts "\n=== Link-Cut Tree ==="
lct = LinkCutTree.new(5)
lct.link(0, 1)
lct.link(1, 2)
puts "Path sum 0-2: #{lct.path_sum(0, 2)}"

puts "\n=== Sparse Table ==="
arr = [1, 3, 2, 7, 9, 11, 4, 6, 8]
st_min = SparseTable.new(arr, :min)
st_max = SparseTable.new(arr, :max)
st_gcd = SparseTable.new(arr, :gcd)

puts "Range minimum [1, 5]: #{st_min.query(1, 5)}"
puts "Range maximum [1, 5]: #{st_max.query(1, 5)}"
puts "Range GCD [1, 5]: #{st_gcd.query(1, 5)}"
```

## Time & Space Complexity
- **Persistent Segment Tree**: O(log n) per operation, O(n log n) space
- **Heavy-Light Decomposition**: O(log n) per query, O(n) space
- **Centroid Decomposition**: O(n log n) construction, O(log n) per query
- **Link-Cut Tree**: O(log n) per operation, O(n) space
- **Sparse Table**: O(n log n) construction, O(1) query, O(n log n) space

## Use Cases
- **Version Control**: Persistent structures for undo operations
- **Tree Queries**: Efficient path and subtree operations
- **Dynamic Trees**: Online tree modifications
- **Range Queries**: Fast static array operations
- **Competitive Programming**: Advanced problem solving techniques

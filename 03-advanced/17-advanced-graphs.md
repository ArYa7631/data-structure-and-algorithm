# Advanced Graphs

## Overview
Advanced graph algorithms solve complex problems involving network flows, connectivity, and optimization. These algorithms are essential for competitive programming and real-world applications.

## Key Concepts
- **Strongly Connected Components**: Groups of mutually reachable vertices
- **Network Flow**: Maximum flow and minimum cut problems
- **Topological Sorting**: Ordering vertices in directed acyclic graphs
- **Articulation Points**: Critical vertices whose removal disconnects graph
- **Bridges**: Critical edges whose removal disconnects graph

## Ruby Implementation

```ruby
# Strongly Connected Components (Tarjan's Algorithm)
class SCCFinder
  def initialize(graph)
    @graph = graph
    @n = graph.length
    @ids = Array.new(@n, -1)
    @low = Array.new(@n, -1)
    @on_stack = Array.new(@n, false)
    @stack = []
    @id = 0
    @sccs = []
  end
  
  def find_sccs
    (0...@n).each do |i|
      dfs(i) if @ids[i] == -1
    end
    @sccs
  end
  
  private
  
  def dfs(at)
    @ids[at] = @low[at] = @id
    @id += 1
    @stack << at
    @on_stack[at] = true
    
    @graph[at].each do |to|
      if @ids[to] == -1
        dfs(to)
      end
      if @on_stack[to]
        @low[at] = [@low[at], @low[to]].min
      end
    end
    
    if @ids[at] == @low[at]
      scc = []
      loop do
        node = @stack.pop
        @on_stack[node] = false
        scc << node
        break if node == at
      end
      @sccs << scc
    end
  end
end

# Maximum Flow (Ford-Fulkerson with BFS - Edmonds-Karp)
class MaxFlow
  def initialize(n)
    @n = n
    @capacity = Array.new(n) { Array.new(n, 0) }
    @adj = Array.new(n) { [] }
  end
  
  def add_edge(from, to, cap)
    @capacity[from][to] += cap
    @adj[from] << to
    @adj[to] << from
  end
  
  def max_flow(source, sink)
    total_flow = 0
    
    loop do
      parent = Array.new(@n, -1)
      queue = [source]
      parent[source] = source
      
      # BFS to find augmenting path
      while !queue.empty?
        current = queue.shift
        
        @adj[current].each do |next_node|
          if parent[next_node] == -1 && @capacity[current][next_node] > 0
            parent[next_node] = current
            queue << next_node
            break if next_node == sink
          end
        end
      end
      
      break if parent[sink] == -1
      
      # Find bottleneck
      flow = Float::INFINITY
      current = sink
      while current != source
        flow = [flow, @capacity[parent[current]][current]].min
        current = parent[current]
      end
      
      # Update residual graph
      current = sink
      while current != source
        @capacity[parent[current]][current] -= flow
        @capacity[current][parent[current]] += flow
        current = parent[current]
      end
      
      total_flow += flow
    end
    
    total_flow
  end
end

# Articulation Points (Cut Vertices)
class ArticulationPoints
  def initialize(graph)
    @graph = graph
    @n = graph.length
    @ids = Array.new(@n, -1)
    @low = Array.new(@n, -1)
    @id = 0
    @articulation_points = []
    @out_edge_count = 0
  end
  
  def find_articulation_points
    (0...@n).each do |i|
      if @ids[i] == -1
        @out_edge_count = 0
        dfs(i, i, -1)
        @articulation_points << i if @out_edge_count > 1
      end
    end
    @articulation_points
  end
  
  private
  
  def dfs(root, at, parent)
    if parent == root
      @out_edge_count += 1
    end
    
    @ids[at] = @low[at] = @id
    @id += 1
    
    @graph[at].each do |to|
      if to == parent
        next
      elsif @ids[to] == -1
        dfs(root, to, at)
        @low[at] = [@low[at], @low[to]].min
        
        if @ids[at] <= @low[to] && at != root
          @articulation_points << at
        end
      else
        @low[at] = [@low[at], @ids[to]].min
      end
    end
  end
end

# Bridges (Cut Edges)
class Bridges
  def initialize(graph)
    @graph = graph
    @n = graph.length
    @ids = Array.new(@n, -1)
    @low = Array.new(@n, -1)
    @id = 0
    @bridges = []
  end
  
  def find_bridges
    (0...@n).each do |i|
      dfs(i, -1) if @ids[i] == -1
    end
    @bridges
  end
  
  private
  
  def dfs(at, parent)
    @ids[at] = @low[at] = @id
    @id += 1
    
    @graph[at].each do |to|
      if to == parent
        next
      elsif @ids[to] == -1
        dfs(to, at)
        @low[at] = [@low[at], @low[to]].min
        
        if @ids[at] < @low[to]
          @bridges << [at, to]
        end
      else
        @low[at] = [@low[at], @ids[to]].min
      end
    end
  end
end

# Bipartite Matching (Maximum Bipartite Matching)
class BipartiteMatching
  def initialize(left_size, right_size)
    @left_size = left_size
    @right_size = right_size
    @graph = Array.new(left_size) { [] }
  end
  
  def add_edge(left, right)
    @graph[left] << right
  end
  
  def max_matching
    match_right = Array.new(@right_size, -1)
    result = 0
    
    (0...@left_size).each do |left|
      visited = Array.new(@right_size, false)
      if bpm(left, visited, match_right)
        result += 1
      end
    end
    
    result
  end
  
  private
  
  def bpm(left, visited, match_right)
    @graph[left].each do |right|
      unless visited[right]
        visited[right] = true
        
        if match_right[right] == -1 || bpm(match_right[right], visited, match_right)
          match_right[right] = left
          return true
        end
      end
    end
    false
  end
end

# Minimum Spanning Tree - Kruskal with Union-Find
class UnionFind
  def initialize(n)
    @parent = (0...n).to_a
    @rank = Array.new(n, 0)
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
      @parent[root_x] = root_y
    elsif @rank[root_x] > @rank[root_y]
      @parent[root_y] = root_x
    else
      @parent[root_y] = root_x
      @rank[root_x] += 1
    end
  end
  
  def connected?(x, y)
    find(x) == find(y)
  end
end

def kruskal_mst(edges, num_vertices)
  edges.sort_by! { |edge| edge[:weight] }
  uf = UnionFind.new(num_vertices)
  mst = []
  
  edges.each do |edge|
    unless uf.connected?(edge[:from], edge[:to])
      uf.union(edge[:from], edge[:to])
      mst << edge
      break if mst.length == num_vertices - 1
    end
  end
  
  mst
end

# Example usage
puts "=== Strongly Connected Components ==="
graph = [
  [1],           # 0 -> 1
  [2],           # 1 -> 2
  [0, 3],        # 2 -> 0, 3
  [4],           # 3 -> 4
  [5, 6],        # 4 -> 5, 6
  [4],           # 5 -> 4
  [7],           # 6 -> 7
  [6]            # 7 -> 6
]
scc_finder = SCCFinder.new(graph)
puts "SCCs: #{scc_finder.find_sccs}"

puts "\n=== Maximum Flow ==="
mf = MaxFlow.new(6)
mf.add_edge(0, 1, 10)
mf.add_edge(0, 2, 10)
mf.add_edge(1, 2, 2)
mf.add_edge(1, 3, 4)
mf.add_edge(1, 4, 8)
mf.add_edge(2, 4, 9)
mf.add_edge(3, 5, 10)
mf.add_edge(4, 3, 6)
mf.add_edge(4, 5, 10)
puts "Max flow: #{mf.max_flow(0, 5)}"

puts "\n=== Articulation Points ==="
graph2 = [
  [1, 2],
  [0, 2, 3],
  [0, 1],
  [1, 4],
  [3]
]
ap_finder = ArticulationPoints.new(graph2)
puts "Articulation points: #{ap_finder.find_articulation_points}"

puts "\n=== Bridges ==="
bridge_finder = Bridges.new(graph2)
puts "Bridges: #{bridge_finder.find_bridges}"

puts "\n=== Bipartite Matching ==="
bm = BipartiteMatching.new(3, 3)
bm.add_edge(0, 0)
bm.add_edge(0, 1)
bm.add_edge(1, 1)
bm.add_edge(2, 2)
puts "Max bipartite matching: #{bm.max_matching}"

puts "\n=== Kruskal MST ==="
edges = [
  { from: 0, to: 1, weight: 4 },
  { from: 0, to: 2, weight: 2 },
  { from: 1, to: 2, weight: 1 },
  { from: 1, to: 3, weight: 5 },
  { from: 2, to: 3, weight: 8 }
]
puts "MST edges: #{kruskal_mst(edges, 4)}"
```

## Time & Space Complexity
- **SCC (Tarjan)**: O(V + E) time, O(V) space
- **Max Flow (Edmonds-Karp)**: O(VE²) time, O(V²) space
- **Articulation Points**: O(V + E) time, O(V) space
- **Bridges**: O(V + E) time, O(V) space
- **Bipartite Matching**: O(VE) time, O(V + E) space

## Use Cases
- **Network analysis**: Finding critical nodes and connections
- **Flow optimization**: Transportation and network routing
- **Graph connectivity**: Detecting vulnerabilities
- **Matching problems**: Assignment and scheduling
- **Social networks**: Community detection and influence analysis

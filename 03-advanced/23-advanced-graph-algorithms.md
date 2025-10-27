# Advanced Graph Algorithms

## Overview
Advanced graph algorithms solve complex network problems involving flows, matchings, and connectivity. These algorithms are essential for network optimization, resource allocation, and system design.

## Key Concepts
- **Maximum Flow**: Finding maximum flow in network
- **Minimum Cost Flow**: Flow with minimum cost
- **Bipartite Matching**: Maximum matching in bipartite graphs
- **Graph Isomorphism**: Checking if graphs are structurally identical
- **Network Analysis**: Centrality measures and community detection

## Ruby Implementation

```ruby
# Maximum Flow using Ford-Fulkerson with BFS (Edmonds-Karp)
class MaxFlowNetwork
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
  
  def min_cut(source, sink)
    # Run max flow first
    max_flow(source, sink)
    
    # Find reachable nodes from source
    visited = Array.new(@n, false)
    queue = [source]
    visited[source] = true
    
    while !queue.empty?
      current = queue.shift
      @adj[current].each do |next_node|
        if !visited[next_node] && @capacity[current][next_node] > 0
          visited[next_node] = true
          queue << next_node
        end
      end
    end
    
    # Return cut edges
    cut_edges = []
    (0...@n).each do |i|
      @adj[i].each do |j|
        if visited[i] && !visited[j]
          cut_edges << [i, j]
        end
      end
    end
    
    cut_edges
  end
end

# Minimum Cost Maximum Flow
class MinCostMaxFlow
  def initialize(n)
    @n = n
    @capacity = Array.new(n) { Array.new(n, 0) }
    @cost = Array.new(n) { Array.new(n, 0) }
    @adj = Array.new(n) { [] }
  end
  
  def add_edge(from, to, cap, cost)
    @capacity[from][to] += cap
    @cost[from][to] += cost
    @cost[to][from] -= cost
    @adj[from] << to
    @adj[to] << from
  end
  
  def min_cost_max_flow(source, sink)
    total_flow = 0
    total_cost = 0
    
    loop do
      # Bellman-Ford to find shortest path
      dist = Array.new(@n, Float::INFINITY)
      parent = Array.new(@n, -1)
      dist[source] = 0
      
      # Relax edges
      (@n - 1).times do
        (0...@n).each do |u|
          @adj[u].each do |v|
            if @capacity[u][v] > 0 && dist[u] + @cost[u][v] < dist[v]
              dist[v] = dist[u] + @cost[u][v]
              parent[v] = u
            end
          end
        end
      end
      
      break if parent[sink] == -1
      
      # Find minimum capacity along path
      flow = Float::INFINITY
      current = sink
      while current != source
        flow = [flow, @capacity[parent[current]][current]].min
        current = parent[current]
      end
      
      # Update flow and cost
      current = sink
      while current != source
        @capacity[parent[current]][current] -= flow
        @capacity[current][parent[current]] += flow
        total_cost += flow * @cost[parent[current]][current]
        current = parent[current]
      end
      
      total_flow += flow
    end
    
    { flow: total_flow, cost: total_cost }
  end
end

# Bipartite Matching using Hopcroft-Karp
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
    match_left = Array.new(@left_size, -1)
    result = 0
    
    loop do
      # BFS to find augmenting paths
      dist = Array.new(@left_size, -1)
      queue = []
      
      # Add unmatched left vertices to queue
      (0...@left_size).each do |i|
        if match_left[i] == -1
          dist[i] = 0
          queue << i
        end
      end
      
      # BFS
      while !queue.empty?
        u = queue.shift
        @graph[u].each do |v|
          if match_right[v] == -1
            # Found augmenting path
            current = u
            next_vertex = v
            
            while current != -1
              temp = match_left[current]
              match_left[current] = next_vertex
              match_right[next_vertex] = current
              current = temp
              next_vertex = temp
            end
            
            result += 1
            break
          elsif dist[match_right[v]] == -1
            dist[match_right[v]] = dist[u] + 1
            queue << match_right[v]
          end
        end
      end
      
      break if queue.empty?
    end
    
    result
  end
  
  def get_matching
    match_right = Array.new(@right_size, -1)
    match_left = Array.new(@left_size, -1)
    
    # Simple greedy matching
    (0...@left_size).each do |i|
      @graph[i].each do |j|
        if match_right[j] == -1
          match_left[i] = j
          match_right[j] = i
          break
        end
      end
    end
    
    match_left
  end
end

# Graph Isomorphism using Weisfeiler-Lehman
class GraphIsomorphism
  def initialize(graph1, graph2)
    @graph1 = graph1
    @graph2 = graph2
    @n1 = graph1.length
    @n2 = graph2.length
  end
  
  def isomorphic?
    return false if @n1 != @n2
    
    # Check degree sequences
    deg1 = @graph1.map(&:length).sort
    deg2 = @graph2.map(&:length).sort
    return false if deg1 != deg2
    
    # Weisfeiler-Lehman test
    wl_test
  end
  
  private
  
  def wl_test
    # Initialize labels
    labels1 = (0...@n1).to_a
    labels2 = (0...@n2).to_a
    
    # Iterate WL algorithm
    10.times do
      # Update labels for graph1
      new_labels1 = []
      (0...@n1).each do |i|
        neighbor_labels = @graph1[i].map { |j| labels1[j] }.sort
        new_labels1 << [labels1[i], neighbor_labels]
      end
      
      # Update labels for graph2
      new_labels2 = []
      (0...@n2).each do |i|
        neighbor_labels = @graph2[i].map { |j| labels2[j] }.sort
        new_labels2 << [labels2[i], neighbor_labels]
      end
      
      # Sort and assign new labels
      sorted1 = new_labels1.sort
      sorted2 = new_labels2.sort
      
      return false if sorted1 != sorted2
      
      # Create mapping
      label_map = {}
      (0...@n1).each do |i|
        label_map[sorted1[i]] = i
      end
      
      # Update labels
      labels1 = new_labels1.map { |label| label_map[label] }
      labels2 = new_labels2.map { |label| label_map[label] }
    end
    
    true
  end
end

# PageRank Algorithm
class PageRank
  def initialize(graph, damping_factor = 0.85, max_iterations = 100)
    @graph = graph
    @n = graph.length
    @damping_factor = damping_factor
    @max_iterations = max_iterations
  end
  
  def calculate
    # Initialize PageRank values
    pr = Array.new(@n, 1.0 / @n)
    
    @max_iterations.times do
      new_pr = Array.new(@n, 0.0)
      
      (0...@n).each do |i|
        if @graph[i].empty?
          # Dangling node - distribute equally
          (0...@n).each { |j| new_pr[j] += pr[i] / @n }
        else
          # Distribute to neighbors
          @graph[i].each { |j| new_pr[j] += pr[i] / @graph[i].length }
        end
      end
      
      # Apply damping factor
      (0...@n).each do |i|
        new_pr[i] = (1 - @damping_factor) / @n + @damping_factor * new_pr[i]
      end
      
      # Check convergence
      if converged?(pr, new_pr)
        break
      end
      
      pr = new_pr
    end
    
    pr
  end
  
  private
  
  def converged?(old_pr, new_pr, threshold = 1e-6)
    (0...@n).all? { |i| (old_pr[i] - new_pr[i]).abs < threshold }
  end
end

# Example usage
puts "=== Maximum Flow ==="
mf = MaxFlowNetwork.new(6)
mf.add_edge(0, 1, 10)
mf.add_edge(0, 2, 10)
mf.add_edge(1, 2, 2)
mf.add_edge(1, 3, 4)
mf.add_edge(1, 4, 8)
mf.add_edge(2, 4, 9)
mf.add_edge(3, 5, 10)
mf.add_edge(4, 3, 6)
mf.add_edge(4, 5, 10)

max_flow = mf.max_flow(0, 5)
puts "Maximum flow: #{max_flow}"

min_cut = mf.min_cut(0, 5)
puts "Minimum cut edges: #{min_cut}"

puts "\n=== Minimum Cost Maximum Flow ==="
mcmf = MinCostMaxFlow.new(4)
mcmf.add_edge(0, 1, 10, 1)
mcmf.add_edge(0, 2, 5, 2)
mcmf.add_edge(1, 2, 8, 1)
mcmf.add_edge(1, 3, 4, 3)
mcmf.add_edge(2, 3, 10, 2)

result = mcmf.min_cost_max_flow(0, 3)
puts "Max flow: #{result[:flow]}, Min cost: #{result[:cost]}"

puts "\n=== Bipartite Matching ==="
bm = BipartiteMatching.new(3, 3)
bm.add_edge(0, 0)
bm.add_edge(0, 1)
bm.add_edge(1, 1)
bm.add_edge(1, 2)
bm.add_edge(2, 2)

max_matching = bm.max_matching
puts "Maximum matching size: #{max_matching}"
matching = bm.get_matching
puts "Matching: #{matching}"

puts "\n=== Graph Isomorphism ==="
graph1 = [[1, 2], [0, 2], [0, 1]]
graph2 = [[1, 2], [0, 2], [0, 1]]
iso = GraphIsomorphism.new(graph1, graph2)
puts "Graphs are isomorphic: #{iso.isomorphic?}"

puts "\n=== PageRank ==="
graph = [
  [1, 2],      # Node 0 links to 1, 2
  [2],         # Node 1 links to 2
  [0, 1],      # Node 2 links to 0, 1
  [0]          # Node 3 links to 0
]
pr = PageRank.new(graph)
pagerank_scores = pr.calculate
puts "PageRank scores: #{pagerank_scores.map { |x| x.round(4) }}"
```

## Time & Space Complexity
- **Max Flow (Edmonds-Karp)**: O(VE²) time, O(V²) space
- **Min Cost Max Flow**: O(VE²) time, O(V²) space
- **Bipartite Matching**: O(E√V) time, O(V + E) space
- **Graph Isomorphism**: O(V² log V) time, O(V²) space
- **PageRank**: O(V²) per iteration, O(V + E) space

## Use Cases
- **Network optimization**: Maximum flow for resource allocation
- **Assignment problems**: Bipartite matching for job assignment
- **Social networks**: PageRank for influence measurement
- **Graph analysis**: Isomorphism for pattern recognition
- **Transportation**: Minimum cost flow for logistics

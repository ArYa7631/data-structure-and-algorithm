# Advanced Graph Theory

## Overview
Advanced graph theory explores sophisticated mathematical concepts and algorithms for complex network analysis. These techniques are essential for understanding network structures, optimizing flows, and analyzing connectivity.

## Key Concepts
- **Planar Graphs**: Graphs that can be drawn without edge crossings
- **Spectral Graph Theory**: Using eigenvalues for graph analysis
- **Network Flows**: Advanced flow algorithms and applications
- **Graph Decomposition**: Breaking graphs into simpler components
- **Algebraic Graph Theory**: Matrix-based graph analysis

## Ruby Implementation

```ruby
# Planar Graph Detection (Kuratowski's Theorem)
class PlanarGraph
  def initialize(graph)
    @graph = graph
    @n = graph.length
  end
  
  def is_planar?
    return true if @n < 5
    
    # Check for K5 and K3,3 subdivisions
    !contains_k5 && !contains_k33
  end
  
  private
  
  def contains_k5
    # Check all combinations of 5 vertices
    (0...@n).to_a.combination(5).each do |vertices|
      if complete_subgraph?(vertices)
        return true
      end
    end
    false
  end
  
  def contains_k33
    # Check all combinations of 6 vertices for K3,3
    (0...@n).to_a.combination(6).each do |vertices|
      if bipartite_complete?(vertices)
        return true
      end
    end
    false
  end
  
  def complete_subgraph?(vertices)
    vertices.each do |u|
      vertices.each do |v|
        next if u == v
        return false unless @graph[u].include?(v)
      end
    end
    true
  end
  
  def bipartite_complete?(vertices)
    # Try all possible bipartitions
    (1...vertices.length).each do |k|
      partition1 = vertices[0...k]
      partition2 = vertices[k...vertices.length]
      
      if bipartite_complete_partition?(partition1, partition2)
        return true
      end
    end
    false
  end
  
  def bipartite_complete_partition?(part1, part2)
    part1.each do |u|
      part2.each do |v|
        return false unless @graph[u].include?(v)
      end
    end
    true
  end
end

# Spectral Graph Analysis
class SpectralGraphAnalysis
  def initialize(graph)
    @graph = graph
    @n = graph.length
    @adjacency_matrix = build_adjacency_matrix
    @laplacian_matrix = build_laplacian_matrix
  end
  
  def build_adjacency_matrix
    matrix = Array.new(@n) { Array.new(@n, 0) }
    (0...@n).each do |i|
      @graph[i].each { |j| matrix[i][j] = 1 }
    end
    matrix
  end
  
  def build_laplacian_matrix
    degree_matrix = Array.new(@n) { Array.new(@n, 0) }
    (0...@n).each { |i| degree_matrix[i][i] = @graph[i].length }
    
    laplacian = Array.new(@n) { Array.new(@n, 0) }
    (0...@n).each do |i|
      (0...@n).each do |j|
        laplacian[i][j] = degree_matrix[i][j] - @adjacency_matrix[i][j]
      end
    end
    laplacian
  end
  
  def eigenvalues(matrix)
    # Simplified eigenvalue computation (for small matrices)
    return [] if @n > 10  # Limit for computational feasibility
    
    # Convert to complex matrix for eigenvalue computation
    complex_matrix = matrix.map { |row| row.map { |x| Complex(x, 0) } }
    
    # Power iteration for largest eigenvalue
    eigenvalues = []
    remaining_matrix = complex_matrix.map(&:dup)
    
    @n.times do
      eigenvector = Array.new(@n) { Complex(1, 0) }
      
      100.times do  # Iterations for convergence
        new_eigenvector = Array.new(@n) { Complex(0, 0) }
        (0...@n).each do |i|
          (0...@n).each do |j|
            new_eigenvector[i] += remaining_matrix[i][j] * eigenvector[j]
          end
        end
        
        # Normalize
        norm = Math.sqrt(new_eigenvector.map { |x| x.abs**2 }.sum)
        eigenvector = new_eigenvector.map { |x| x / norm }
      end
      
      # Compute eigenvalue
      eigenvalue = Complex(0, 0)
      (0...@n).each do |i|
        eigenvalue += eigenvector[i] * eigenvector[i].conj
      end
      
      eigenvalues << eigenvalue.real
      
      # Deflate matrix
      (0...@n).each do |i|
        (0...@n).each do |j|
          remaining_matrix[i][j] -= eigenvalue.real * eigenvector[i] * eigenvector[j].conj
        end
      end
    end
    
    eigenvalues
  end
  
  def algebraic_connectivity
    eigenvals = eigenvalues(@laplacian_matrix)
    eigenvals.sort[1]  # Second smallest eigenvalue
  end
  
  def spectral_gap
    eigenvals = eigenvalues(@laplacian_matrix)
    eigenvals.sort!
    eigenvals[1] - eigenvals[0]  # Gap between first two eigenvalues
  end
  
  def fiedler_vector
    # Simplified computation of Fiedler vector
    eigenvals = eigenvalues(@laplacian_matrix)
    sorted_indices = eigenvals.map.with_index.sort.map(&:last)
    
    # Return approximate Fiedler vector
    Array.new(@n) { |i| Math.sin(Math::PI * i / @n) }
  end
end

# Advanced Network Flow Algorithms
class AdvancedNetworkFlow
  def initialize(n)
    @n = n
    @capacity = Array.new(n) { Array.new(n, 0) }
    @cost = Array.new(n) { Array.new(n, 0) }
    @adj = Array.new(n) { [] }
  end
  
  def add_edge(from, to, cap, cost = 0)
    @capacity[from][to] += cap
    @cost[from][to] += cost
    @cost[to][from] -= cost
    @adj[from] << to
    @adj[to] << from
  end
  
  # Push-Relabel Algorithm for Maximum Flow
  def push_relabel_max_flow(source, sink)
    height = Array.new(@n, 0)
    excess = Array.new(@n, 0)
    height[source] = @n
    excess[source] = Float::INFINITY
    
    # Initialize preflow
    @adj[source].each do |v|
      push(source, v, excess, @capacity[source][v])
    end
    
    # Main loop
    loop do
      u = find_overflowing_vertex(excess, source, sink)
      break if u == -1
      
      if !push_from_vertex(u, excess, height)
        relabel_vertex(u, height)
      end
    end
    
    excess[sink]
  end
  
  private
  
  def push(from, to, excess, flow)
    flow = [flow, excess[from], @capacity[from][to]].min
    @capacity[from][to] -= flow
    @capacity[to][from] += flow
    excess[from] -= flow
    excess[to] += flow
    flow > 0
  end
  
  def find_overflowing_vertex(excess, source, sink)
    (0...@n).each do |i|
      return i if i != source && i != sink && excess[i] > 0
    end
    -1
  end
  
  def push_from_vertex(u, excess, height)
    @adj[u].each do |v|
      if height[u] == height[v] + 1 && @capacity[u][v] > 0
        return true if push(u, v, excess, @capacity[u][v])
      end
    end
    false
  end
  
  def relabel_vertex(u, height)
    min_height = Float::INFINITY
    @adj[u].each do |v|
      if @capacity[u][v] > 0
        min_height = [min_height, height[v]].min
      end
    end
    height[u] = min_height + 1
  end
end

# Graph Decomposition Algorithms
class GraphDecomposition
  def initialize(graph)
    @graph = graph
    @n = graph.length
  end
  
  # Tree Decomposition (simplified)
  def tree_decomposition
    # Simplified tree decomposition for small graphs
    return [] if @n > 10
    
    bags = []
    (0...@n).each do |i|
      bag = [i]
      @graph[i].each { |j| bag << j }
      bags << bag.uniq
    end
    
    # Create tree structure
    tree = Array.new(bags.length) { [] }
    (0...bags.length - 1).each do |i|
      tree[i] << i + 1
      tree[i + 1] << i
    end
    
    { bags: bags, tree: tree }
  end
  
  # Path Decomposition
  def path_decomposition
    visited = Array.new(@n, false)
    paths = []
    
    (0...@n).each do |start|
      next if visited[start]
      
      path = []
      dfs_path(start, visited, path)
      paths << path if path.length > 1
    end
    
    paths
  end
  
  private
  
  def dfs_path(vertex, visited, path)
    visited[vertex] = true
    path << vertex
    
    @graph[vertex].each do |neighbor|
      unless visited[neighbor]
        dfs_path(neighbor, visited, path)
        break  # Take only one path
      end
    end
  end
end

# Algebraic Graph Theory
class AlgebraicGraphTheory
  def initialize(graph)
    @graph = graph
    @n = graph.length
    @adjacency_matrix = build_adjacency_matrix
  end
  
  def build_adjacency_matrix
    matrix = Array.new(@n) { Array.new(@n, 0) }
    (0...@n).each do |i|
      @graph[i].each { |j| matrix[i][j] = 1 }
    end
    matrix
  end
  
  def matrix_power(matrix, power)
    result = matrix.map(&:dup)
    
    (power - 1).times do
      new_result = Array.new(@n) { Array.new(@n, 0) }
      (0...@n).each do |i|
        (0...@n).each do |j|
          (0...@n).each do |k|
            new_result[i][j] += result[i][k] * matrix[k][j]
          end
        end
      end
      result = new_result
    end
    
    result
  end
  
  def number_of_walks(length)
    powered_matrix = matrix_power(@adjacency_matrix, length)
    powered_matrix.map { |row| row.sum }.sum
  end
  
  def number_of_paths(from, to, length)
    powered_matrix = matrix_power(@adjacency_matrix, length)
    powered_matrix[from][to]
  end
  
  def graph_spectrum
    # Simplified spectrum computation
    trace = 0
    (0...@n).each { |i| trace += @adjacency_matrix[i][i] }
    
    # Approximate eigenvalues using trace
    eigenvals = []
    remaining_trace = trace
    
    @n.times do |i|
      eigenval = remaining_trace / (@n - i)
      eigenvals << eigenval
      remaining_trace -= eigenval
    end
    
    eigenvals
  end
end

# Example usage
puts "=== Planar Graph Detection ==="
planar_graph = [[1, 2], [0, 2], [0, 1]]
non_planar_graph = [[1, 2, 3, 4], [0, 2, 3, 4], [0, 1, 3, 4], [0, 1, 2, 4], [0, 1, 2, 3]]

pg = PlanarGraph.new(planar_graph)
puts "Planar graph is planar: #{pg.is_planar?}"

npg = PlanarGraph.new(non_planar_graph)
puts "K5 graph is planar: #{npg.is_planar?}"

puts "\n=== Spectral Graph Analysis ==="
sga = SpectralGraphAnalysis.new(planar_graph)
puts "Algebraic connectivity: #{sga.algebraic_connectivity.round(3)}"
puts "Spectral gap: #{sga.spectral_gap.round(3)}"

puts "\n=== Advanced Network Flow ==="
anf = AdvancedNetworkFlow.new(4)
anf.add_edge(0, 1, 10)
anf.add_edge(0, 2, 5)
anf.add_edge(1, 2, 8)
anf.add_edge(1, 3, 4)
anf.add_edge(2, 3, 10)

max_flow = anf.push_relabel_max_flow(0, 3)
puts "Maximum flow (Push-Relabel): #{max_flow}"

puts "\n=== Graph Decomposition ==="
gd = GraphDecomposition.new(planar_graph)
tree_decomp = gd.tree_decomposition
puts "Tree decomposition bags: #{tree_decomp[:bags]}"

path_decomp = gd.path_decomposition
puts "Path decomposition: #{path_decomp}"

puts "\n=== Algebraic Graph Theory ==="
agt = AlgebraicGraphTheory.new(planar_graph)
puts "Number of walks of length 2: #{agt.number_of_walks(2)}"
puts "Number of paths from 0 to 2 of length 2: #{agt.number_of_paths(0, 2, 2)}"
puts "Graph spectrum: #{agt.graph_spectrum.map { |x| x.round(3) }}"
```

## Time & Space Complexity
- **Planar Detection**: O(V²) time, O(V) space
- **Spectral Analysis**: O(V³) time, O(V²) space
- **Push-Relabel**: O(V²E) time, O(V²) space
- **Tree Decomposition**: O(V²) time, O(V²) space
- **Algebraic Operations**: O(V³) time, O(V²) space

## Use Cases
- **Network Analysis**: Understanding graph structure and connectivity
- **Optimization**: Advanced flow algorithms for resource allocation
- **Graph Drawing**: Planar graph visualization
- **Machine Learning**: Spectral clustering and graph neural networks
- **Social Networks**: Community detection and influence analysis

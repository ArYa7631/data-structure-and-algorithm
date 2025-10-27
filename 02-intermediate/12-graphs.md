# Graphs

## Overview
Graphs are collections of vertices (nodes) connected by edges. They represent relationships between entities and are fundamental for modeling networks, social connections, and hierarchical structures.

## Key Concepts
- **Vertex/Node**: Individual elements in the graph
- **Edge**: Connection between two vertices
- **Directed/Undirected**: Edges with or without direction
- **Weighted/Unweighted**: Edges with or without weights
- **Path**: Sequence of vertices connected by edges
- **Cycle**: Path that starts and ends at the same vertex

## Ruby Implementation

```ruby
# Graph representation using adjacency list
class Graph
  def initialize
    @adjacency_list = {}
  end
  
  # Add vertex
  def add_vertex(vertex)
    @adjacency_list[vertex] ||= []
  end
  
  # Add edge (undirected)
  def add_edge(vertex1, vertex2)
    add_vertex(vertex1)
    add_vertex(vertex2)
    @adjacency_list[vertex1] << vertex2
    @adjacency_list[vertex2] << vertex1
  end
  
  # Add directed edge
  def add_directed_edge(from, to)
    add_vertex(from)
    add_vertex(to)
    @adjacency_list[from] << to
  end
  
  # Remove edge
  def remove_edge(vertex1, vertex2)
    @adjacency_list[vertex1]&.delete(vertex2)
    @adjacency_list[vertex2]&.delete(vertex1)
  end
  
  # Remove vertex
  def remove_vertex(vertex)
    @adjacency_list.delete(vertex)
    @adjacency_list.each { |_, neighbors| neighbors.delete(vertex) }
  end
  
  # Get neighbors
  def neighbors(vertex)
    @adjacency_list[vertex] || []
  end
  
  # Get all vertices
  def vertices
    @adjacency_list.keys
  end
  
  # Get all edges
  def edges
    result = []
    @adjacency_list.each do |vertex, neighbors|
      neighbors.each { |neighbor| result << [vertex, neighbor] }
    end
    result
  end
  
  # Check if edge exists
  def has_edge?(vertex1, vertex2)
    @adjacency_list[vertex1]&.include?(vertex2)
  end
  
  # Depth-First Search (DFS)
  def dfs(start_vertex, visited = Set.new)
    return [] if @adjacency_list[start_vertex].nil?
    
    visited.add(start_vertex)
    result = [start_vertex]
    
    @adjacency_list[start_vertex].each do |neighbor|
      unless visited.include?(neighbor)
        result.concat(dfs(neighbor, visited))
      end
    end
    
    result
  end
  
  # Breadth-First Search (BFS)
  def bfs(start_vertex)
    return [] if @adjacency_list[start_vertex].nil?
    
    visited = Set.new
    queue = [start_vertex]
    result = []
    
    visited.add(start_vertex)
    
    while !queue.empty?
      current = queue.shift
      result << current
      
      @adjacency_list[current].each do |neighbor|
        unless visited.include?(neighbor)
          visited.add(neighbor)
          queue << neighbor
        end
      end
    end
    
    result
  end
  
  # Check if graph is connected
  def connected?
    return true if vertices.empty?
    
    visited = dfs(vertices.first)
    visited.length == vertices.length
  end
  
  # Find shortest path (unweighted)
  def shortest_path(start, target)
    return [] if @adjacency_list[start].nil?
    
    visited = Set.new
    queue = [[start, [start]]]
    
    while !queue.empty?
      current, path = queue.shift
      
      return path if current == target
      
      @adjacency_list[current].each do |neighbor|
        unless visited.include?(neighbor)
          visited.add(neighbor)
          queue << [neighbor, path + [neighbor]]
        end
      end
    end
    
    []
  end
  
  # Detect cycle in undirected graph
  def has_cycle?
    visited = Set.new
    
    vertices.each do |vertex|
      unless visited.include?(vertex)
        return true if dfs_cycle_detect(vertex, visited, nil)
      end
    end
    
    false
  end
  
  private
  
  def dfs_cycle_detect(vertex, visited, parent)
    visited.add(vertex)
    
    @adjacency_list[vertex].each do |neighbor|
      unless visited.include?(neighbor)
        return true if dfs_cycle_detect(neighbor, visited, vertex)
      elsif neighbor != parent
        return true
      end
    end
    
    false
  end
end

# Weighted Graph implementation
class WeightedGraph
  def initialize
    @adjacency_list = {}
  end
  
  def add_vertex(vertex)
    @adjacency_list[vertex] ||= []
  end
  
  def add_edge(vertex1, vertex2, weight)
    add_vertex(vertex1)
    add_vertex(vertex2)
    @adjacency_list[vertex1] << { vertex: vertex2, weight: weight }
    @adjacency_list[vertex2] << { vertex: vertex1, weight: weight }
  end
  
  def add_directed_edge(from, to, weight)
    add_vertex(from)
    add_vertex(to)
    @adjacency_list[from] << { vertex: to, weight: weight }
  end
  
  # Dijkstra's shortest path algorithm
  def dijkstra(start_vertex)
    distances = {}
    previous = {}
    unvisited = Set.new
    
    vertices.each do |vertex|
      distances[vertex] = Float::INFINITY
      previous[vertex] = nil
      unvisited.add(vertex)
    end
    
    distances[start_vertex] = 0
    
    while !unvisited.empty?
      current = unvisited.min_by { |v| distances[v] }
      unvisited.delete(current)
      
      @adjacency_list[current].each do |edge|
        neighbor = edge[:vertex]
        weight = edge[:weight]
        
        if unvisited.include?(neighbor)
          alt = distances[current] + weight
          if alt < distances[neighbor]
            distances[neighbor] = alt
            previous[neighbor] = current
          end
        end
      end
    end
    
    { distances: distances, previous: previous }
  end
  
  def vertices
    @adjacency_list.keys
  end
end

# Topological Sort (for directed acyclic graphs)
def topological_sort(graph)
  in_degree = {}
  queue = []
  result = []
  
  # Calculate in-degrees
  graph.vertices.each { |v| in_degree[v] = 0 }
  graph.edges.each { |from, to| in_degree[to] += 1 }
  
  # Add vertices with no incoming edges
  in_degree.each { |vertex, degree| queue << vertex if degree == 0 }
  
  while !queue.empty?
    current = queue.shift
    result << current
    
    graph.neighbors(current).each do |neighbor|
      in_degree[neighbor] -= 1
      queue << neighbor if in_degree[neighbor] == 0
    end
  end
  
  result.length == graph.vertices.length ? result : []
end

# Example usage
graph = Graph.new
graph.add_edge('A', 'B')
graph.add_edge('A', 'C')
graph.add_edge('B', 'D')
graph.add_edge('C', 'D')
graph.add_edge('D', 'E')

puts "Vertices: #{graph.vertices}"
puts "DFS from A: #{graph.dfs('A')}"
puts "BFS from A: #{graph.bfs('A')}"
puts "Connected: #{graph.connected?}"
puts "Has cycle: #{graph.has_cycle?}"
puts "Shortest path A to E: #{graph.shortest_path('A', 'E')}"

# Weighted graph example
weighted_graph = WeightedGraph.new
weighted_graph.add_edge('A', 'B', 4)
weighted_graph.add_edge('A', 'C', 2)
weighted_graph.add_edge('B', 'C', 1)
weighted_graph.add_edge('B', 'D', 5)
weighted_graph.add_edge('C', 'D', 8)
weighted_graph.add_edge('C', 'E', 10)
weighted_graph.add_edge('D', 'E', 2)

result = weighted_graph.dijkstra('A')
puts "Dijkstra distances: #{result[:distances]}"

# Directed graph for topological sort
directed_graph = Graph.new
directed_graph.add_directed_edge('A', 'B')
directed_graph.add_directed_edge('A', 'C')
directed_graph.add_directed_edge('B', 'D')
directed_graph.add_directed_edge('C', 'D')
directed_graph.add_directed_edge('D', 'E')

puts "Topological sort: #{topological_sort(directed_graph)}"
```

## Time & Space Complexity
- **Add vertex**: O(1) time
- **Add edge**: O(1) time
- **DFS**: O(V + E) time, O(V) space
- **BFS**: O(V + E) time, O(V) space
- **Dijkstra**: O((V + E) log V) time with priority queue
- **Topological sort**: O(V + E) time
- **Space**: O(V + E) for adjacency list

## Use Cases
- **Social networks**: Friend connections and recommendations
- **Transportation**: Road networks and route planning
- **Computer networks**: Internet topology and routing
- **Dependencies**: Package dependencies and build systems
- **Game development**: Level maps and AI pathfinding

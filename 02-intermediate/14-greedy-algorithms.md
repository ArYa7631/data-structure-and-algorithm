# Greedy Algorithms

## Overview
Greedy algorithms make locally optimal choices at each step with the hope of finding a global optimum. They are simple, efficient, and work well for optimization problems where local optimality leads to global optimality.

## Key Concepts
- **Greedy choice**: Make the best choice at each step
- **No backtracking**: Once a choice is made, it's never reconsidered
- **Optimal substructure**: Optimal solution contains optimal solutions to subproblems
- **Greedy choice property**: Global optimum can be reached by local optimums

## Ruby Implementation

```ruby
# Activity Selection Problem
def activity_selection(start_times, end_times)
  activities = start_times.zip(end_times).map.with_index { |(s, e), i| [s, e, i] }
  activities.sort_by! { |s, e, i| e }  # Sort by end time
  
  selected = [activities[0]]
  last_end_time = activities[0][1]
  
  (1...activities.length).each do |i|
    if activities[i][0] >= last_end_time
      selected << activities[i]
      last_end_time = activities[i][1]
    end
  end
  
  selected.map { |s, e, i| i }
end

# Fractional Knapsack Problem
def fractional_knapsack(weights, values, capacity)
  items = weights.zip(values).map.with_index do |(w, v), i|
    { weight: w, value: v, ratio: v.to_f / w, index: i }
  end
  
  items.sort_by! { |item| -item[:ratio] }  # Sort by value/weight ratio
  
  total_value = 0.0
  selected_items = []
  
  items.each do |item|
    if capacity >= item[:weight]
      # Take the whole item
      total_value += item[:value]
      capacity -= item[:weight]
      selected_items << { index: item[:index], fraction: 1.0 }
    elsif capacity > 0
      # Take fraction of item
      fraction = capacity.to_f / item[:weight]
      total_value += item[:value] * fraction
      selected_items << { index: item[:index], fraction: fraction }
      capacity = 0
    end
  end
  
  { total_value: total_value, selected_items: selected_items }
end

# Huffman Coding
class HuffmanNode
  attr_accessor :char, :frequency, :left, :right
  
  def initialize(char = nil, frequency = 0, left = nil, right = nil)
    @char = char
    @frequency = frequency
    @left = left
    @right = right
  end
  
  def leaf?
    @left.nil? && @right.nil?
  end
end

def build_huffman_tree(text)
  frequency = Hash.new(0)
  text.each_char { |char| frequency[char] += 1 }
  
  heap = frequency.map { |char, freq| HuffmanNode.new(char, freq) }
  heap.sort_by! { |node| node.frequency }
  
  while heap.length > 1
    left = heap.shift
    right = heap.shift
    
    merged = HuffmanNode.new(nil, left.frequency + right.frequency, left, right)
    
    # Insert in sorted position
    insert_pos = heap.bsearch_index { |node| node.frequency > merged.frequency } || heap.length
    heap.insert(insert_pos, merged)
  end
  
  heap.first
end

def generate_huffman_codes(root, code = "", codes = {})
  if root.leaf?
    codes[root.char] = code unless code.empty?
  else
    generate_huffman_codes(root.left, code + "0", codes) if root.left
    generate_huffman_codes(root.right, code + "1", codes) if root.right
  end
  codes
end

# Minimum Spanning Tree - Kruskal's Algorithm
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

# Minimum Spanning Tree - Prim's Algorithm
def prim_mst(graph, start_vertex = 0)
  num_vertices = graph.length
  mst = []
  visited = Set.new([start_vertex])
  
  while visited.length < num_vertices
    min_edge = nil
    min_weight = Float::INFINITY
    
    visited.each do |vertex|
      graph[vertex].each do |neighbor, weight|
        unless visited.include?(neighbor)
          if weight < min_weight
            min_weight = weight
            min_edge = { from: vertex, to: neighbor, weight: weight }
          end
        end
      end
    end
    
    if min_edge
      visited.add(min_edge[:to])
      mst << min_edge
    end
  end
  
  mst
end

# Dijkstra's Shortest Path (Greedy approach)
def dijkstra_shortest_path(graph, start_vertex)
  distances = {}
  previous = {}
  unvisited = Set.new
  
  graph.keys.each do |vertex|
    distances[vertex] = Float::INFINITY
    previous[vertex] = nil
    unvisited.add(vertex)
  end
  
  distances[start_vertex] = 0
  
  while !unvisited.empty?
    current = unvisited.min_by { |v| distances[v] }
    unvisited.delete(current)
    
    graph[current].each do |neighbor, weight|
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

# Coin Change (Greedy - works for certain coin systems)
def coin_change_greedy(coins, amount)
  coins.sort!.reverse!  # Sort in descending order
  result = []
  
  coins.each do |coin|
    while amount >= coin
      result << coin
      amount -= coin
    end
  end
  
  amount == 0 ? result : []
end

# Job Sequencing with Deadlines
def job_sequencing(jobs, max_deadline)
  jobs.sort_by! { |job| -job[:profit] }  # Sort by profit descending
  
  schedule = Array.new(max_deadline + 1, nil)
  total_profit = 0
  
  jobs.each do |job|
    deadline = job[:deadline]
    
    # Find latest available slot
    deadline.downto(1) do |slot|
      if schedule[slot].nil?
        schedule[slot] = job
        total_profit += job[:profit]
        break
      end
    end
  end
  
  { schedule: schedule.compact, total_profit: total_profit }
end

# Egyptian Fraction
def egyptian_fraction(numerator, denominator)
  result = []
  
  while numerator != 0
    unit_fraction = (denominator + numerator - 1) / numerator
    result << unit_fraction
    
    numerator = numerator * unit_fraction - denominator
    denominator = denominator * unit_fraction
    
    # Simplify fraction
    gcd_val = gcd(numerator, denominator)
    numerator /= gcd_val
    denominator /= gcd_val
  end
  
  result
end

def gcd(a, b)
  b == 0 ? a : gcd(b, a % b)
end

# Example usage
start_times = [1, 3, 0, 5, 8, 5]
end_times = [2, 4, 6, 7, 9, 9]
puts "Activity Selection: #{activity_selection(start_times, end_times)}"

weights = [10, 20, 30]
values = [60, 100, 120]
capacity = 50
puts "Fractional Knapsack: #{fractional_knapsack(weights, values, capacity)}"

# Huffman coding example
text = "hello world"
huffman_tree = build_huffman_tree(text)
huffman_codes = generate_huffman_codes(huffman_tree)
puts "Huffman Codes: #{huffman_codes}"

# MST example
edges = [
  { from: 0, to: 1, weight: 4 },
  { from: 0, to: 2, weight: 2 },
  { from: 1, to: 2, weight: 1 },
  { from: 1, to: 3, weight: 5 },
  { from: 2, to: 3, weight: 8 }
]
puts "Kruskal MST: #{kruskal_mst(edges, 4)}"

# Job sequencing example
jobs = [
  { id: 'a', deadline: 2, profit: 100 },
  { id: 'b', deadline: 1, profit: 19 },
  { id: 'c', deadline: 2, profit: 27 },
  { id: 'd', deadline: 1, profit: 25 },
  { id: 'e', deadline: 3, profit: 15 }
]
puts "Job Sequencing: #{job_sequencing(jobs, 3)}"

# Egyptian fraction example
puts "Egyptian Fraction: #{egyptian_fraction(6, 14)}"
```

## Time & Space Complexity
- **Activity Selection**: O(n log n) time, O(n) space
- **Fractional Knapsack**: O(n log n) time, O(n) space
- **Huffman Coding**: O(n log n) time, O(n) space
- **Kruskal MST**: O(E log E) time, O(V) space
- **Prim MST**: O(V²) time, O(V) space
- **Dijkstra**: O((V + E) log V) time, O(V) space

## Use Cases
- **Scheduling**: Activity selection, job sequencing
- **Optimization**: Knapsack problems, MST
- **Compression**: Huffman coding
- **Routing**: Shortest path algorithms
- **Resource allocation**: Greedy resource distribution

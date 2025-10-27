# Advanced Dynamic Programming

## Overview
Advanced dynamic programming techniques solve complex optimization problems by breaking them into overlapping subproblems. These methods handle multi-dimensional states and complex transitions.

## Key Concepts
- **State Space Reduction**: Optimizing DP state representation
- **Digit DP**: Solving problems digit by digit
- **Probability DP**: Handling probabilistic transitions
- **Tree DP**: Dynamic programming on trees
- **Bitmask DP**: Using bitmasks for state representation

## Ruby Implementation

```ruby
# Digit DP - Count numbers with specific properties
def count_numbers_with_digits(n, digits)
  # Count numbers <= n that contain only given digits
  s = n.to_s
  memo = {}
  
  def dp(pos, tight, memo, s, digits)
    return 1 if pos == s.length
    
    key = "#{pos},#{tight}"
    return memo[key] if memo[key]
    
    limit = tight ? s[pos].to_i : 9
    result = 0
    
    digits.each do |digit|
      next if digit > limit
      new_tight = tight && (digit == limit)
      result += dp(pos + 1, new_tight, memo, s, digits)
    end
    
    memo[key] = result
  end
  
  dp(0, true, memo, s, digits)
end

# Probability DP - Expected value calculations
def expected_value_dp(probabilities, values)
  n = probabilities.length
  dp = Array.new(n + 1) { Array.new(1001, 0.0) }
  
  dp[0][0] = 1.0
  
  (1..n).each do |i|
    (0..1000).each do |j|
      # Don't take item i
      dp[i][j] = dp[i - 1][j] * (1 - probabilities[i - 1])
      
      # Take item i
      if j >= values[i - 1]
        dp[i][j] += dp[i - 1][j - values[i - 1]] * probabilities[i - 1]
      end
    end
  end
  
  expected = 0.0
  (0..1000).each do |j|
    expected += j * dp[n][j]
  end
  
  expected
end

# Tree DP - Maximum path sum in tree
class TreeNode
  attr_accessor :val, :left, :right
  
  def initialize(val = 0, left = nil, right = nil)
    @val = val
    @left = left
    @right = right
  end
end

def max_path_sum(root)
  max_sum = -Float::INFINITY
  
  def dfs(node, max_sum)
    return 0 if node.nil?
    
    left_sum = [0, dfs(node.left, max_sum)].max
    right_sum = [0, dfs(node.right, max_sum)].max
    
    current_max = node.val + left_sum + right_sum
    max_sum[0] = [max_sum[0], current_max].max
    
    node.val + [left_sum, right_sum].max
  end
  
  dfs(root, [max_sum])
  max_sum
end

# Bitmask DP - Traveling Salesman Problem
def tsp_bitmask(distances)
  n = distances.length
  dp = Array.new(1 << n) { Array.new(n, Float::INFINITY) }
  
  # Base case: starting at city 0
  dp[1][0] = 0
  
  (1...(1 << n)).each do |mask|
    (0...n).each do |u|
      next if (mask & (1 << u)) == 0
      
      (0...n).each do |v|
        next if (mask & (1 << v)) == 0 || u == v
        
        prev_mask = mask ^ (1 << v)
        dp[mask][v] = [dp[mask][v], dp[prev_mask][u] + distances[u][v]].min
      end
    end
  end
  
  # Return to starting city
  full_mask = (1 << n) - 1
  min_cost = Float::INFINITY
  
  (1...n).each do |i|
    min_cost = [min_cost, dp[full_mask][i] + distances[i][0]].min
  end
  
  min_cost
end

# Multi-dimensional DP - Edit Distance with operations
def edit_distance_advanced(str1, str2, costs = {})
  costs = { insert: 1, delete: 1, substitute: 1 }.merge(costs)
  m, n = str1.length, str2.length
  dp = Array.new(m + 1) { Array.new(n + 1, 0) }
  
  # Base cases
  (0..m).each { |i| dp[i][0] = i * costs[:delete] }
  (0..n).each { |j| dp[0][j] = j * costs[:insert] }
  
  (1..m).each do |i|
    (1..n).each do |j|
      if str1[i - 1] == str2[j - 1]
        dp[i][j] = dp[i - 1][j - 1]
      else
        dp[i][j] = [
          dp[i - 1][j] + costs[:delete],      # delete
          dp[i][j - 1] + costs[:insert],      # insert
          dp[i - 1][j - 1] + costs[:substitute] # substitute
        ].min
      end
    end
  end
  
  dp[m][n]
end

# Interval DP - Matrix Chain Multiplication
def matrix_chain_multiplication(dimensions)
  n = dimensions.length - 1
  dp = Array.new(n) { Array.new(n, Float::INFINITY) }
  
  # Base case: single matrix
  (0...n).each { |i| dp[i][i] = 0 }
  
  # Fill DP table
  (2..n).each do |length|
    (0..n - length).each do |i|
      j = i + length - 1
      (i...j).each do |k|
        cost = dp[i][k] + dp[k + 1][j] + 
               dimensions[i] * dimensions[k + 1] * dimensions[j + 1]
        dp[i][j] = [dp[i][j], cost].min
      end
    end
  end
  
  dp[0][n - 1]
end

# State Space Reduction - Longest Common Subsequence with space optimization
def lcs_space_optimized(text1, text2)
  m, n = text1.length, text2.length
  
  # Use shorter string for DP array
  if m > n
    text1, text2 = text2, text1
    m, n = n, m
  end
  
  prev = Array.new(m + 1, 0)
  curr = Array.new(m + 1, 0)
  
  (1..n).each do |j|
    (1..m).each do |i|
      if text1[i - 1] == text2[j - 1]
        curr[i] = prev[i - 1] + 1
      else
        curr[i] = [prev[i], curr[i - 1]].max
      end
    end
    prev, curr = curr, prev
  end
  
  prev[m]
end

# DP with Rolling Array - Fibonacci with space optimization
def fibonacci_rolling(n)
  return n if n <= 1
  
  prev2 = 0
  prev1 = 1
  
  (2..n).each do |i|
    current = prev1 + prev2
    prev2 = prev1
    prev1 = current
  end
  
  prev1
end

# Example usage
puts "=== Digit DP ==="
puts "Numbers with digits [1,3,5] <= 100: #{count_numbers_with_digits(100, [1, 3, 5])}"

puts "\n=== Probability DP ==="
probs = [0.3, 0.7, 0.5]
values = [10, 20, 30]
puts "Expected value: #{expected_value_dp(probs, values)}"

puts "\n=== Tree DP ==="
root = TreeNode.new(1)
root.left = TreeNode.new(2)
root.right = TreeNode.new(3)
root.left.left = TreeNode.new(4)
root.left.right = TreeNode.new(5)
puts "Max path sum: #{max_path_sum(root)}"

puts "\n=== Bitmask DP (TSP) ==="
distances = [
  [0, 10, 15, 20],
  [10, 0, 35, 25],
  [15, 35, 0, 30],
  [20, 25, 30, 0]
]
puts "TSP minimum cost: #{tsp_bitmask(distances)}"

puts "\n=== Advanced Edit Distance ==="
costs = { insert: 2, delete: 3, substitute: 1 }
puts "Edit distance with costs: #{edit_distance_advanced('kitten', 'sitting', costs)}"

puts "\n=== Matrix Chain Multiplication ==="
dims = [1, 2, 3, 4, 5]
puts "Minimum multiplications: #{matrix_chain_multiplication(dims)}"

puts "\n=== Space Optimized LCS ==="
puts "LCS length: #{lcs_space_optimized('ABCDGH', 'AEDFHR')}"

puts "\n=== Rolling Array Fibonacci ==="
puts "Fibonacci(10): #{fibonacci_rolling(10)}"
```

## Time & Space Complexity
- **Digit DP**: O(digits × length × 2) time, O(digits × length × 2) space
- **Probability DP**: O(n × max_value) time, O(n × max_value) space
- **Tree DP**: O(n) time, O(n) space
- **Bitmask DP**: O(n² × 2^n) time, O(n × 2^n) space
- **Interval DP**: O(n³) time, O(n²) space
- **Space Optimized**: Reduced space complexity by factors

## Use Cases
- **Number theory**: Digit-based counting problems
- **Probability**: Expected value calculations
- **Tree problems**: Path and subtree optimizations
- **Combinatorial**: TSP and assignment problems
- **Optimization**: Space-efficient DP solutions

# Dynamic Programming

## Overview
Dynamic Programming (DP) is an algorithmic technique that solves complex problems by breaking them down into simpler subproblems. It stores solutions to subproblems to avoid redundant calculations, making it highly efficient for optimization problems.

## Key Concepts
- **Overlapping subproblems**: Same subproblems appear multiple times
- **Optimal substructure**: Optimal solution contains optimal solutions to subproblems
- **Memoization**: Top-down approach with caching
- **Tabulation**: Bottom-up approach with table filling
- **State transition**: How to move from one state to another

## Ruby Implementation

```ruby
# Fibonacci with memoization (top-down DP)
def fibonacci_memo(n, memo = {})
  return n if n <= 1
  return memo[n] if memo[n]
  
  memo[n] = fibonacci_memo(n - 1, memo) + fibonacci_memo(n - 2, memo)
  memo[n]
end

# Fibonacci with tabulation (bottom-up DP)
def fibonacci_tabulation(n)
  return n if n <= 1
  
  dp = Array.new(n + 1)
  dp[0] = 0
  dp[1] = 1
  
  (2..n).each do |i|
    dp[i] = dp[i - 1] + dp[i - 2]
  end
  
  dp[n]
end

# Longest Common Subsequence (LCS)
def longest_common_subsequence(text1, text2)
  m, n = text1.length, text2.length
  dp = Array.new(m + 1) { Array.new(n + 1, 0) }
  
  (1..m).each do |i|
    (1..n).each do |j|
      if text1[i - 1] == text2[j - 1]
        dp[i][j] = dp[i - 1][j - 1] + 1
      else
        dp[i][j] = [dp[i - 1][j], dp[i][j - 1]].max
      end
    end
  end
  
  dp[m][n]
end

# Longest Increasing Subsequence (LIS)
def longest_increasing_subsequence(nums)
  return 0 if nums.empty?
  
  dp = Array.new(nums.length, 1)
  
  (1...nums.length).each do |i|
    (0...i).each do |j|
      if nums[j] < nums[i]
        dp[i] = [dp[i], dp[j] + 1].max
      end
    end
  end
  
  dp.max
end

# Edit Distance (Levenshtein Distance)
def edit_distance(word1, word2)
  m, n = word1.length, word2.length
  dp = Array.new(m + 1) { Array.new(n + 1, 0) }
  
  # Initialize base cases
  (0..m).each { |i| dp[i][0] = i }
  (0..n).each { |j| dp[0][j] = j }
  
  (1..m).each do |i|
    (1..n).each do |j|
      if word1[i - 1] == word2[j - 1]
        dp[i][j] = dp[i - 1][j - 1]
      else
        dp[i][j] = 1 + [
          dp[i - 1][j],     # deletion
          dp[i][j - 1],     # insertion
          dp[i - 1][j - 1]  # substitution
        ].min
      end
    end
  end
  
  dp[m][n]
end

# 0/1 Knapsack Problem
def knapsack(weights, values, capacity)
  n = weights.length
  dp = Array.new(n + 1) { Array.new(capacity + 1, 0) }
  
  (1..n).each do |i|
    (1..capacity).each do |w|
      if weights[i - 1] <= w
        dp[i][w] = [
          dp[i - 1][w],  # Don't take item
          dp[i - 1][w - weights[i - 1]] + values[i - 1]  # Take item
        ].max
      else
        dp[i][w] = dp[i - 1][w]
      end
    end
  end
  
  dp[n][capacity]
end

# Coin Change Problem
def coin_change(coins, amount)
  dp = Array.new(amount + 1, Float::INFINITY)
  dp[0] = 0
  
  (1..amount).each do |i|
    coins.each do |coin|
      if coin <= i
        dp[i] = [dp[i], dp[i - coin] + 1].min
      end
    end
  end
  
  dp[amount] == Float::INFINITY ? -1 : dp[amount]
end

# House Robber Problem
def house_robber(nums)
  return 0 if nums.empty?
  return nums[0] if nums.length == 1
  
  dp = Array.new(nums.length)
  dp[0] = nums[0]
  dp[1] = [nums[0], nums[1]].max
  
  (2...nums.length).each do |i|
    dp[i] = [dp[i - 1], dp[i - 2] + nums[i]].max
  end
  
  dp[nums.length - 1]
end

# Unique Paths
def unique_paths(m, n)
  dp = Array.new(m) { Array.new(n, 1) }
  
  (1...m).each do |i|
    (1...n).each do |j|
      dp[i][j] = dp[i - 1][j] + dp[i][j - 1]
    end
  end
  
  dp[m - 1][n - 1]
end

# Climbing Stairs
def climb_stairs(n)
  return 1 if n <= 1
  
  dp = Array.new(n + 1)
  dp[0] = 1
  dp[1] = 1
  
  (2..n).each do |i|
    dp[i] = dp[i - 1] + dp[i - 2]
  end
  
  dp[n]
end

# Maximum Subarray Sum (Kadane's Algorithm)
def max_subarray_sum(nums)
  max_ending_here = max_so_far = nums[0]
  
  (1...nums.length).each do |i|
    max_ending_here = [nums[i], max_ending_here + nums[i]].max
    max_so_far = [max_so_far, max_ending_here].max
  end
  
  max_so_far
end

# Word Break Problem
def word_break(s, word_dict)
  word_set = word_dict.to_set
  dp = Array.new(s.length + 1, false)
  dp[0] = true
  
  (1..s.length).each do |i|
    (0...i).each do |j|
      if dp[j] && word_set.include?(s[j...i])
        dp[i] = true
        break
      end
    end
  end
  
  dp[s.length]
end

# Palindrome Partitioning
def min_cut(s)
  n = s.length
  dp = Array.new(n) { Array.new(n, false) }
  cuts = Array.new(n, 0)
  
  # Check for palindromes
  (0...n).each do |i|
    (0..i).each do |j|
      if s[i] == s[j] && (i - j <= 2 || dp[j + 1][i - 1])
        dp[j][i] = true
      end
    end
  end
  
  # Calculate minimum cuts
  (0...n).each do |i|
    if dp[0][i]
      cuts[i] = 0
    else
      cuts[i] = i
      (0...i).each do |j|
        if dp[j + 1][i]
          cuts[i] = [cuts[i], cuts[j] + 1].min
        end
      end
    end
  end
  
  cuts[n - 1]
end

# Example usage
puts "Fibonacci (memo): #{fibonacci_memo(10)}"  # 55
puts "Fibonacci (tab): #{fibonacci_tabulation(10)}"  # 55

puts "LCS: #{longest_common_subsequence('ABCDGH', 'AEDFHR')}"  # 3
puts "LIS: #{longest_increasing_subsequence([10, 9, 2, 5, 3, 7, 101, 18])}"  # 4

puts "Edit Distance: #{edit_distance('kitten', 'sitting')}"  # 3

weights = [10, 20, 30]
values = [60, 100, 120]
capacity = 50
puts "Knapsack: #{knapsack(weights, values, capacity)}"  # 220

coins = [1, 3, 4]
amount = 6
puts "Coin Change: #{coin_change(coins, amount)}"  # 2

houses = [2, 7, 9, 3, 1]
puts "House Robber: #{house_robber(houses)}"  # 12

puts "Unique Paths: #{unique_paths(3, 7)}"  # 28
puts "Climb Stairs: #{climb_stairs(5)}"  # 8

nums = [-2, 1, -3, 4, -1, 2, 1, -5, 4]
puts "Max Subarray: #{max_subarray_sum(nums)}"  # 6

s = "leetcode"
word_dict = ["leet", "code"]
puts "Word Break: #{word_break(s, word_dict)}"  # true

puts "Min Cut: #{min_cut('aab')}"  # 1
```

## Time & Space Complexity
- **Fibonacci**: O(n) time, O(n) space
- **LCS**: O(m×n) time, O(m×n) space
- **LIS**: O(n²) time, O(n) space
- **Edit Distance**: O(m×n) time, O(m×n) space
- **Knapsack**: O(n×W) time, O(n×W) space
- **Coin Change**: O(amount×coins) time, O(amount) space

## Use Cases
- **Optimization problems**: Finding minimum/maximum values
- **Sequence problems**: LCS, LIS, edit distance
- **Combinatorial problems**: Knapsack, coin change
- **Path problems**: Unique paths, shortest paths
- **String problems**: Word break, palindrome partitioning

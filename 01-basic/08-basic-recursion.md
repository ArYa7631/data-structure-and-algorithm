# Basic Recursion

## Overview
Recursion is a programming technique where a function calls itself to solve a problem. It breaks down complex problems into smaller, similar subproblems until reaching a base case.

## Key Concepts
- **Base case**: The condition that stops recursion
- **Recursive case**: The part that calls the function itself
- **Call stack**: Memory structure storing function calls
- **Tail recursion**: Recursive call is the last operation

## Ruby Implementation

```ruby
# Factorial using recursion
def factorial(n)
  return 1 if n <= 1  # Base case
  n * factorial(n - 1)  # Recursive case
end

puts factorial(5)  # 120

# Fibonacci sequence
def fibonacci(n)
  return n if n <= 1  # Base case
  fibonacci(n - 1) + fibonacci(n - 2)  # Recursive case
end

puts fibonacci(6)  # 8

# Fibonacci with memoization (optimized)
def fibonacci_memo(n, memo = {})
  return n if n <= 1
  return memo[n] if memo[n]
  
  memo[n] = fibonacci_memo(n - 1, memo) + fibonacci_memo(n - 2, memo)
  memo[n]
end

puts fibonacci_memo(40)  # Much faster than naive version

# Sum of array elements
def sum_array(arr)
  return 0 if arr.empty?  # Base case
  arr.first + sum_array(arr[1..-1])  # Recursive case
end

puts sum_array([1, 2, 3, 4, 5])  # 15

# Count elements in array
def count_elements(arr)
  return 0 if arr.empty?  # Base case
  1 + count_elements(arr[1..-1])  # Recursive case
end

puts count_elements([1, 2, 3, 4, 5])  # 5

# Find maximum element
def find_max(arr)
  return arr[0] if arr.length == 1  # Base case
  
  max_rest = find_max(arr[1..-1])
  arr[0] > max_rest ? arr[0] : max_rest
end

puts find_max([3, 7, 2, 9, 1])  # 9

# Binary search using recursion
def binary_search_recursive(arr, target, left = 0, right = nil)
  right ||= arr.length - 1
  return -1 if left > right  # Base case
  
  mid = (left + right) / 2
  
  if arr[mid] == target
    mid  # Base case
  elsif arr[mid] < target
    binary_search_recursive(arr, target, mid + 1, right)
  else
    binary_search_recursive(arr, target, left, mid - 1)
  end
end

puts binary_search_recursive([1, 3, 5, 7, 9], 7)  # 3

# Tower of Hanoi
def tower_of_hanoi(n, source, destination, auxiliary)
  if n == 1
    puts "Move disk 1 from #{source} to #{destination}"
    return
  end
  
  tower_of_hanoi(n - 1, source, auxiliary, destination)
  puts "Move disk #{n} from #{source} to #{destination}"
  tower_of_hanoi(n - 1, auxiliary, destination, source)
end

tower_of_hanoi(3, 'A', 'C', 'B')

# Power function
def power(base, exponent)
  return 1 if exponent == 0  # Base case
  base * power(base, exponent - 1)  # Recursive case
end

puts power(2, 3)  # 8

# GCD using Euclidean algorithm
def gcd(a, b)
  return a if b == 0  # Base case
  gcd(b, a % b)  # Recursive case
end

puts gcd(48, 18)  # 6

# Palindrome checker
def is_palindrome(str)
  return true if str.length <= 1  # Base case
  
  if str[0] == str[-1]
    is_palindrome(str[1..-2])  # Recursive case
  else
    false  # Base case
  end
end

puts is_palindrome("racecar")  # true
puts is_palindrome("hello")   # false

# Reverse string
def reverse_string(str)
  return str if str.length <= 1  # Base case
  str[-1] + reverse_string(str[0..-2])  # Recursive case
end

puts reverse_string("hello")  # "olleh"

# Tree traversal (preorder)
class TreeNode
  attr_accessor :val, :left, :right
  
  def initialize(val)
    @val = val
    @left = nil
    @right = nil
  end
end

def preorder_traversal(root)
  return [] if root.nil?  # Base case
  
  [root.val] + 
  preorder_traversal(root.left) + 
  preorder_traversal(root.right)
end

# Example tree
root = TreeNode.new(1)
root.left = TreeNode.new(2)
root.right = TreeNode.new(3)
root.left.left = TreeNode.new(4)
root.left.right = TreeNode.new(5)

puts preorder_traversal(root).inspect  # [1, 2, 4, 5, 3]

# Tail recursion example (Ruby doesn't optimize tail calls by default)
def factorial_tail(n, accumulator = 1)
  return accumulator if n <= 1
  factorial_tail(n - 1, n * accumulator)
end

puts factorial_tail(5)  # 120
```

## Time & Space Complexity
- **Factorial**: O(n) time, O(n) space (call stack)
- **Fibonacci (naive)**: O(2^n) time, O(n) space
- **Fibonacci (memoized)**: O(n) time, O(n) space
- **Array sum**: O(n) time, O(n) space
- **Binary search**: O(log n) time, O(log n) space
- **Tower of Hanoi**: O(2^n) time, O(n) space

## Use Cases
- **Tree/Graph traversal**: Natural recursive structure
- **Mathematical problems**: Factorial, Fibonacci, GCD
- **Divide and conquer**: Merge sort, binary search
- **Backtracking**: N-queens, Sudoku solving
- **Dynamic programming**: Memoization techniques

# Backtracking

## Overview
Backtracking is a systematic method for solving problems by exploring all possible solutions. It builds solutions incrementally and abandons partial solutions that cannot lead to a complete solution.

## Key Concepts
- **Systematic exploration**: Try all possible solutions
- **Constraint satisfaction**: Check if current solution is valid
- **Pruning**: Abandon paths that won't lead to solutions
- **State space tree**: Tree representing all possible solutions
- **Base case**: When to stop recursion

## Ruby Implementation

```ruby
# N-Queens Problem
def solve_n_queens(n)
  board = Array.new(n) { Array.new(n, '.') }
  solutions = []
  
  def is_safe?(board, row, col)
    n = board.length
    
    # Check column
    (0...row).each do |i|
      return false if board[i][col] == 'Q'
    end
    
    # Check diagonal (top-left to bottom-right)
    i, j = row - 1, col - 1
    while i >= 0 && j >= 0
      return false if board[i][j] == 'Q'
      i -= 1
      j -= 1
    end
    
    # Check diagonal (top-right to bottom-left)
    i, j = row - 1, col + 1
    while i >= 0 && j < n
      return false if board[i][j] == 'Q'
      i -= 1
      j += 1
    end
    
    true
  end
  
  def solve_queens(board, row, solutions)
    n = board.length
    
    if row == n
      solutions << board.map(&:dup)
      return
    end
    
    (0...n).each do |col|
      if is_safe?(board, row, col)
        board[row][col] = 'Q'
        solve_queens(board, row + 1, solutions)
        board[row][col] = '.'  # Backtrack
      end
    end
  end
  
  solve_queens(board, 0, solutions)
  solutions
end

# Sudoku Solver
def solve_sudoku(board)
  def is_valid?(board, row, col, num)
    # Check row
    (0...9).each do |c|
      return false if board[row][c] == num
    end
    
    # Check column
    (0...9).each do |r|
      return false if board[r][col] == num
    end
    
    # Check 3x3 box
    start_row = (row / 3) * 3
    start_col = (col / 3) * 3
    
    (0...3).each do |r|
      (0...3).each do |c|
        return false if board[start_row + r][start_col + c] == num
      end
    end
    
    true
  end
  
  def solve(board)
    (0...9).each do |row|
      (0...9).each do |col|
        if board[row][col] == '.'
          ('1'..'9').each do |num|
            if is_valid?(board, row, col, num)
              board[row][col] = num
              return true if solve(board)
              board[row][col] = '.'  # Backtrack
            end
          end
          return false
        end
      end
    end
    true
  end
  
  solve(board)
end

# Generate Parentheses
def generate_parentheses(n)
  result = []
  
  def backtrack(current, open_count, close_count, n, result)
    if current.length == 2 * n
      result << current
      return
    end
    
    if open_count < n
      backtrack(current + '(', open_count + 1, close_count, n, result)
    end
    
    if close_count < open_count
      backtrack(current + ')', open_count, close_count + 1, n, result)
    end
  end
  
  backtrack('', 0, 0, n, result)
  result
end

# Combination Sum
def combination_sum(candidates, target)
  result = []
  
  def backtrack(candidates, target, start, current, result)
    if target == 0
      result << current.dup
      return
    end
    
    if target < 0
      return
    end
    
    (start...candidates.length).each do |i|
      current << candidates[i]
      backtrack(candidates, target - candidates[i], i, current, result)
      current.pop  # Backtrack
    end
  end
  
  backtrack(candidates, target, 0, [], result)
  result
end

# Permutations
def permutations(nums)
  result = []
  
  def backtrack(nums, current, result)
    if current.length == nums.length
      result << current.dup
      return
    end
    
    nums.each do |num|
      unless current.include?(num)
        current << num
        backtrack(nums, current, result)
        current.pop  # Backtrack
      end
    end
  end
  
  backtrack(nums, [], result)
  result
end

# Subsets
def subsets(nums)
  result = []
  
  def backtrack(nums, start, current, result)
    result << current.dup
    
    (start...nums.length).each do |i|
      current << nums[i]
      backtrack(nums, i + 1, current, result)
      current.pop  # Backtrack
    end
  end
  
  backtrack(nums, 0, [], result)
  result
end

# Word Search
def word_search(board, word)
  rows, cols = board.length, board[0].length
  
  def dfs(board, word, row, col, index, visited)
    return true if index == word.length
    
    return false if row < 0 || row >= board.length ||
                   col < 0 || col >= board[0].length ||
                   visited[row][col] ||
                   board[row][col] != word[index]
    
    visited[row][col] = true
    
    directions = [[-1, 0], [1, 0], [0, -1], [0, 1]]
    found = directions.any? do |dr, dc|
      dfs(board, word, row + dr, col + dc, index + 1, visited)
    end
    
    visited[row][col] = false  # Backtrack
    found
  end
  
  (0...rows).each do |row|
    (0...cols).each do |col|
      if board[row][col] == word[0]
        visited = Array.new(rows) { Array.new(cols, false) }
        return true if dfs(board, word, row, col, 0, visited)
      end
    end
  end
  
  false
end

# Rat in a Maze
def rat_in_maze(maze)
  n = maze.length
  solution = Array.new(n) { Array.new(n, 0) }
  
  def is_safe?(maze, x, y)
    x >= 0 && x < maze.length &&
    y >= 0 && y < maze[0].length &&
    maze[x][y] == 1
  end
  
  def solve_maze(maze, x, y, solution)
    n = maze.length
    
    if x == n - 1 && y == n - 1 && maze[x][y] == 1
      solution[x][y] = 1
      return true
    end
    
    if is_safe?(maze, x, y)
      solution[x][y] = 1
      
      if solve_maze(maze, x + 1, y, solution) ||
         solve_maze(maze, x, y + 1, solution)
        return true
      end
      
      solution[x][y] = 0  # Backtrack
    end
    
    false
  end
  
  solve_maze(maze, 0, 0, solution) ? solution : nil
end

# Palindrome Partitioning
def partition_palindrome(s)
  result = []
  
  def is_palindrome?(s, start, end_idx)
    while start < end_idx
      return false if s[start] != s[end_idx]
      start += 1
      end_idx -= 1
    end
    true
  end
  
  def backtrack(s, start, current, result)
    if start == s.length
      result << current.dup
      return
    end
    
    (start...s.length).each do |i|
      if is_palindrome?(s, start, i)
        current << s[start..i]
        backtrack(s, i + 1, current, result)
        current.pop  # Backtrack
      end
    end
  end
  
  backtrack(s, 0, [], result)
  result
end

# Example usage
puts "N-Queens (4x4):"
solve_n_queens(4).each_with_index do |solution, i|
  puts "Solution #{i + 1}:"
  solution.each { |row| puts row.join(' ') }
  puts
end

puts "Generate Parentheses (n=3): #{generate_parentheses(3)}"

puts "Combination Sum: #{combination_sum([2, 3, 6, 7], 7)}"

puts "Permutations: #{permutations([1, 2, 3])}"

puts "Subsets: #{subsets([1, 2, 3])}"

# Sudoku example
sudoku_board = [
  ['5','3','.','.','7','.','.','.','.'],
  ['6','.','.','1','9','5','.','.','.'],
  ['.','9','8','.','.','.','.','6','.'],
  ['8','.','.','.','6','.','.','.','3'],
  ['4','.','.','8','.','3','.','.','1'],
  ['7','.','.','.','2','.','.','.','6'],
  ['.','6','.','.','.','.','2','8','.'],
  ['.','.','.','4','1','9','.','.','5'],
  ['.','.','.','.','8','.','.','7','9']
]

puts "Sudoku solved: #{solve_sudoku(sudoku_board)}"

# Word search example
board = [
  ['A','B','C','E'],
  ['S','F','C','S'],
  ['A','D','E','E']
]
puts "Word search 'ABCCED': #{word_search(board, 'ABCCED')}"

# Rat in maze example
maze = [
  [1, 0, 0, 0],
  [1, 1, 0, 1],
  [0, 1, 0, 0],
  [1, 1, 1, 1]
]
puts "Rat in maze solution: #{rat_in_maze(maze)}"

puts "Palindrome partitioning: #{partition_palindrome('aab')}"
```

## Time & Space Complexity
- **N-Queens**: O(N!) time, O(N²) space
- **Sudoku**: O(9^(N×N)) time, O(N²) space
- **Generate Parentheses**: O(4^n/√n) time, O(n) space
- **Combination Sum**: O(2^target) time, O(target) space
- **Permutations**: O(n!) time, O(n) space
- **Subsets**: O(2^n) time, O(n) space

## Use Cases
- **Constraint satisfaction**: N-queens, Sudoku
- **Combinatorial problems**: Permutations, combinations
- **Path finding**: Maze solving, word search
- **Optimization**: Finding optimal solutions
- **Game solving**: Chess, puzzles

# Competitive Programming Techniques

## Overview
Competitive programming techniques are advanced algorithmic strategies used to solve complex problems efficiently. These methods combine mathematical insights with clever optimizations to achieve optimal solutions.

## Key Concepts
- **Meet in the Middle**: Divide problem into two halves
- **Two Pointers**: Efficient array/string processing
- **Sliding Window**: Optimized subarray/substring problems
- **Coordinate Compression**: Reducing coordinate space
- **Binary Search on Answer**: Finding optimal values

## Ruby Implementation

```ruby
# Meet in the Middle - Subset Sum
def subset_sum_meet_in_middle(arr, target)
  n = arr.length
  mid = n / 2
  
  # Generate all subsets of first half
  left_subsets = []
  (0...(1 << mid)).each do |mask|
    sum = 0
    (0...mid).each do |i|
      sum += arr[i] if (mask >> i) & 1 == 1
    end
    left_subsets << sum
  end
  
  # Generate all subsets of second half
  right_subsets = []
  (0...(1 << (n - mid))).each do |mask|
    sum = 0
    (0...(n - mid)).each do |i|
      sum += arr[mid + i] if (mask >> i) & 1 == 1
    end
    right_subsets << sum
  end
  
  # Sort right subsets for binary search
  right_subsets.sort!
  
  # Check if target can be achieved
  left_subsets.each do |left_sum|
    remaining = target - left_sum
    return true if right_subsets.bsearch { |x| x >= remaining } == remaining
  end
  
  false
end

# Two Pointers Technique
class TwoPointers
  def self.find_pair_sum(arr, target)
    arr.sort!
    left = 0
    right = arr.length - 1
    
    while left < right
      current_sum = arr[left] + arr[right]
      
      if current_sum == target
        return [arr[left], arr[right]]
      elsif current_sum < target
        left += 1
      else
        right -= 1
      end
    end
    
    nil
  end
  
  def self.remove_duplicates(arr)
    return arr if arr.empty?
    
    write_index = 1
    
    (1...arr.length).each do |read_index|
      if arr[read_index] != arr[write_index - 1]
        arr[write_index] = arr[read_index]
        write_index += 1
      end
    end
    
    arr[0...write_index]
  end
  
  def self.container_with_most_water(heights)
    left = 0
    right = heights.length - 1
    max_area = 0
    
    while left < right
      width = right - left
      height = [heights[left], heights[right]].min
      area = width * height
      max_area = [max_area, area].max
      
      if heights[left] < heights[right]
        left += 1
      else
        right -= 1
      end
    end
    
    max_area
  end
end

# Sliding Window Technique
class SlidingWindow
  def self.max_sum_subarray(arr, k)
    return 0 if arr.length < k
    
    window_sum = arr[0...k].sum
    max_sum = window_sum
    
    (k...arr.length).each do |i|
      window_sum = window_sum - arr[i - k] + arr[i]
      max_sum = [max_sum, window_sum].max
    end
    
    max_sum
  end
  
  def self.longest_substring_without_repeating(s)
    char_set = Set.new
    left = 0
    max_length = 0
    
    (0...s.length).each do |right|
      while char_set.include?(s[right])
        char_set.delete(s[left])
        left += 1
      end
      
      char_set.add(s[right])
      max_length = [max_length, right - left + 1].max
    end
    
    max_length
  end
  
  def self.min_window_substring(s, t)
    return "" if s.length < t.length
    
    char_count = Hash.new(0)
    t.each_char { |c| char_count[c] += 1 }
    
    left = 0
    min_len = Float::INFINITY
    min_start = 0
    matched = 0
    
    (0...s.length).each do |right|
      if char_count[s[right]] > 0
        matched += 1
      end
      char_count[s[right]] -= 1
      
      while matched == t.length
        if right - left + 1 < min_len
          min_len = right - left + 1
          min_start = left
        end
        
        char_count[s[left]] += 1
        if char_count[s[left]] > 0
          matched -= 1
        end
        left += 1
      end
    end
    
    min_len == Float::INFINITY ? "" : s[min_start, min_len]
  end
end

# Coordinate Compression
class CoordinateCompression
  def self.compress(coordinates)
    sorted_coords = coordinates.uniq.sort
    mapping = {}
    sorted_coords.each_with_index { |coord, index| mapping[coord] = index }
    
    compressed = coordinates.map { |coord| mapping[coord] }
    { compressed: compressed, mapping: mapping, reverse_mapping: mapping.invert }
  end
  
  def self.compress_2d(points)
    x_coords = points.map { |x, y| x }.uniq.sort
    y_coords = points.map { |x, y| y }.uniq.sort
    
    x_mapping = {}
    y_mapping = {}
    
    x_coords.each_with_index { |x, i| x_mapping[x] = i }
    y_coords.each_with_index { |y, i| y_mapping[y] = i }
    
    compressed_points = points.map { |x, y| [x_mapping[x], y_mapping[y]] }
    
    {
      compressed: compressed_points,
      x_mapping: x_mapping,
      y_mapping: y_mapping,
      x_coords: x_coords,
      y_coords: y_coords
    }
  end
end

# Binary Search on Answer
class BinarySearchAnswer
  def self.find_minimum_time(tasks, workers)
    left = 1
    right = tasks.sum
    result = right
    
    while left <= right
      mid = (left + right) / 2
      
      if can_complete_tasks(tasks, workers, mid)
        result = mid
        right = mid - 1
      else
        left = mid + 1
      end
    end
    
    result
  end
  
  def self.can_complete_tasks(tasks, workers, time_limit)
    current_worker = 0
    current_time = 0
    
    tasks.each do |task_time|
      if current_time + task_time <= time_limit
        current_time += task_time
      else
        current_worker += 1
        current_time = task_time
        
        return false if current_worker >= workers || current_time > time_limit
      end
    end
    
    true
  end
  
  def self.find_kth_smallest_in_sorted_matrix(matrix, k)
    n = matrix.length
    left = matrix[0][0]
    right = matrix[n-1][n-1]
    
    while left < right
      mid = (left + right) / 2
      count = count_less_equal(matrix, mid)
      
      if count < k
        left = mid + 1
      else
        right = mid
      end
    end
    
    left
  end
  
  def self.count_less_equal(matrix, target)
    n = matrix.length
    count = 0
    row = n - 1
    col = 0
    
    while row >= 0 && col < n
      if matrix[row][col] <= target
        count += row + 1
        col += 1
      else
        row -= 1
      end
    end
    
    count
  end
end

# Mo's Algorithm for Offline Range Queries
class MosAlgorithm
  def initialize(arr, queries)
    @arr = arr
    @queries = queries.map.with_index { |q, i| { l: q[0], r: q[1], index: i } }
    @block_size = Math.sqrt(@arr.length).ceil
    @answers = Array.new(queries.length)
  end
  
  def solve
    # Sort queries by block, then by right endpoint
    @queries.sort_by! { |q| [q[:l] / @block_size, q[:r]] }
    
    current_l = 0
    current_r = -1
    current_answer = 0
    
    @queries.each do |query|
      l, r = query[:l], query[:r]
      
      # Expand range
      while current_l > l
        current_l -= 1
        current_answer += @arr[current_l]
      end
      
      while current_r < r
        current_r += 1
        current_answer += @arr[current_r]
      end
      
      # Contract range
      while current_l < l
        current_answer -= @arr[current_l]
        current_l += 1
      end
      
      while current_r > r
        current_answer -= @arr[current_r]
        current_r -= 1
      end
      
      @answers[query[:index]] = current_answer
    end
    
    @answers
  end
end

# Fast Fourier Transform for Polynomial Multiplication
class FFT
  def self.multiply(a, b)
    n = 1
    while n < a.length + b.length
      n *= 2
    end
    
    # Pad arrays
    a_padded = a + Array.new(n - a.length, 0)
    b_padded = b + Array.new(n - b.length, 0)
    
    # FFT
    a_fft = fft(a_padded)
    b_fft = fft(b_padded)
    
    # Point-wise multiplication
    c_fft = a_fft.zip(b_fft).map { |x, y| x * y }
    
    # Inverse FFT
    result = inverse_fft(c_fft)
    
    # Convert back to integers
    result.map(&:real).map(&:round)
  end
  
  private
  
  def self.fft(a)
    n = a.length
    return a if n == 1
    
    # Split into even and odd
    even = fft(a.each_slice(2).map(&:first))
    odd = fft(a.each_slice(2).map(&:last))
    
    # Combine
    result = Array.new(n)
    (0...n/2).each do |i|
      t = Complex.polar(1, -2 * Math::PI * i / n) * odd[i]
      result[i] = even[i] + t
      result[i + n/2] = even[i] - t
    end
    
    result
  end
  
  def self.inverse_fft(a)
    n = a.length
    result = fft(a.map(&:conj))
    result.map { |x| x.conj / n }
  end
end

# Example usage
puts "=== Meet in the Middle ==="
arr = [1, 2, 3, 4, 5, 6]
target = 9
puts "Subset sum #{target} exists: #{subset_sum_meet_in_middle(arr, target)}"

puts "\n=== Two Pointers ==="
arr = [2, 7, 11, 15]
puts "Pair sum 9: #{TwoPointers.find_pair_sum(arr, 9)}"
puts "Remove duplicates: #{TwoPointers.remove_duplicates([1, 1, 2, 2, 3, 3])}"
puts "Max water container: #{TwoPointers.container_with_most_water([1, 8, 6, 2, 5, 4, 8, 3, 7])}"

puts "\n=== Sliding Window ==="
arr = [1, 4, 2, 10, 23, 3, 1, 0, 20]
puts "Max sum subarray of size 4: #{SlidingWindow.max_sum_subarray(arr, 4)}"
puts "Longest substring without repeating: #{SlidingWindow.longest_substring_without_repeating('abcabcbb')}"
puts "Min window substring: #{SlidingWindow.min_window_substring('ADOBECODEBANC', 'ABC')}"

puts "\n=== Coordinate Compression ==="
coords = [1000, 5, 1000, 3, 5, 1]
compressed = CoordinateCompression.compress(coords)
puts "Compressed coordinates: #{compressed[:compressed]}"

points = [[1000, 5], [3, 1000], [1000, 5], [3, 1]]
compressed_2d = CoordinateCompression.compress_2d(points)
puts "Compressed 2D points: #{compressed_2d[:compressed]}"

puts "\n=== Binary Search on Answer ==="
tasks = [3, 2, 4, 1]
workers = 2
puts "Minimum time for #{workers} workers: #{BinarySearchAnswer.find_minimum_time(tasks, workers)}"

matrix = [[1, 5, 9], [10, 11, 13], [12, 13, 15]]
puts "5th smallest in matrix: #{BinarySearchAnswer.find_kth_smallest_in_sorted_matrix(matrix, 5)}"

puts "\n=== Mo's Algorithm ==="
arr = [1, 2, 3, 4, 5]
queries = [[0, 2], [1, 3], [2, 4]]
mos = MosAlgorithm.new(arr, queries)
puts "Range sums: #{mos.solve}"

puts "\n=== FFT Polynomial Multiplication ==="
poly1 = [1, 2, 3]  # 1 + 2x + 3x²
poly2 = [4, 5]     # 4 + 5x
result = FFT.multiply(poly1, poly2)
puts "Polynomial multiplication: #{result}"
```

## Time & Space Complexity
- **Meet in the Middle**: O(2^(n/2) log(2^(n/2))) time, O(2^(n/2)) space
- **Two Pointers**: O(n) time, O(1) space
- **Sliding Window**: O(n) time, O(k) space
- **Coordinate Compression**: O(n log n) time, O(n) space
- **Binary Search on Answer**: O(n log(max_answer)) time, O(1) space
- **Mo's Algorithm**: O(n√n) time, O(n) space
- **FFT**: O(n log n) time, O(n) space

## Use Cases
- **Competitive Programming**: Solving complex algorithmic problems
- **Optimization**: Finding optimal solutions efficiently
- **Data Processing**: Efficient array and string operations
- **Mathematical Problems**: Polynomial operations and number theory
- **System Optimization**: Performance-critical applications

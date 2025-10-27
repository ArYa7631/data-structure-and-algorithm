# String Algorithms

## Overview
String algorithms solve problems involving text processing, pattern matching, and string manipulation. These algorithms are crucial for text search, bioinformatics, and data compression.

## Key Concepts
- **Suffix Array**: Sorted array of all suffixes
- **Longest Common Subsequence**: Finding common subsequences
- **Edit Distance**: Minimum operations to transform strings
- **Manacher's Algorithm**: Finding palindromes efficiently
- **Z-Algorithm**: Pattern matching with Z-array

## Ruby Implementation

```ruby
# Suffix Array Construction
class SuffixArray
  def initialize(text)
    @text = text + '$'  # Add sentinel
    @n = @text.length
    @suffix_array = build_suffix_array
    @lcp = build_lcp_array
  end
  
  def build_suffix_array
    # Initial sorting by single characters
    c = Array.new(@n)
    (0...@n).each { |i| c[i] = @text[i].ord }
    
    # Sort suffixes by first character
    p = (0...@n).to_a.sort_by { |i| c[i] }
    
    # Iteratively sort by longer prefixes
    k = 1
    while k < @n
      # Create equivalence classes
      c_new = Array.new(@n)
      c_new[p[0]] = 0
      
      (1...@n).each do |i|
        if c[p[i]] == c[p[i - 1]] && 
           c[(p[i] + k) % @n] == c[(p[i - 1] + k) % @n]
          c_new[p[i]] = c_new[p[i - 1]]
        else
          c_new[p[i]] = c_new[p[i - 1]] + 1
        end
      end
      
      c = c_new
      
      # Sort by equivalence classes
      count = Array.new(@n, 0)
      c.each { |cls| count[cls] += 1 }
      
      (1...@n).each { |i| count[i] += count[i - 1] }
      
      p_new = Array.new(@n)
      (@n - 1).downto(0) do |i|
        count[c[p[i]]] -= 1
        p_new[count[c[p[i]]]] = p[i]
      end
      
      p = p_new
      k *= 2
    end
    
    p
  end
  
  def build_lcp_array
    lcp = Array.new(@n - 1, 0)
    rank = Array.new(@n)
    
    (0...@n).each { |i| rank[@suffix_array[i]] = i }
    
    k = 0
    (0...@n).each do |i|
      if rank[i] == @n - 1
        k = 0
        next
      end
      
      j = @suffix_array[rank[i] + 1]
      
      while i + k < @n && j + k < @n && @text[i + k] == @text[j + k]
        k += 1
      end
      
      lcp[rank[i]] = k
      k = [k - 1, 0].max if k > 0
    end
    
    lcp
  end
  
  def search(pattern)
    left = 0
    right = @n - 1
    
    while left <= right
      mid = (left + right) / 2
      suffix = @text[@suffix_array[mid]..-1]
      
      if suffix.start_with?(pattern)
        # Find all occurrences
        start = mid
        while start > 0 && @text[@suffix_array[start - 1]..-1].start_with?(pattern)
          start -= 1
        end
        
        end_idx = mid
        while end_idx < @n - 1 && @text[@suffix_array[end_idx + 1]..-1].start_with?(pattern)
          end_idx += 1
        end
        
        return @suffix_array[start..end_idx]
      elsif suffix < pattern
        left = mid + 1
      else
        right = mid - 1
      end
    end
    
    []
  end
  
  def longest_common_substring
    max_length = 0
    max_start = 0
    
    (0...@lcp.length).each do |i|
      if @lcp[i] > max_length
        max_length = @lcp[i]
        max_start = @suffix_array[i]
      end
    end
    
    @text[max_start, max_length]
  end
end

# Manacher's Algorithm for Palindrome Detection
def manacher_palindromes(s)
  # Transform string: "abc" -> "^#a#b#c#$"
  transformed = "^#" + s.chars.join('#') + "#$"
  n = transformed.length
  p = Array.new(n, 0)
  
  center = 0
  right = 0
  
  (1...n - 1).each do |i|
    mirror = 2 * center - i
    
    if i < right
      p[i] = [right - i, p[mirror]].min
    end
    
    # Try to expand palindrome centered at i
    while transformed[i + p[i] + 1] == transformed[i - p[i] - 1]
      p[i] += 1
    end
    
    # Update center and right if we found a longer palindrome
    if i + p[i] > right
      center = i
      right = i + p[i]
    end
  end
  
  # Find longest palindrome
  max_length = 0
  center_index = 0
  
  (1...n - 1).each do |i|
    if p[i] > max_length
      max_length = p[i]
      center_index = i
    end
  end
  
  start = (center_index - max_length) / 2
  s[start, max_length]
end

# Z-Algorithm for Pattern Matching
def z_algorithm(text)
  n = text.length
  z = Array.new(n, 0)
  l = r = 0
  
  (1...n).each do |i|
    if i <= r
      z[i] = [r - i + 1, z[i - l]].min
    end
    
    while i + z[i] < n && text[z[i]] == text[i + z[i]]
      z[i] += 1
    end
    
    if i + z[i] - 1 > r
      l = i
      r = i + z[i] - 1
    end
  end
  
  z
end

def z_pattern_matching(text, pattern)
  combined = pattern + '$' + text
  z = z_algorithm(combined)
  pattern_length = pattern.length
  matches = []
  
  (pattern_length + 1...z.length).each do |i|
    if z[i] == pattern_length
      matches << i - pattern_length - 1
    end
  end
  
  matches
end

# KMP Algorithm for Pattern Matching
def kmp_pattern_matching(text, pattern)
  n = text.length
  m = pattern.length
  
  # Build failure function (LPS array)
  lps = Array.new(m, 0)
  length = 0
  i = 1
  
  while i < m
    if pattern[i] == pattern[length]
      length += 1
      lps[i] = length
      i += 1
    else
      if length != 0
        length = lps[length - 1]
      else
        lps[i] = 0
        i += 1
      end
    end
  end
  
  # Pattern matching
  i = j = 0
  matches = []
  
  while i < n
    if pattern[j] == text[i]
      i += 1
      j += 1
    end
    
    if j == m
      matches << i - j
      j = lps[j - 1]
    elsif i < n && pattern[j] != text[i]
      if j != 0
        j = lps[j - 1]
      else
        i += 1
      end
    end
  end
  
  matches
end

# Rabin-Karp Algorithm for Pattern Matching
def rabin_karp(text, pattern)
  n = text.length
  m = pattern.length
  base = 256
  mod = 1_000_000_007
  
  # Calculate hash of pattern
  pattern_hash = 0
  (0...m).each do |i|
    pattern_hash = (pattern_hash * base + pattern[i].ord) % mod
  end
  
  # Calculate hash of first window
  text_hash = 0
  (0...m).each do |i|
    text_hash = (text_hash * base + text[i].ord) % mod
  end
  
  # Calculate base^(m-1) for rolling hash
  h = 1
  (0...m - 1).each do |i|
    h = (h * base) % mod
  end
  
  matches = []
  
  # Check first window
  if pattern_hash == text_hash && text[0...m] == pattern
    matches << 0
  end
  
  # Roll the hash
  (m...n).each do |i|
    # Remove leading digit, add trailing digit
    text_hash = (text_hash - text[i - m].ord * h) % mod
    text_hash = (text_hash * base + text[i].ord) % mod
    text_hash = (text_hash + mod) % mod  # Ensure positive
    
    if pattern_hash == text_hash && text[i - m + 1...i + 1] == pattern
      matches << i - m + 1
    end
  end
  
  matches
end

# Longest Common Subsequence with Reconstruction
def lcs_with_reconstruction(text1, text2)
  m, n = text1.length, text2.length
  dp = Array.new(m + 1) { Array.new(n + 1, 0) }
  
  # Build DP table
  (1..m).each do |i|
    (1..n).each do |j|
      if text1[i - 1] == text2[j - 1]
        dp[i][j] = dp[i - 1][j - 1] + 1
      else
        dp[i][j] = [dp[i - 1][j], dp[i][j - 1]].max
      end
    end
  end
  
  # Reconstruct LCS
  lcs = ""
  i, j = m, n
  
  while i > 0 && j > 0
    if text1[i - 1] == text2[j - 1]
      lcs = text1[i - 1] + lcs
      i -= 1
      j -= 1
    elsif dp[i - 1][j] > dp[i][j - 1]
      i -= 1
    else
      j -= 1
    end
  end
  
  lcs
end

# Example usage
puts "=== Suffix Array ==="
text = "banana"
sa = SuffixArray.new(text)
puts "Suffix array: #{sa.instance_variable_get(:@suffix_array)}"
puts "Search 'ana': #{sa.search('ana')}"
puts "Longest common substring: '#{sa.longest_common_substring}'"

puts "\n=== Manacher's Algorithm ==="
puts "Longest palindrome in 'racecar': '#{manacher_palindromes('racecar')}'"
puts "Longest palindrome in 'babad': '#{manacher_palindromes('babad')}'"

puts "\n=== Z-Algorithm ==="
text = "ababcabab"
pattern = "aba"
matches = z_pattern_matching(text, pattern)
puts "Z-pattern matching '#{pattern}' in '#{text}': #{matches}"

puts "\n=== KMP Algorithm ==="
text = "ababcabab"
pattern = "aba"
matches = kmp_pattern_matching(text, pattern)
puts "KMP pattern matching '#{pattern}' in '#{text}': #{matches}"

puts "\n=== Rabin-Karp Algorithm ==="
text = "ababcabab"
pattern = "aba"
matches = rabin_karp(text, pattern)
puts "Rabin-Karp matching '#{pattern}' in '#{text}': #{matches}"

puts "\n=== LCS with Reconstruction ==="
text1 = "ABCDGH"
text2 = "AEDFHR"
lcs = lcs_with_reconstruction(text1, text2)
puts "LCS of '#{text1}' and '#{text2}': '#{lcs}'"
```

## Time & Space Complexity
- **Suffix Array**: O(n log n) construction, O(log n) search, O(n) space
- **Manacher's**: O(n) time, O(n) space
- **Z-Algorithm**: O(n + m) time, O(n + m) space
- **KMP**: O(n + m) time, O(m) space
- **Rabin-Karp**: O(n + m) average, O(nm) worst, O(1) space
- **LCS**: O(mn) time, O(mn) space

## Use Cases
- **Text search**: Pattern matching in documents
- **Bioinformatics**: DNA sequence analysis
- **Data compression**: String compression algorithms
- **Plagiarism detection**: Document similarity
- **Spell checkers**: Word correction systems

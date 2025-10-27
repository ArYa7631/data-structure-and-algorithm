# Strings

## Overview
Strings are sequences of characters that represent text data. In Ruby, strings are mutable objects with rich built-in methods for manipulation, searching, and pattern matching.

## Key Concepts
- **Character sequences**: Ordered collection of characters
- **Immutable in many languages**: Ruby strings are mutable
- **Pattern matching**: Finding substrings and patterns
- **Encoding**: Handling different character sets (UTF-8, ASCII)

## Ruby Implementation

```ruby
# String creation and basic operations
name = "Ruby Programming"
greeting = 'Hello, World!'
multiline = <<~TEXT
  This is a multiline
  string in Ruby
TEXT

# String methods
puts name.length           # 16
puts name.upcase           # "RUBY PROGRAMMING"
puts name.downcase         # "ruby programming"
puts name.reverse          # "gnimmargorP ybuR"

# String concatenation
first = "Hello"
last = "World"
combined = first + " " + last
puts combined              # "Hello World"

# String interpolation
age = 25
message = "I am #{age} years old"
puts message               # "I am 25 years old"

# String searching
text = "The quick brown fox jumps over the lazy dog"
puts text.include?("fox")   # true
puts text.index("brown")    # 10
puts text.start_with?("The") # true
puts text.end_with?("dog")   # true

# Pattern matching with regular expressions
email = "user@example.com"
if email.match?(/\A[\w+\-.]+@[a-z\d\-]+(\.[a-z\d\-]+)*\.[a-z]+\z/i)
  puts "Valid email"
end

# String manipulation
sentence = "  hello world  "
puts sentence.strip         # "hello world"
puts sentence.split         # ["hello", "world"]

# Anagram checker
def are_anagrams?(str1, str2)
  str1.downcase.gsub(/\s/, '').chars.sort == 
  str2.downcase.gsub(/\s/, '').chars.sort
end

puts are_anagrams?("listen", "silent")  # true
puts are_anagrams?("hello", "world")    # false

# Palindrome checker
def palindrome?(str)
  cleaned = str.downcase.gsub(/\W/, '')
  cleaned == cleaned.reverse
end

puts palindrome?("A man a plan a canal Panama")  # true
puts palindrome?("hello")                       # false

# Longest common subsequence
def lcs_length(str1, str2)
  m, n = str1.length, str2.length
  dp = Array.new(m + 1) { Array.new(n + 1, 0) }
  
  (1..m).each do |i|
    (1..n).each do |j|
      if str1[i-1] == str2[j-1]
        dp[i][j] = dp[i-1][j-1] + 1
      else
        dp[i][j] = [dp[i-1][j], dp[i][j-1]].max
      end
    end
  end
  
  dp[m][n]
end

puts lcs_length("ABCDGH", "AEDFHR")  # 3
```

## Time & Space Complexity
- **Access**: O(1) - Direct character access by index
- **Search**: O(n) - Linear search through characters
- **Concatenation**: O(n) - Creating new string
- **Pattern matching**: O(n) - Depends on pattern complexity
- **Space**: O(n) - Stores n characters

## Use Cases
- **Text processing**: Parsing and manipulating text data
- **Data validation**: Checking input formats
- **Search engines**: Pattern matching and indexing
- **Compression**: String compression algorithms
- **Natural language processing**: Text analysis and processing

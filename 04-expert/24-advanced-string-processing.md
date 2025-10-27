# Advanced String Processing

## Overview
Advanced string processing algorithms handle complex text analysis, pattern matching, and string transformations. These techniques are essential for bioinformatics, text mining, and high-performance string operations.

## Key Concepts
- **Suffix Automaton**: Compact representation of all suffixes
- **Aho-Corasick**: Multi-pattern string matching
- **Z-Algorithm**: Linear time pattern matching
- **Rolling Hash**: Efficient string hashing
- **Suffix Tree**: Tree representation of all suffixes

## Ruby Implementation

```ruby
# Suffix Automaton
class SuffixAutomaton
  class State
    attr_accessor :len, :link, :next
    
    def initialize
      @len = 0
      @link = -1
      @next = {}
    end
  end
  
  def initialize
    @states = [State.new]
    @last = 0
    @size = 1
  end
  
  def sa_extend(c)
    p = @last
    curr = @size
    @size += 1
    @states << State.new
    @states[curr].len = @states[p].len + 1
    
    # Follow suffix links
    while p >= 0 && !@states[p].next.key?(c)
      @states[p].next[c] = curr
      p = @states[p].link
    end
    
    if p == -1
      @states[curr].link = 0
    else
      q = @states[p].next[c]
      if @states[p].len + 1 == @states[q].len
        @states[curr].link = q
      else
        clone = @size
        @size += 1
        @states << State.new
        @states[clone].len = @states[p].len + 1
        @states[clone].next = @states[q].next.dup
        @states[clone].link = @states[q].link
        
        while p >= 0 && @states[p].next[c] == q
          @states[p].next[c] = clone
          p = @states[p].link
        end
        
        @states[q].link = clone
        @states[curr].link = clone
      end
    end
    
    @last = curr
  end
  
  def build(text)
    text.each_char { |c| sa_extend(c) }
  end
  
  def search(pattern)
    current = 0
    pattern.each_char do |c|
      return false unless @states[current].next.key?(c)
      current = @states[current].next[c]
    end
    true
  end
  
  def count_substrings
    count = 0
    (1...@size).each do |i|
      count += @states[i].len - @states[@states[i].link].len
    end
    count
  end
end

# Aho-Corasick Algorithm
class AhoCorasick
  class Node
    attr_accessor :children, :fail, :output
    
    def initialize
      @children = {}
      @fail = nil
      @output = []
    end
  end
  
  def initialize(patterns)
    @root = Node.new
    @patterns = patterns
    build_trie
    build_failure_links
  end
  
  def build_trie
    @patterns.each_with_index do |pattern, pattern_id|
      current = @root
      pattern.each_char do |char|
        current.children[char] ||= Node.new
        current = current.children[char]
      end
      current.output << pattern_id
    end
  end
  
  def build_failure_links
    queue = []
    
    # Initialize failure links for root's children
    @root.children.each do |char, child|
      child.fail = @root
      queue << child
    end
    
    # BFS to build failure links
    while !queue.empty?
      current = queue.shift
      
      current.children.each do |char, child|
        queue << child
        
        fail_node = current.fail
        while fail_node && !fail_node.children.key?(char)
          fail_node = fail_node.fail
        end
        
        child.fail = fail_node&.children&.[](char) || @root
        child.output.concat(child.fail.output)
      end
    end
  end
  
  def search(text)
    current = @root
    matches = []
    
    text.each_char.with_index do |char, i|
      while current && !current.children.key?(char)
        current = current.fail
      end
      
      current = current&.children&.[](char) || @root
      
      current.output.each do |pattern_id|
        pattern = @patterns[pattern_id]
        matches << { pattern: pattern, position: i - pattern.length + 1 }
      end
    end
    
    matches
  end
end

# Z-Algorithm with optimizations
class ZAlgorithm
  def initialize(text)
    @text = text
    @n = text.length
    @z = Array.new(@n, 0)
    compute_z_array
  end
  
  def compute_z_array
    l = r = 0
    
    (1...@n).each do |i|
      if i > r
        l = r = i
        while r < @n && @text[r - l] == @text[r]
          r += 1
        end
        @z[i] = r - l
        r -= 1
      else
        k = i - l
        if @z[k] < r - i + 1
          @z[i] = @z[k]
        else
          l = i
          while r < @n && @text[r - l] == @text[r]
            r += 1
          end
          @z[i] = r - l
          r -= 1
        end
      end
    end
  end
  
  def pattern_matching(pattern)
    combined = pattern + '$' + @text
    z_algo = ZAlgorithm.new(combined)
    pattern_length = pattern.length
    matches = []
    
    (pattern_length + 1...z_algo.instance_variable_get(:@z).length).each do |i|
      if z_algo.instance_variable_get(:@z)[i] == pattern_length
        matches << i - pattern_length - 1
      end
    end
    
    matches
  end
  
  def longest_common_prefix(i, j)
    k = 0
    while i + k < @n && j + k < @n && @text[i + k] == @text[j + k]
      k += 1
    end
    k
  end
end

# Rolling Hash with Multiple Bases
class RollingHash
  def initialize(base1 = 256, base2 = 257, mod1 = 1_000_000_007, mod2 = 1_000_000_009)
    @base1 = base1
    @base2 = base2
    @mod1 = mod1
    @mod2 = mod2
    @power1 = [1]
    @power2 = [1]
  end
  
  def hash(text)
    hash1 = hash2 = 0
    text.each_char do |char|
      hash1 = (hash1 * @base1 + char.ord) % @mod1
      hash2 = (hash2 * @base2 + char.ord) % @mod2
    end
    [hash1, hash2]
  end
  
  def build_prefix_hashes(text)
    n = text.length
    prefix1 = Array.new(n + 1, 0)
    prefix2 = Array.new(n + 1, 0)
    
    (0...n).each do |i|
      prefix1[i + 1] = (prefix1[i] * @base1 + text[i].ord) % @mod1
      prefix2[i + 1] = (prefix2[i] * @base2 + text[i].ord) % @mod2
    end
    
    [prefix1, prefix2]
  end
  
  def substring_hash(prefix1, prefix2, l, r)
    power1 = get_power(@power1, r - l + 1, @base1, @mod1)
    power2 = get_power(@power2, r - l + 1, @base2, @mod2)
    
    hash1 = (prefix1[r + 1] - prefix1[l] * power1) % @mod1
    hash2 = (prefix2[r + 1] - prefix2[l] * power2) % @mod2
    
    [(hash1 + @mod1) % @mod1, (hash2 + @mod2) % @mod2]
  end
  
  private
  
  def get_power(power_array, length, base, mod)
    while power_array.length <= length
      power_array << (power_array.last * base) % mod
    end
    power_array[length]
  end
end

# Suffix Tree (Ukkonen's Algorithm)
class SuffixTree
  class Node
    attr_accessor :start, :end, :suffix_link, :children
    
    def initialize(start = -1, end_idx = -1)
      @start = start
      @end = end_idx
      @suffix_link = nil
      @children = {}
    end
    
    def length
      @end - @start
    end
  end
  
  def initialize(text)
    @text = text + '$'
    @root = Node.new
    @active_node = @root
    @active_edge = 0
    @active_length = 0
    @remaining = 0
    @leaf_end = -1
    build_tree
  end
  
  def build_tree
    (0...@text.length).each do |i|
      extend_tree(i)
    end
  end
  
  def extend_tree(pos)
    @leaf_end = pos
    @remaining += 1
    last_new_node = nil
    
    while @remaining > 0
      if @active_length == 0
        @active_edge = pos
      end
      
      if @active_node.children.key?(@text[@active_edge])
        next_node = @active_node.children[@text[@active_edge]]
        
        if walk_down(next_node)
          next
        end
        
        if @text[next_node.start + @active_length] == @text[pos]
          @active_length += 1
          break
        end
        
        split_end = next_node.start + @active_length - 1
        split_node = Node.new(next_node.start, split_end)
        
        @active_node.children[@text[@active_edge]] = split_node
        split_node.children[@text[pos]] = Node.new(pos, @leaf_end)
        next_node.start += @active_length
        split_node.children[@text[next_node.start]] = next_node
        
        if last_new_node
          last_new_node.suffix_link = split_node
        end
        
        last_new_node = split_node
      else
        @active_node.children[@text[@active_edge]] = Node.new(pos, @leaf_end)
        
        if last_new_node
          last_new_node.suffix_link = @active_node
          last_new_node = nil
        end
      end
      
      @remaining -= 1
      
      if @active_node == @root && @active_length > 0
        @active_length -= 1
        @active_edge = pos - @remaining + 1
      elsif @active_node != @root
        @active_node = @active_node.suffix_link
      end
    end
  end
  
  def walk_down(node)
    if @active_length >= node.length
      @active_edge += node.length
      @active_length -= node.length
      @active_node = node
      true
    else
      false
    end
  end
  
  def search(pattern)
    current = @root
    pattern_index = 0
    
    while pattern_index < pattern.length
      char = pattern[pattern_index]
      return false unless current.children.key?(char)
      
      current = current.children[char]
      node_text = @text[current.start, current.length]
      
      (0...node_text.length).each do |i|
        return false if pattern_index >= pattern.length
        return false if node_text[i] != pattern[pattern_index]
        pattern_index += 1
      end
    end
    
    true
  end
end

# Example usage
puts "=== Suffix Automaton ==="
sa = SuffixAutomaton.new
sa.build("banana")
puts "Search 'ana': #{sa.search('ana')}"
puts "Search 'xyz': #{sa.search('xyz')}"
puts "Number of distinct substrings: #{sa.count_substrings}"

puts "\n=== Aho-Corasick ==="
patterns = ["he", "she", "his", "hers"]
text = "ushers"
ac = AhoCorasick.new(patterns)
matches = ac.search(text)
puts "Patterns found in '#{text}':"
matches.each { |match| puts "  #{match[:pattern]} at position #{match[:position]}" }

puts "\n=== Z-Algorithm ==="
z_algo = ZAlgorithm.new("ababcabab")
matches = z_algo.pattern_matching("aba")
puts "Pattern 'aba' found at positions: #{matches}"

puts "\n=== Rolling Hash ==="
rh = RollingHash.new
text = "hello world"
pattern = "world"
text_hash = rh.hash(text)
pattern_hash = rh.hash(pattern)
puts "Text hash: #{text_hash}"
puts "Pattern hash: #{pattern_hash}"

prefix1, prefix2 = rh.build_prefix_hashes(text)
substring_hash = rh.substring_hash(prefix1, prefix2, 6, 10)
puts "Substring hash [6,10]: #{substring_hash}"

puts "\n=== Suffix Tree ==="
st = SuffixTree.new("banana")
puts "Search 'ana' in suffix tree: #{st.search('ana')}"
puts "Search 'xyz' in suffix tree: #{st.search('xyz')}"
```

## Time & Space Complexity
- **Suffix Automaton**: O(n) construction, O(m) search, O(n) space
- **Aho-Corasick**: O(Σ|Pi|) construction, O(n + m) search, O(Σ|Pi|) space
- **Z-Algorithm**: O(n) construction, O(n + m) search, O(n) space
- **Rolling Hash**: O(n) construction, O(1) query, O(n) space
- **Suffix Tree**: O(n) construction, O(m) search, O(n) space

## Use Cases
- **Bioinformatics**: DNA sequence analysis and alignment
- **Text mining**: Pattern discovery and information extraction
- **Search engines**: Fast text indexing and retrieval
- **Compression**: String compression algorithms
- **Plagiarism detection**: Document similarity analysis

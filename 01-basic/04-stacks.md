# Stacks

## Overview
A stack is a linear data structure that follows the LIFO (Last In, First Out) principle. Elements are added and removed from the same end, called the "top" of the stack.

## Key Concepts
- **LIFO principle**: Last element added is the first to be removed
- **Top operation**: All operations happen at the top of the stack
- **Push**: Add element to the top
- **Pop**: Remove element from the top
- **Peek/Top**: View the top element without removing it

## Ruby Implementation

```ruby
# Stack implementation using array
class Stack
  def initialize
    @elements = []
  end
  
  # Add element to top
  def push(element)
    @elements.push(element)
  end
  
  # Remove element from top
  def pop
    @elements.pop
  end
  
  # View top element without removing
  def peek
    @elements.last
  end
  
  # Check if stack is empty
  def empty?
    @elements.empty?
  end
  
  # Get stack size
  def size
    @elements.length
  end
  
  # Display stack contents
  def display
    @elements.reverse
  end
end

# Example usage
stack = Stack.new
stack.push(1)
stack.push(2)
stack.push(3)

puts stack.peek        # 3
puts stack.pop         # 3
puts stack.display     # [2, 1]

# Expression evaluation using stack
def evaluate_postfix(expression)
  stack = []
  tokens = expression.split
  
  tokens.each do |token|
    if token.match?(/\d+/)
      stack.push(token.to_i)
    else
      b = stack.pop
      a = stack.pop
      
      case token
      when '+'
        stack.push(a + b)
      when '-'
        stack.push(a - b)
      when '*'
        stack.push(a * b)
      when '/'
        stack.push(a / b)
      end
    end
  end
  
  stack.pop
end

puts evaluate_postfix("3 4 + 2 * 1 +")  # 15

# Infix to postfix conversion
def infix_to_postfix(expression)
  precedence = { '+' => 1, '-' => 1, '*' => 2, '/' => 2, '^' => 3 }
  stack = []
  output = []
  
  expression.gsub(/\s/, '').each_char do |char|
    if char.match?(/\d/)
      output << char
    elsif char == '('
      stack.push(char)
    elsif char == ')'
      while !stack.empty? && stack.last != '('
        output << stack.pop
      end
      stack.pop  # Remove '('
    else
      while !stack.empty? && 
            stack.last != '(' && 
            precedence[stack.last] >= precedence[char]
        output << stack.pop
      end
      stack.push(char)
    end
  end
  
  while !stack.empty?
    output << stack.pop
  end
  
  output.join(' ')
end

puts infix_to_postfix("3 + 4 * 2")  # "3 4 2 * +"

# Balanced parentheses checker
def balanced_parentheses?(expression)
  stack = []
  
  expression.each_char do |char|
    case char
    when '(', '[', '{'
      stack.push(char)
    when ')', ']', '}'
      return false if stack.empty?
      
      last = stack.pop
      case char
      when ')'
        return false unless last == '('
      when ']'
        return false unless last == '['
      when '}'
        return false unless last == '{'
      end
    end
  end
  
  stack.empty?
end

puts balanced_parentheses?("()[]{}")     # true
puts balanced_parentheses?("([)]")       # false
puts balanced_parentheses?("{[()]}")     # true
```

## Time & Space Complexity
- **Push**: O(1) - Add to end of array
- **Pop**: O(1) - Remove from end of array
- **Peek**: O(1) - Access last element
- **Search**: O(n) - Linear search through elements
- **Space**: O(n) - Stores n elements

## Use Cases
- **Function calls**: Call stack in program execution
- **Expression evaluation**: Postfix and infix expressions
- **Undo operations**: Maintaining history of operations
- **Browser history**: Back button functionality
- **Memory management**: Stack-based memory allocation

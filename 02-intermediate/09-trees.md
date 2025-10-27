# Trees

## Overview
Trees are hierarchical data structures consisting of nodes connected by edges. Each tree has a root node, and every node except the root has exactly one parent. Trees are fundamental for representing hierarchical relationships.

## Key Concepts
- **Root**: The topmost node with no parent
- **Leaf**: Nodes with no children
- **Height**: Maximum depth from root to leaf
- **Binary Tree**: Each node has at most two children
- **Binary Search Tree**: Left child < parent < right child

## Ruby Implementation

```ruby
# Basic TreeNode class
class TreeNode
  attr_accessor :val, :left, :right
  
  def initialize(val = 0, left = nil, right = nil)
    @val = val
    @left = left
    @right = right
  end
end

# Binary Search Tree implementation
class BinarySearchTree
  attr_accessor :root
  
  def initialize
    @root = nil
  end
  
  # Insert a value into BST
  def insert(val)
    @root = insert_recursive(@root, val)
  end
  
  def insert_recursive(node, val)
    return TreeNode.new(val) if node.nil?
    
    if val < node.val
      node.left = insert_recursive(node.left, val)
    elsif val > node.val
      node.right = insert_recursive(node.right, val)
    end
    
    node
  end
  
  # Search for a value in BST
  def search(val)
    search_recursive(@root, val)
  end
  
  def search_recursive(node, val)
    return false if node.nil?
    return true if node.val == val
    
    if val < node.val
      search_recursive(node.left, val)
    else
      search_recursive(node.right, val)
    end
  end
  
  # Delete a value from BST
  def delete(val)
    @root = delete_recursive(@root, val)
  end
  
  def delete_recursive(node, val)
    return node if node.nil?
    
    if val < node.val
      node.left = delete_recursive(node.left, val)
    elsif val > node.val
      node.right = delete_recursive(node.right, val)
    else
      # Node to delete found
      if node.left.nil?
        return node.right
      elsif node.right.nil?
        return node.left
      end
      
      # Node has two children
      min_val = find_min(node.right)
      node.val = min_val
      node.right = delete_recursive(node.right, min_val)
    end
    
    node
  end
  
  def find_min(node)
    min_val = node.val
    while node.left
      min_val = node.left.val
      node = node.left
    end
    min_val
  end
  
  # Tree traversals
  def inorder_traversal(node = @root)
    return [] if node.nil?
    inorder_traversal(node.left) + [node.val] + inorder_traversal(node.right)
  end
  
  def preorder_traversal(node = @root)
    return [] if node.nil?
    [node.val] + preorder_traversal(node.left) + preorder_traversal(node.right)
  end
  
  def postorder_traversal(node = @root)
    return [] if node.nil?
    postorder_traversal(node.left) + postorder_traversal(node.right) + [node.val]
  end
  
  # Level order traversal (BFS)
  def level_order_traversal
    return [] if @root.nil?
    
    result = []
    queue = [@root]
    
    while !queue.empty?
      level_size = queue.length
      level = []
      
      level_size.times do
        node = queue.shift
        level << node.val
        queue << node.left if node.left
        queue << node.right if node.right
      end
      
      result << level
    end
    
    result
  end
  
  # Tree height
  def height(node = @root)
    return 0 if node.nil?
    1 + [height(node.left), height(node.right)].max
  end
  
  # Check if tree is balanced
  def balanced?(node = @root)
    return true if node.nil?
    
    left_height = height(node.left)
    right_height = height(node.right)
    
    (left_height - right_height).abs <= 1 && 
    balanced?(node.left) && 
    balanced?(node.right)
  end
  
  # Validate BST
  def valid_bst?(node = @root, min = nil, max = nil)
    return true if node.nil?
    
    return false if min && node.val <= min
    return false if max && node.val >= max
    
    valid_bst?(node.left, min, node.val) && 
    valid_bst?(node.right, node.val, max)
  end
end

# Example usage
bst = BinarySearchTree.new
[5, 3, 7, 1, 4, 6, 8].each { |val| bst.insert(val) }

puts "Inorder: #{bst.inorder_traversal}"      # [1, 3, 4, 5, 6, 7, 8]
puts "Preorder: #{bst.preorder_traversal}"   # [5, 3, 1, 4, 7, 6, 8]
puts "Postorder: #{bst.postorder_traversal}" # [1, 4, 3, 6, 8, 7, 5]
puts "Level order: #{bst.level_order_traversal}" # [[5], [3, 7], [1, 4, 6, 8]]
puts "Height: #{bst.height}"                 # 3
puts "Balanced: #{bst.balanced?}"            # true
puts "Valid BST: #{bst.valid_bst?}"          # true

# Lowest Common Ancestor
def lowest_common_ancestor(root, p, q)
  return root if root.nil? || root == p || root == q
  
  left = lowest_common_ancestor(root.left, p, q)
  right = lowest_common_ancestor(root.right, p, q)
  
  return root if left && right
  left || right
end

# Path sum
def has_path_sum(root, target_sum)
  return false if root.nil?
  
  if root.left.nil? && root.right.nil?
    return root.val == target_sum
  end
  
  remaining_sum = target_sum - root.val
  has_path_sum(root.left, remaining_sum) || has_path_sum(root.right, remaining_sum)
end

# Serialize and deserialize binary tree
def serialize(root)
  return "null" if root.nil?
  "#{root.val},#{serialize(root.left)},#{serialize(root.right)}"
end

def deserialize(data)
  values = data.split(',')
  deserialize_helper(values)
end

def deserialize_helper(values)
  val = values.shift
  return nil if val == "null"
  
  node = TreeNode.new(val.to_i)
  node.left = deserialize_helper(values)
  node.right = deserialize_helper(values)
  node
end
```

## Time & Space Complexity
- **Insert**: O(log n) average, O(n) worst case
- **Search**: O(log n) average, O(n) worst case
- **Delete**: O(log n) average, O(n) worst case
- **Traversals**: O(n) time, O(h) space (h = height)
- **Height**: O(n) time, O(h) space
- **Space**: O(n) for storing n nodes

## Use Cases
- **Database indexing**: B-trees for efficient data retrieval
- **File systems**: Directory structures
- **Expression parsing**: Parse trees for mathematical expressions
- **Decision making**: Decision trees in machine learning
- **Compression**: Huffman coding trees

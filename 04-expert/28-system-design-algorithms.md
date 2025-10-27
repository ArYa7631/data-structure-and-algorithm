# System Design Algorithms

## Overview
System design algorithms are essential for building scalable, distributed systems. These algorithms handle load balancing, data distribution, consistency, and fault tolerance in large-scale applications.

## Key Concepts
- **Consistent Hashing**: Distributed data placement
- **Load Balancing**: Distributing requests across servers
- **Caching Strategies**: Efficient data storage and retrieval
- **Distributed Algorithms**: Consensus and coordination
- **Rate Limiting**: Controlling request frequency

## Ruby Implementation

```ruby
# Consistent Hashing
class ConsistentHash
  def initialize(nodes = [], replicas = 3)
    @replicas = replicas
    @ring = {}
    @sorted_keys = []
    
    nodes.each { |node| add_node(node) }
  end
  
  def add_node(node)
    @replicas.times do |i|
      key = hash_key("#{node}:#{i}")
      @ring[key] = node
      @sorted_keys << key
    end
    @sorted_keys.sort!
  end
  
  def remove_node(node)
    @replicas.times do |i|
      key = hash_key("#{node}:#{i}")
      @ring.delete(key)
      @sorted_keys.delete(key)
    end
  end
  
  def get_node(key)
    return nil if @ring.empty?
    
    hash = hash_key(key)
    index = @sorted_keys.bsearch_index { |k| k >= hash }
    index ||= 0
    
    @ring[@sorted_keys[index]]
  end
  
  def get_nodes(key, count = 1)
    return [] if @ring.empty?
    
    hash = hash_key(key)
    index = @sorted_keys.bsearch_index { |k| k >= hash }
    index ||= 0
    
    nodes = []
    visited = Set.new
    
    count.times do
      node = @ring[@sorted_keys[index]]
      unless visited.include?(node)
        nodes << node
        visited.add(node)
      end
      index = (index + 1) % @sorted_keys.length
    end
    
    nodes
  end
  
  private
  
  def hash_key(key)
    # Simple hash function (in practice, use MD5 or SHA-1)
    key.hash.abs
  end
end

# Load Balancing Algorithms
class LoadBalancer
  def initialize(servers)
    @servers = servers
    @current_index = 0
    @request_counts = Hash.new(0)
  end
  
  # Round Robin
  def round_robin
    server = @servers[@current_index]
    @current_index = (@current_index + 1) % @servers.length
    server
  end
  
  # Weighted Round Robin
  def weighted_round_robin(weights)
    total_weight = weights.sum
    @current_index = (@current_index + 1) % total_weight
    
    current_weight = 0
    @servers.each_with_index do |server, i|
      current_weight += weights[i]
      return server if @current_index <= current_weight
    end
    
    @servers.last
  end
  
  # Least Connections
  def least_connections(connection_counts)
    min_connections = connection_counts.values.min
    candidates = connection_counts.select { |_, count| count == min_connections }
    candidates.keys.sample
  end
  
  # Least Response Time
  def least_response_time(response_times)
    min_time = response_times.values.min
    candidates = response_times.select { |_, time| time == min_time }
    candidates.keys.sample
  end
  
  # Random
  def random
    @servers.sample
  end
  
  # IP Hash
  def ip_hash(client_ip)
    hash = client_ip.hash.abs
    @servers[hash % @servers.length]
  end
end

# LRU Cache Implementation
class LRUCache
  class Node
    attr_accessor :key, :value, :prev, :next
    
    def initialize(key = nil, value = nil)
      @key = key
      @value = value
      @prev = nil
      @next = nil
    end
  end
  
  def initialize(capacity)
    @capacity = capacity
    @cache = {}
    @head = Node.new
    @tail = Node.new
    @head.next = @tail
    @tail.prev = @head
  end
  
  def get(key)
    node = @cache[key]
    return -1 unless node
    
    move_to_head(node)
    node.value
  end
  
  def put(key, value)
    node = @cache[key]
    
    if node
      node.value = value
      move_to_head(node)
    else
      new_node = Node.new(key, value)
      
      if @cache.size >= @capacity
        tail = pop_tail
        @cache.delete(tail.key)
      end
      
      @cache[key] = new_node
      add_node(new_node)
    end
  end
  
  private
  
  def add_node(node)
    node.prev = @head
    node.next = @head.next
    
    @head.next.prev = node
    @head.next = node
  end
  
  def remove_node(node)
    prev_node = node.prev
    next_node = node.next
    
    prev_node.next = next_node
    next_node.prev = prev_node
  end
  
  def move_to_head(node)
    remove_node(node)
    add_node(node)
  end
  
  def pop_tail
    last_node = @tail.prev
    remove_node(last_node)
    last_node
  end
end

# Distributed Consensus - Raft Algorithm (Simplified)
class RaftNode
  attr_accessor :id, :state, :current_term, :voted_for, :log, :commit_index, :last_applied
  
  def initialize(id)
    @id = id
    @state = :follower  # :follower, :candidate, :leader
    @current_term = 0
    @voted_for = nil
    @log = []
    @commit_index = 0
    @last_applied = 0
    @votes_received = 0
    @next_index = {}
    @match_index = {}
  end
  
  def start_election(nodes)
    @state = :candidate
    @current_term += 1
    @voted_for = @id
    @votes_received = 1
    
    # Request votes from other nodes
    nodes.each do |node|
      next if node.id == @id
      
      if request_vote(node)
        @votes_received += 1
      end
    end
    
    # Check if we won the election
    if @votes_received > nodes.length / 2
      become_leader(nodes)
    else
      @state = :follower
    end
  end
  
  def request_vote(candidate)
    if candidate.current_term > @current_term && @voted_for.nil?
      @current_term = candidate.current_term
      @voted_for = candidate.id
      true
    else
      false
    end
  end
  
  def become_leader(nodes)
    @state = :leader
    
    # Initialize next_index and match_index
    nodes.each do |node|
      @next_index[node.id] = @log.length
      @match_index[node.id] = 0
    end
    
    # Send heartbeat to all nodes
    send_heartbeat(nodes)
  end
  
  def send_heartbeat(nodes)
    nodes.each do |node|
      next if node.id == @id
      
      # Send AppendEntries RPC
      append_entries(node)
    end
  end
  
  def append_entries(follower)
    # Simplified AppendEntries implementation
    if follower.current_term <= @current_term
      follower.current_term = @current_term
      follower.state = :follower
      true
    else
      false
    end
  end
  
  def append_log_entry(entry)
    @log << { term: @current_term, entry: entry }
    
    # Replicate to followers (simplified)
    # In real implementation, this would be done asynchronously
  end
end

# Rate Limiting Algorithms
class RateLimiter
  def initialize(max_requests, window_size)
    @max_requests = max_requests
    @window_size = window_size
    @requests = []
  end
  
  # Sliding Window Rate Limiter
  def allow_request?
    current_time = Time.now.to_f
    
    # Remove old requests outside the window
    @requests.reject! { |time| current_time - time > @window_size }
    
    if @requests.length < @max_requests
      @requests << current_time
      true
    else
      false
    end
  end
  
  def remaining_requests
    @max_requests - @requests.length
  end
  
  def reset_time
    return 0 if @requests.empty?
    
    oldest_request = @requests.min
    Time.now.to_f - oldest_request
  end
end

# Token Bucket Rate Limiter
class TokenBucket
  def initialize(capacity, refill_rate)
    @capacity = capacity
    @refill_rate = refill_rate
    @tokens = capacity
    @last_refill = Time.now.to_f
  end
  
  def allow_request?(tokens_needed = 1)
    refill_tokens
    
    if @tokens >= tokens_needed
      @tokens -= tokens_needed
      true
    else
      false
    end
  end
  
  def remaining_tokens
    refill_tokens
    @tokens
  end
  
  private
  
  def refill_tokens
    current_time = Time.now.to_f
    time_passed = current_time - @last_refill
    
    tokens_to_add = time_passed * @refill_rate
    @tokens = [@capacity, @tokens + tokens_to_add].min
    @last_refill = current_time
  end
end

# Distributed Lock (Simplified)
class DistributedLock
  def initialize(lock_key, ttl = 10)
    @lock_key = lock_key
    @ttl = ttl
    @locked = false
    @lock_timestamp = nil
  end
  
  def acquire_lock
    return true if @locked
    
    current_time = Time.now.to_f
    
    # Simulate acquiring lock from distributed store
    if acquire_lock_from_store(@lock_key, @ttl)
      @locked = true
      @lock_timestamp = current_time
      true
    else
      false
    end
  end
  
  def release_lock
    return false unless @locked
    
    # Simulate releasing lock from distributed store
    if release_lock_from_store(@lock_key)
      @locked = false
      @lock_timestamp = nil
      true
    else
      false
    end
  end
  
  def extend_lock(new_ttl)
    return false unless @locked
    
    # Simulate extending lock in distributed store
    if extend_lock_in_store(@lock_key, new_ttl)
      @ttl = new_ttl
      @lock_timestamp = Time.now.to_f
      true
    else
      false
    end
  end
  
  private
  
  def acquire_lock_from_store(key, ttl)
    # Simulate distributed store operation
    # In real implementation, this would use Redis, etcd, or similar
    rand > 0.1  # 90% success rate for simulation
  end
  
  def release_lock_from_store(key)
    # Simulate distributed store operation
    rand > 0.05  # 95% success rate for simulation
  end
  
  def extend_lock_in_store(key, ttl)
    # Simulate distributed store operation
    rand > 0.1  # 90% success rate for simulation
  end
end

# Example usage
puts "=== Consistent Hashing ==="
ch = ConsistentHash.new(['server1', 'server2', 'server3'])
puts "Key 'user123' maps to: #{ch.get_node('user123')}"
puts "Key 'user456' maps to: #{ch.get_node('user456')}"

ch.add_node('server4')
puts "After adding server4, 'user123' maps to: #{ch.get_node('user123')}"

puts "\n=== Load Balancing ==="
servers = ['server1', 'server2', 'server3']
lb = LoadBalancer.new(servers)

puts "Round Robin:"
5.times { puts "  #{lb.round_robin}" }

weights = [3, 1, 2]
puts "Weighted Round Robin:"
5.times { puts "  #{lb.weighted_round_robin(weights)}" }

puts "\n=== LRU Cache ==="
cache = LRUCache.new(3)
cache.put(1, 'value1')
cache.put(2, 'value2')
cache.put(3, 'value3')
puts "Get key 1: #{cache.get(1)}"
cache.put(4, 'value4')  # Evicts key 2
puts "Get key 2 (should be -1): #{cache.get(2)}"

puts "\n=== Rate Limiting ==="
rl = RateLimiter.new(5, 10)  # 5 requests per 10 seconds
puts "Allow request: #{rl.allow_request?}"
puts "Remaining requests: #{rl.remaining_requests}"

tb = TokenBucket.new(10, 2)  # 10 tokens, refill 2 per second
puts "Token bucket allow request: #{tb.allow_request?(3)}"
puts "Remaining tokens: #{tb.remaining_tokens}"

puts "\n=== Distributed Lock ==="
lock = DistributedLock.new('resource_lock', 5)
puts "Acquire lock: #{lock.acquire_lock}"
puts "Extend lock: #{lock.extend_lock(10)}"
puts "Release lock: #{lock.release_lock}"

puts "\n=== Raft Consensus ==="
nodes = [RaftNode.new(1), RaftNode.new(2), RaftNode.new(3)]
leader = nodes[0]
leader.start_election(nodes)
puts "Node 1 state: #{leader.state}"
puts "Node 1 term: #{leader.current_term}"
```

## Time & Space Complexity
- **Consistent Hashing**: O(log n) lookup, O(n) space
- **Load Balancing**: O(1) per request, O(n) space
- **LRU Cache**: O(1) get/put, O(capacity) space
- **Rate Limiting**: O(1) per request, O(requests) space
- **Distributed Lock**: O(1) operations, O(1) space per lock
- **Raft Consensus**: O(n) per election, O(log entries) space

## Use Cases
- **Distributed Systems**: Data placement and load distribution
- **Microservices**: Service discovery and load balancing
- **Caching**: Efficient data storage and retrieval
- **API Management**: Rate limiting and throttling
- **Database Systems**: Consensus and replication
- **CDN Systems**: Content distribution and caching

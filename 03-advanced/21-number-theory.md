# Number Theory

## Overview
Number theory algorithms solve mathematical problems involving integers, primes, modular arithmetic, and divisibility. These algorithms are essential for cryptography, competitive programming, and mathematical computations.

## Key Concepts
- **Prime Numbers**: Efficient primality testing and generation
- **GCD and LCM**: Greatest common divisor and least common multiple
- **Modular Arithmetic**: Operations under modulo
- **Chinese Remainder Theorem**: Solving systems of congruences
- **Euler's Totient Function**: Counting coprime numbers

## Ruby Implementation

```ruby
# Sieve of Eratosthenes for Prime Generation
def sieve_of_eratosthenes(n)
  is_prime = Array.new(n + 1, true)
  is_prime[0] = is_prime[1] = false
  
  (2..Math.sqrt(n).to_i).each do |i|
    if is_prime[i]
      (i * i).step(n, i) { |j| is_prime[j] = false }
    end
  end
  
  primes = []
  (2..n).each { |i| primes << i if is_prime[i] }
  primes
end

# Miller-Rabin Primality Test
def miller_rabin(n, k = 10)
  return false if n < 2
  return true if n == 2
  return false if n.even?
  
  # Write n-1 as d * 2^r
  d = n - 1
  r = 0
  while d.even?
    d /= 2
    r += 1
  end
  
  # Witness loop
  k.times do
    a = rand(2..n - 2)
    x = modular_exponentiation(a, d, n)
    
    next if x == 1 || x == n - 1
    
    (r - 1).times do
      x = (x * x) % n
      return false if x == n - 1
    end
    
    return false
  end
  
  true
end

# Modular Exponentiation
def modular_exponentiation(base, exponent, modulus)
  result = 1
  base = base % modulus
  
  while exponent > 0
    if exponent.odd?
      result = (result * base) % modulus
    end
    exponent >>= 1
    base = (base * base) % modulus
  end
  
  result
end

# Extended Euclidean Algorithm
def extended_gcd(a, b)
  return [b, 0, 1] if a == 0
  
  gcd, x1, y1 = extended_gcd(b % a, a)
  x = y1 - (b / a) * x1
  y = x1
  
  [gcd, x, y]
end

# Modular Inverse
def modular_inverse(a, m)
  gcd, x, y = extended_gcd(a, m)
  return nil if gcd != 1
  
  (x % m + m) % m
end

# Chinese Remainder Theorem
def chinese_remainder_theorem(remainders, moduli)
  n = moduli.length
  return nil if n == 0
  
  result = remainders[0]
  current_mod = moduli[0]
  
  (1...n).each do |i|
    gcd, x, y = extended_gcd(current_mod, moduli[i])
    return nil if gcd != 1
    
    result = result + (remainders[i] - result) * x * current_mod
    current_mod *= moduli[i]
    result %= current_mod
  end
  
  result
end

# Euler's Totient Function
def euler_totient(n)
  result = n
  p = 2
  
  while p * p <= n
    if n % p == 0
      while n % p == 0
        n /= p
      end
      result -= result / p
    end
    p += 1
  end
  
  result -= result / n if n > 1
  result
end

# Prime Factorization
def prime_factorization(n)
  factors = {}
  p = 2
  
  while p * p <= n
    while n % p == 0
      factors[p] ||= 0
      factors[p] += 1
      n /= p
    end
    p += 1
  end
  
  factors[n] = 1 if n > 1
  factors
end

# Least Common Multiple
def lcm(a, b)
  (a * b) / gcd(a, b)
end

def gcd(a, b)
  b == 0 ? a : gcd(b, a % b)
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

# Lucas Theorem for Binomial Coefficients
def lucas_theorem(n, k, p)
  return 1 if k == 0
  
  (binomial_coefficient(n % p, k % p) * lucas_theorem(n / p, k / p, p)) % p
end

def binomial_coefficient(n, k)
  return 0 if k > n
  return 1 if k == 0 || k == n
  
  result = 1
  (0...k).each do |i|
    result = result * (n - i) / (i + 1)
  end
  
  result
end

# Pollard's Rho Algorithm for Factorization
def pollard_rho(n)
  return 2 if n.even?
  
  loop do
    x = rand(2..n - 1)
    y = x
    c = rand(1..n - 1)
    d = 1
        
    while d == 1
      x = (x * x + c) % n
      y = (y * y + c) % n
      y = (y * y + c) % n
      d = gcd((x - y).abs, n)
    end
        
    return d if d != n
  end
end

# Example usage
puts "=== Prime Generation ==="
primes = sieve_of_eratosthenes(50)
puts "Primes up to 50: #{primes}"

puts "\n=== Primality Testing ==="
puts "Is 97 prime? #{miller_rabin(97)}"
puts "Is 100 prime? #{miller_rabin(100)}"

puts "\n=== Modular Arithmetic ==="
puts "2^10 mod 7: #{modular_exponentiation(2, 10, 7)}"
puts "Inverse of 3 mod 7: #{modular_inverse(3, 7)}"

puts "\n=== GCD and LCM ==="
puts "GCD(48, 18): #{gcd(48, 18)}"
puts "LCM(12, 18): #{lcm(12, 18)}"

puts "\n=== Chinese Remainder Theorem ==="
remainders = [2, 3, 2]
moduli = [3, 5, 7]
puts "CRT solution: #{chinese_remainder_theorem(remainders, moduli)}"

puts "\n=== Euler's Totient ==="
puts "φ(12): #{euler_totient(12)}"
puts "φ(17): #{euler_totient(17)}"

puts "\n=== Prime Factorization ==="
puts "Factorization of 60: #{prime_factorization(60)}"
puts "Factorization of 97: #{prime_factorization(97)}"

puts "\n=== FFT Polynomial Multiplication ==="
poly1 = [1, 2, 3]  # 1 + 2x + 3x²
poly2 = [4, 5]     # 4 + 5x
result = FFT.multiply(poly1, poly2)
puts "Polynomial multiplication result: #{result}"

puts "\n=== Lucas Theorem ==="
puts "C(10,3) mod 7: #{lucas_theorem(10, 3, 7)}"

puts "\n=== Pollard's Rho ==="
puts "Factor of 8051: #{pollard_rho(8051)}"
```

## Time & Space Complexity
- **Sieve of Eratosthenes**: O(n log log n) time, O(n) space
- **Miller-Rabin**: O(k log³ n) time, O(1) space
- **Extended GCD**: O(log min(a,b)) time, O(log min(a,b)) space
- **Modular Exponentiation**: O(log exponent) time, O(1) space
- **Chinese Remainder**: O(n log M) time, O(1) space
- **Euler's Totient**: O(√n) time, O(1) space

## Use Cases
- **Cryptography**: RSA, Diffie-Hellman key exchange
- **Competitive Programming**: Mathematical problem solving
- **Random Number Generation**: Prime-based generators
- **Error Detection**: Checksums and hash functions
- **Optimization**: Integer programming problems

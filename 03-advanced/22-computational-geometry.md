# Computational Geometry

## Overview
Computational geometry algorithms solve problems involving geometric objects like points, lines, polygons, and curves. These algorithms are essential for computer graphics, robotics, and geographic information systems.

## Key Concepts
- **Convex Hull**: Smallest convex polygon containing all points
- **Line Intersection**: Finding intersection points of lines/segments
- **Closest Pair**: Finding nearest pair of points
- **Polygon Operations**: Area, perimeter, point-in-polygon
- **Sweep Line**: Processing geometric events in order

## Ruby Implementation

```ruby
# Point class for geometric operations
class Point
  attr_accessor :x, :y
  
  def initialize(x, y)
    @x = x.to_f
    @y = y.to_f
  end
  
  def distance_to(other)
    Math.sqrt((@x - other.x)**2 + (@y - other.y)**2)
  end
  
  def cross_product(other)
    @x * other.y - @y * other.x
  end
  
  def dot_product(other)
    @x * other.x + @y * other.y
  end
  
  def to_s
    "(#{@x}, #{@y})"
  end
  
  def ==(other)
    (@x - other.x).abs < 1e-9 && (@y - other.y).abs < 1e-9
  end
end

# Convex Hull using Graham Scan
def convex_hull_graham(points)
  return points if points.length < 3
  
  # Find bottom-most point (and leftmost in case of tie)
  pivot = points.min_by { |p| [p.y, p.x] }
  
  # Sort points by polar angle with respect to pivot
  sorted_points = points.sort_by do |p|
    angle = Math.atan2(p.y - pivot.y, p.x - pivot.x)
    [angle, pivot.distance_to(p)]
  end
  
  # Build convex hull
  hull = [sorted_points[0], sorted_points[1]]
  
  (2...sorted_points.length).each do |i|
    while hull.length > 1 && 
          orientation(hull[-2], hull[-1], sorted_points[i]) != 2
      hull.pop
    end
    hull << sorted_points[i]
  end
  
  hull
end

# Orientation of three points
def orientation(p, q, r)
  val = (q.y - p.y) * (r.x - q.x) - (q.x - p.x) * (r.y - q.y)
  return 0 if val.abs < 1e-9  # Collinear
  val > 0 ? 1 : 2  # Clockwise or Counterclockwise
end

# Convex Hull using Andrew's Monotone Chain
def convex_hull_andrew(points)
  return points if points.length < 3
  
  # Sort points by x-coordinate, then by y-coordinate
  sorted_points = points.sort_by { |p| [p.x, p.y] }
  
  # Build lower hull
  lower = []
  sorted_points.each do |p|
    while lower.length >= 2 && 
          orientation(lower[-2], lower[-1], p) != 2
      lower.pop
    end
    lower << p
  end
  
  # Build upper hull
  upper = []
  sorted_points.reverse.each do |p|
    while upper.length >= 2 && 
          orientation(upper[-2], upper[-1], p) != 2
      upper.pop
    end
    upper << p
  end
  
  # Remove duplicate points
  hull = lower + upper
  hull.uniq
end

# Line Segment Intersection
class LineSegment
  attr_accessor :p1, :p2
  
  def initialize(p1, p2)
    @p1 = p1
    @p2 = p2
  end
  
  def intersects?(other)
    o1 = orientation(@p1, @p2, other.p1)
    o2 = orientation(@p1, @p2, other.p2)
    o3 = orientation(other.p1, other.p2, @p1)
    o4 = orientation(other.p1, other.p2, @p2)
    
    # General case
    if o1 != o2 && o3 != o4
      return true
    end
    
    # Special cases
    if o1 == 0 && on_segment(@p1, other.p1, @p2)
      return true
    end
    
    if o2 == 0 && on_segment(@p1, other.p2, @p2)
      return true
    end
    
    if o3 == 0 && on_segment(other.p1, @p1, other.p2)
      return true
    end
    
    if o4 == 0 && on_segment(other.p1, @p2, other.p2)
      return true
    end
    
    false
  end
  
  private
  
  def on_segment(p, q, r)
    q.x <= [p.x, r.x].max && q.x >= [p.x, r.x].min &&
    q.y <= [p.y, r.y].max && q.y >= [p.y, r.y].min
  end
end

# Closest Pair of Points (Divide and Conquer)
def closest_pair(points)
  return Float::INFINITY if points.length < 2
  
  # Sort by x-coordinate
  sorted_points = points.sort_by(&:x)
  closest_pair_recursive(sorted_points)
end

def closest_pair_recursive(points)
  n = points.length
  
  if n <= 3
    min_dist = Float::INFINITY
    (0...n).each do |i|
      (i + 1...n).each do |j|
        dist = points[i].distance_to(points[j])
        min_dist = [min_dist, dist].min
      end
    end
    return min_dist
  end
  
  mid = n / 2
  mid_point = points[mid]
  
  # Recursively find closest points in left and right halves
  dl = closest_pair_recursive(points[0...mid])
  dr = closest_pair_recursive(points[mid...n])
  
  d = [dl, dr].min
  
  # Find points close to the vertical line
  strip = points.select { |p| (p.x - mid_point.x).abs < d }
  strip.sort_by!(&:y)
  
  # Check points in strip
  min_dist = d
  (0...strip.length).each do |i|
    j = i + 1
    while j < strip.length && (strip[j].y - strip[i].y) < min_dist
      dist = strip[i].distance_to(strip[j])
      min_dist = [min_dist, dist].min
      j += 1
    end
  end
  
  min_dist
end

# Point in Polygon Test (Ray Casting)
def point_in_polygon(point, polygon)
  n = polygon.length
  inside = false
  
  (0...n).each do |i|
    j = (i + 1) % n
    p1 = polygon[i]
    p2 = polygon[j]
    
    if ((p1.y > point.y) != (p2.y > point.y)) &&
       (point.x < (p2.x - p1.x) * (point.y - p1.y) / (p2.y - p1.y) + p1.x)
      inside = !inside
    end
  end
  
  inside
end

# Polygon Area (Shoelace Formula)
def polygon_area(polygon)
  n = polygon.length
  area = 0.0
  
  (0...n).each do |i|
    j = (i + 1) % n
    area += polygon[i].x * polygon[j].y
    area -= polygon[j].x * polygon[i].y
  end
  
  area.abs / 2.0
end

# Polygon Perimeter
def polygon_perimeter(polygon)
  n = polygon.length
  perimeter = 0.0
  
  (0...n).each do |i|
    j = (i + 1) % n
    perimeter += polygon[i].distance_to(polygon[j])
  end
  
  perimeter
end

# Line-Point Distance
def point_to_line_distance(point, line_start, line_end)
  a = point.x - line_start.x
  b = point.y - line_start.y
  c = line_end.x - line_start.x
  d = line_end.y - line_start.y
  
  dot = a * c + b * d
  len_sq = c * c + d * d
  
  return Float::INFINITY if len_sq == 0
  
  param = dot / len_sq
  
  if param < 0
    xx = line_start.x
    yy = line_start.y
  elsif param > 1
    xx = line_end.x
    yy = line_end.y
  else
    xx = line_start.x + param * c
    yy = line_start.y + param * d
  end
  
  dx = point.x - xx
  dy = point.y - yy
  Math.sqrt(dx * dx + dy * dy)
end

# Circle through Three Points
def circle_through_three_points(p1, p2, p3)
  ax = p1.x
  ay = p1.y
  bx = p2.x
  by = p2.y
  cx = p3.x
  cy = p3.y
  
  d = 2 * (ax * (by - cy) + bx * (cy - ay) + cx * (ay - by))
  
  return nil if d.abs < 1e-9
  
  ux = ((ax * ax + ay * ay) * (by - cy) + 
        (bx * bx + by * by) * (cy - ay) + 
        (cx * cx + cy * cy) * (ay - by)) / d
  
  uy = ((ax * ax + ay * ay) * (cx - bx) + 
        (bx * bx + by * by) * (ax - cx) + 
        (cx * cx + cy * cy) * (bx - ax)) / d
  
  center = Point.new(ux, uy)
  radius = center.distance_to(p1)
  
  { center: center, radius: radius }
end

# Example usage
puts "=== Convex Hull (Graham Scan) ==="
points = [
  Point.new(0, 3), Point.new(1, 1), Point.new(2, 2),
  Point.new(4, 4), Point.new(0, 0), Point.new(1, 2),
  Point.new(3, 1), Point.new(3, 3)
]
hull = convex_hull_graham(points)
puts "Convex hull: #{hull.map(&:to_s).join(', ')}"

puts "\n=== Convex Hull (Andrew's) ==="
hull2 = convex_hull_andrew(points)
puts "Convex hull: #{hull2.map(&:to_s).join(', ')}"

puts "\n=== Line Segment Intersection ==="
seg1 = LineSegment.new(Point.new(0, 0), Point.new(2, 2))
seg2 = LineSegment.new(Point.new(0, 2), Point.new(2, 0))
puts "Segments intersect: #{seg1.intersects?(seg2)}"

puts "\n=== Closest Pair ==="
closest_dist = closest_pair(points)
puts "Closest pair distance: #{closest_dist.round(3)}"

puts "\n=== Point in Polygon ==="
polygon = [
  Point.new(0, 0), Point.new(4, 0), Point.new(4, 4),
  Point.new(0, 4)
]
test_point = Point.new(2, 2)
puts "Point #{test_point} in polygon: #{point_in_polygon(test_point, polygon)}"

puts "\n=== Polygon Area and Perimeter ==="
area = polygon_area(polygon)
perimeter = polygon_perimeter(polygon)
puts "Polygon area: #{area}"
puts "Polygon perimeter: #{perimeter.round(3)}"

puts "\n=== Point to Line Distance ==="
point = Point.new(1, 1)
line_start = Point.new(0, 0)
line_end = Point.new(3, 4)
distance = point_to_line_distance(point, line_start, line_end)
puts "Distance from #{point} to line: #{distance.round(3)}"

puts "\n=== Circle through Three Points ==="
circle = circle_through_three_points(
  Point.new(0, 0), Point.new(2, 0), Point.new(1, 1)
)
if circle
  puts "Circle center: #{circle[:center]}, radius: #{circle[:radius].round(3)}"
else
  puts "No circle (collinear points)"
end
```

## Time & Space Complexity
- **Convex Hull (Graham)**: O(n log n) time, O(n) space
- **Convex Hull (Andrew)**: O(n log n) time, O(n) space
- **Line Intersection**: O(1) time, O(1) space
- **Closest Pair**: O(n log n) time, O(n) space
- **Point in Polygon**: O(n) time, O(1) space
- **Polygon Area**: O(n) time, O(1) space

## Use Cases
- **Computer Graphics**: Rendering and collision detection
- **Robotics**: Path planning and obstacle avoidance
- **GIS**: Geographic data processing
- **Game Development**: Physics and collision systems
- **CAD Systems**: Geometric modeling and design

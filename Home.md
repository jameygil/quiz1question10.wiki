stack is a last in first out data structure whereas queue is first in first out data structure. 

module Saying
  def element
    puts "greeting: Hi there!"
  end
end

class Includes
  include saying
end
class Extends
  extend saying
end

puts "Include"
Includes.new.element   
puts "Extend"
Extends.element
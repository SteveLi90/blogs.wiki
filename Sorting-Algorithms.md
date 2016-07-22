# Bubble Sort

Bubble sort is easy, you just need to take the element from the beginning as a comparable element, and compare with the neighbor element next to it. If the neighbor element less than it, exchange the position, and compare with the next neighbor element. If the neighbor element greater than it,  take the neighbor element as the comparable element and compare with its neighbor.

Here is the code written by python and ruby:

**Python:**

`def bubble_sort(seq):`
    `"""Inefficiently sort the mutable sequence (list) in place.`
       `seq MUST BE A MUTABLE SEQUENCE.`
 
       `As with list.sort() and random.shuffle this does NOT return `
    `"""`
    `changed = True`
    `while changed:`
        `changed = False`
        `for i in xrange(len(seq) - 1):`
            `if seq[i] > seq[i+1]:`
                `seq[i], seq[i+1] = seq[i+1], seq[i]`
                `changed = True`
    `return seq`
 
`if __name__ == "__main__":`
   `"""Sample usage and simple test suite"""`
 
   `from random import shuffle`
 
   `testset = range(100)`
   `testcase = testset[:] # make a copy`
   `shuffle(testcase)`
   `assert testcase != testset  # we've shuffled it`
   `bubble_sort(testcase)`
   `assert testcase == testset  # we've unshuffled it back into a copy`

**ruby:**
`def bubbleSort(arr)`
    `n = arr.length`
    `loop do`
        `swapped = false`
        
        `(n-1).times do |i|`
            `if arr[i] > arr[i+1]`
                `arr[i], arr[i+1] = arr[i+1], arr[i]`
                `swapped = true`
            `end`
        `end`
        
        `break if not swapped`
    `end`
    `return arr`
`end`


`arr = Array.new(10000)`
`arr = 10000.times.map{0 + Random.rand(10000)}`
`arr = bubbleSort(arr)`
`puts arr`
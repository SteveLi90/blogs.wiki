### Here is all of visualize [sorting](http://www.cs.usfca.edu/~galles/visualization/ComparisonSort.html)

# Bubble Sort

Bubble sort is easy, you just need to take the element from the beginning as a comparable element, and compare with the neighbor element next to it. If the neighbor element less than it, exchange the position, and compare with the next neighbor element. If the neighbor element greater than it,  take the neighbor element as the comparable element and compare with its neighbor. 

![bubble sort](http://mmbiz.qpic.cn/mmbiz/2A8tXicCG8ymuzP7hgSxdQNWOZWSLfCBNnSm1evBaXsiamEwprKLHE23j9qrqI3J36p3GbTO39Cic9BO3c0o97YyQ/0?tp=webp&wxfrom=5&wx_lazy=1)


Here is the code written by python and ruby:

**Python:**
```python
def shortBubbleSort(alist):
    exchanges = True
    passNum = len(alist)-1
    while passNum >0 and exchanges:
        exchanges = False
        for i in range(passNum):
            if alist[i]>alist[i+1]:
                exchanges = Ture
                temp = alist[i]
                alist[i] = alist[i+1]
                alist[i+1] = temp
        passNum -= 1
```


**ruby:**
```ruby
def bubbleSort(arr)
    n = arr.length
    loop do
        swapped = false
        
        (n-1).times do |i|
            if arr[i] > arr[i+1]
                arr[i], arr[i+1] = arr[i+1], arr[i]
                swapped = true
            end
        end
        
        break if not swapped
    end
    return arr
end


arr = Array.new(10000)
arr = 10000.times.map{0 + Random.rand(10000)}
arr = bubbleSort(arr)
puts arr
```

# Selection Sort

Selection sort just select the smallest or biggest element in the set, and exchange it with the serial order element or another empty set.

![selection sort](http://mmbiz.qpic.cn/mmbiz/2A8tXicCG8ymuzP7hgSxdQNWOZWSLfCBNqZiaicWDc1JGYMU25eU49nicWkjWBr7iaPnORA6hpPz95H4sfWjQ7o0yoA/0?tp=webp&wxfrom=5&wx_lazy=1)

**Python:**
```python
def selectionSort(alist):
    for i in range(len(alist)-1,0,-1):   # a loop for each position
        posMax = 0
        for loc in range(1,i+1):         # a sub loop to find the largest number
            if alist[loc]>alist[posMax]:
                posMax=loc

        temp = alist[i]                  # exchange the number at current
        alist[i] = alist[posMax]         # position and the largest number
        alist[posMax] = temp
```

**Ruby**
```ruby
def slct_sort (arr)
    n = arr.length 
    (n).times do |j|
        index = j
        for i in j..n-1
            if arr[i] < arr[index]
                index = i
            end   
        end
        arr[j], arr[index] = arr[index], arr[j]
    end
    return arr
end

arr = Array.new(10000)
arr = 10000.times.map{0 + Random.rand(10000)}
arr = slct_sort(arr)
puts arr
```

# insertion sort
Suppose, you want to sort elements in ascending as in above figure. Then,

* Step 1: The second element of an array is compared with the elements that appears before it (only first element in this case). If the second element is smaller than first element, second element is inserted in the position of first element. After first step, first two elements of an array will be sorted.
* Step 2: The third element of an array is compared with the elements that appears before it (first and second element). If third element is smaller than first element, it is inserted in the position of first element. If third element is larger than first element but, smaller than second element, it is inserted in the position of second element. If third element is larger than both the elements, it is kept in the position as it is. After second step, first three elements of an array will be sorted.
* Step 3: Similary, the fourth element of an array is compared with the elements that appears before it (first, second and third element) and the same procedure is applied and that element is inserted in the proper position. After third step, first four elements of an array will be sorted.
If there are n elements to be sorted. Then, this procedure is repeated n-1 times to get sorted list of array.

python

```python
def insertSort(alist):
    for i in range(1,len(alist)):
        curr = alist[i]
        pos = i
# compare the current number and the previous number
        while pos >0 and alist[pos-1]> curr:
            alist[pos] = alist[pos-1]
            pos = pos-1
# put the number in the right place
        alist[pos]=curr
```

ruby:

```ruby
class Array
  def insertionsort!
    1.upto(length - 1) do |i|
      value = self[i]
      j = i - 1
      while j >= 0 and self[j] > value
        self[j+1] = self[j]
        j -= 1
      end
      self[j+1] = value
    end
    self
  end
end
ary = [7,6,5,9,8,4,3,1,2,0]
p ary.insertionsort!
# => [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```

# Shell Sort

The shell sort, sometimes called the “diminishing increment sort,” improves on the insertion sort by breaking the original list into a number of smaller sublists, each of which is sorted using an insertion sort. The unique way that these sublists are chosen is the key to the shell sort. Instead of breaking the list into sublists of contiguous items, the shell sort uses an increment i, sometimes called the gap, to create a sublist by choosing all items that are i items apart.

![shell sort](http://mmbiz.qpic.cn/mmbiz/2A8tXicCG8ymuzP7hgSxdQNWOZWSLfCBN2Y0sg8gyBBiaib2xicPaibFBMO4Z7Micq6P6mIWc3kBmNrJgJN8dGOibckFQ/0?tp=webp&wxfrom=5&wx_lazy=1)

python

```python
def shell(seq):
    inc = len(seq) // 2
    while inc:
        for i, el in enumerate(seq):
            while i >= inc and seq[i - inc] > el:
                seq[i] = seq[i - inc]
                i -= inc
            seq[i] = el
        inc = 1 if inc == 2 else int(inc * 5.0 / 11)
 
data = [22, 7, 2, -5, 8, 4]
shell(data)
print data # [-5, 2, 4, 7, 8, 22]
```

ruby:

```ruby
class Array
  def shellsort!
    inc = length / 2
    while inc != 0
      inc.step(length-1) do |i|
        el = self[i]
        while i >= inc and self[i - inc] > el
          self[i] = self[i - inc]
          i -= inc
        end
        self[i] = el
      end
      inc = (inc == 2 ? 1 : (inc * 5.0 / 11).to_i)
    end
    self
  end
end
 
data = [22, 7, 2, -5, 8, 4]
data.shellsort!
p data # [-5, 2, 4, 7, 8, 22]
```

# Merge Sort

Think about that: if you want to sort a data set, you can divide this dataset by 2, so you can do sort for this two datasets in the same time. In a same way, you can sort this two data sets by four sub datasets. So the minimum dataset has 2 or 1 element. Ok, now you can sort two subdatasets to one dataset. The benefit to do this is these two subdatasets are sequential dataset. so you just need to combine them as the order.

![merge sort](http://mmbiz.qpic.cn/mmbiz/2A8tXicCG8ymuzP7hgSxdQNWOZWSLfCBNTeQBgjTvmp5dvBSzVo0SJYEwmbr6bS2Dxz2qOR7hpv1eHIo6WGr2HA/0?tp=webp&wxfrom=5&wx_lazy=1) 

python:

```python
from collections import deque

def merge_sort(1st):
    if len(1st) <=1:
        return 1st
    
    def merge(left,right):
        merged,left,right = deque(),deque(left),deque(right)
        while left and right:
            merged.append(left.popleft() if left[0] <= right[0] else right.popleft())
        merged.extend(right if right else left)
        return list(merged)
    
    middle = int(len(1st) // 2)
    left = merge_sort(1st[:middle])
    right = merge_sort(1st[middle:])
    return merge(left,right)
```

python2:

```python
def mergeSort(alist):
    if len(alist)>1:
        mid = len(alist)//2
        left = alist[:mid]
        right = alist[mid:]

        mergeSort(left)
        mergeSort(right)

        i=j=k=0

        while i < len(left) and j < len(right):
            if left[i] < right[j]:
                alist[k] = left[i]
                i+=1
            else:
                alist[k]=right[j]
                j+=1
            k+=1

        while i < len(left):
            alist[k] = left[i]
            i+=1
            k+=1

        while j < len(right):
            alist[k] = right[j]
            j+=1
            k+=1
    print("Merging:", alist)
```

ruby1:
```ruby
def merge(left,right)
    final = []
    until left.empty? or right.empty?
        final << (left.first < right.first ? left.shift : right.shift)
    end
    final + left + right
end

def merge_sort(array)
    return array if array.size < 2
    pivot = array.size / 2
    merge(merge_sort(array[0...pivot]), merge_sort(array[pivot..-1]))
end

arr = Array.new(100000)
arr = 100000.times.map{0 + Random.rand(100000)}
arr = merge_sort(arr)
puts arr
```

ruby2:
```ruby
# !/usr/bin/env ruby
# Merge Sort Ruby Solution
# By: Mark Miyashita

def merge_sort(lst)
  if lst.length <= 1
    lst
  else
    mid = (lst.length / 2).floor
    left = merge_sort(lst[0..mid - 1])
    right = merge_sort(lst[mid..lst.length])
    merge(left, right)
  end
end

def merge(left, right)
  if left.empty?
    right
  elsif right.empty?
    left
  elsif left.first < right.first
    [left.first] + merge(left[1..left.length], right)
  else
    [right.first] + merge(left, right[1..right.length])
  end
end

arr = Array.new(100000)
arr = 100000.times.map{0 + Random.rand(100000)}
arr = merge_sort(arr)
puts arr
```

# Quick Sort

find a element as the pivot, put the element which less than pivot to the left, and the element greater than pivot to the right. 
When you start the loop from the beginning and the end in the same time, but only move one~~ If beginning element greater than pivot element, exchange them. 

python:

```python:
def qsort(arr):
    if len(arr) <=1:
        return arr
    else:
        pivot = arr[0]
        return qsort([x for x in arr[1:] if x < pivot]) + [pivot] + qsort([x for x in arr[1:] if x >= pivot])
```

ruby:
```ruby
def quick_sort(array)
    return array if array.size<2
    left, right = array[1..-1].partition { |y| y <= array.first }
    quick_sort(left) + [array.first] + quick_sort(right)
end

arr = Array.new(100000)
arr = 100000.times.map{0 + Random.rand(100000)}
arr = quick_sort(arr)
puts arr
```
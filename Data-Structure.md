### For this page, I will introduce some basic data structure and code by python and ruby

# queue
First in First out

```python
class Queue:
    def __init__(self):
        self.items = []

# basic deque function

    def isEmpty(self):
        return self.items ==[]

    def enqueue(self, item):
        self.items.insert(0,item)  #always insert into the first

    def dequeue(self):
        return self.items.pop()

    def size(self):
        return len(self.items)

#operation

q=Queue()

q.enqueue(4)
q.enqueue('dog')
q.enqueue(True)
print(q.size())

print(q.dequeue())
print(q.dequeue())
print(q.dequeue())
```

ruby:
```ruby


```


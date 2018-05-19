
This is my first notebook. I'm going to make it print "Hello world!" You can actually find the notebook over at [the site repo](https://github.com/mikedorseyjr/mikedorseyjr.github.io/blob/master/stuff/An%20amusing%20first%20notebook.ipynb).



```python
print("Hello world")
```

    Hello world


# Holy smokes interactive computing is fun!

I can now even do a bunch of extra python interactively like define a node:



```python
class Node(object):

    def __init__(self, data=None, next_node=None):
        self.data = data
        self.next_node = next_node

    def get_data(self):
        return self.data

    def get_next(self):
        return self.next_node

    def set_next(self, new_next):
        self.next_node = new_next
```

And follow that up with a bunch of linked list operations like so:


```python
class LinkedList(object):

    def __init__(self, head=None):
        self.head = head

    def insert(self, data):
        new_node = Node(data)
        new_node.set_next(self.head)
        self.head = new_node

    def size(self):
        current = self.head
        count = 0
        while current:
            count += 1
            current = current.get_next()
        return count

    def search(self, data):
        current = self.head
        while current:
            if current.get_data() == data:
              return current
            else:
                current = current.get_next()
        raise ValueError("data no in list")

    def reverse(self):
        previous = None
        new_front = None
        current = self.head
        while current != None:
            new_front = current.get_next()
            current.set_next(previous)
            previous = current
            current = new_front
        self.head = previous

    def delete(self, data):
        previous = None
        current = self.head
        while current != None:
            temp_data = current.get_data()
            if temp_data == data:
                if previous == None:
                   self.head = current.get_next()
                else:
                    previous.set_next(current.get_next())
                    # should free current here
                break
            else:
                previous = current
                current = current.get_next()
        if current == None:
            raise ValueError("Value to delete wasn't in list")
            
    def printList(self):
        printer = self.head
        while printer != None:
            print(printer.get_data())
            printer = printer.get_next()

```

And I supposedly have a linked list class with a node.

And I'm supposed to be able to interactively test this so, let's do so with an initialization of:


```python
testList = LinkedList()
testList.insert("David")
testList.insert("Jacob")
testList.insert("Cat")
testList.insert("Dog")
```

And my list should have David, Jacob, Cat, and dog in it.


```python
testList.printList()
```

    Dog
    Cat
    Jacob
    David


Reversing it should give me those guys, backwards. Right?



```python
testList.reverse()
testList.printList()
```

    David
    Jacob
    Cat
    Dog


And if I get rid of the cat I can have some peace, and quiet, right?


```python
testList.delete("Cat")
testList.printList()
```

    David
    Jacob
    Dog


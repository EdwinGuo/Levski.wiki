http://www.dabeaz.com/coroutines/Coroutines.pdf

## ### Generators:

def countdown(n):
 print "Counting down from", n
 while n > 0:
 yield n
 n -= 1

x = countdown(10)
x.next();
x.next();
....



## ### Coroutiunes

def grep(pattern):
    print("Searching for", pattern)
    while True:
        line = (yield)
        if pattern in line:
            print(line)

search = grep('coroutine')
next(search)
# Output: Searching for coroutine
search.send("I love you")
search.send("Don't you love me?")
search.send("I love coroutines instead!")
# Output: I love coroutines instead!
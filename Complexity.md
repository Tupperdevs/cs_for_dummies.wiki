In CS we have to worry about how much stuff to do is gonna take, but:

- knowing how long an small input takes to process is not enough
- measuring all (or even just very big) input sizes is not practical

Because of that there are methods to predict _how long will an algorithm take in relation to the input size_.
[Big O notation](https://en.wikipedia.org/wiki/Big_O_notation) is a branch of math dedicated to expresing time complexity of functions. (Some fucntions have different average and wost cases)

# What do we count?
Usually the meaningful operation which has to be done *more times* for a *bigger input*. For example, in a sorting algorithm, the basic operition is _comparing two items_

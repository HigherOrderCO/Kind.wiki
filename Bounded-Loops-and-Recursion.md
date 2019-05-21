## Bounded Loops

Other than folds, Church-Encodings can also be used to implement bounded loops and recursion. Bounded-loops can be represented as such:

```javascript
def for: [numb] [init] [loop] [stop]
  dup init = init
  dup exec = (numb loop)
  dup stop = stop
  # (stop (exec init))

def main:
  let init = # 1
  let loop = # [x] {x * 2}
  let stop = # [x] &("2**10 is:", x)
  (for ~10 init loop stop)
```

To explain why this works, notice the `~10` above. This is a built-in syntax, which desugars to Church-Encoded Nat `10`. Note that it differs slightly from the encoding presented on the last section. For example, `~3` is not desugared to:

```javascript
[succ] [zero]
dup succ = succ
dup zero = zero
# (succ (succ (succ zero)))
```

Instead, it becomes:

```javascript
[succ]
dup succ = succ
# [zero] (succ (succ (succ zero)))
```

This is more flexible for non-important reasons (it allows `fold n succ` to return a `!(Nat -> Nat)` function instead of a `!Nat -> !Nat` function, with `!` being the type of a box). In any case, this encoding essentially allows us to repeatedly apply a function `n` times to a value. As such, by setting an "initial state" (`init`), a "step procedure" (`loop`) and something to do once the loop is done (`stop`), we're able to emulate bounded for-loops. The `for` function merely organizes those functions more aesthetically. 

## Bounded recursion

The same idea above can be used to implement bounded recursion. This program, for example, converts a Scott-Encoded Tree to a Church-Encoded Tree:

```javascript
def Node : [a] [b] [node] [leaf] (node a b)
def Leaf : [val] [node] [leaf] (leaf val)

def FNode: [a] [b] [node] [leaf]
  dup node = node
  dup leaf = leaf
  dup a    = (a #node #leaf)
  dup b    = (b #node #leaf)
  # (node a b)

def FLeaf: [val] [node] [leaf]
  dup node = node
  dup leaf = leaf
  dup val  = val
  # (leaf val)

def tree_fold: [size]
  let func = [go] [tree]
    let case_node = [a] [b] [go]
      get &(go, a) = (go a)
      get &(go, b) = (go b)
      &(go, (FNode a b))
    let case_leaf = [val] [go]
      &(go, (FLeaf val))
    (tree case_node case_leaf go)
  dup fold = (size #func)
  # [tree] (snd (fold [tree]&([x]x,tree) tree))

def main:
  let tree = (Node (Node (Leaf #1) (Leaf #2)) (Node (Leaf #3) (Leaf #4)))
  let size = ~7
  dup fold = (tree_fold size)
  # (fold tree)
```

Notice how `tree_fold` needed to know the size of the input tree (`7`). This is because the Church-Encoded Nat `7` is used to unroll `func` up to a depth of `7`, essentially emulating a recursive function with a bounded number of iterations. With this technique, arbitrary recursive functions can be defined, as long as you put a "gas limit" on how much work they can perform.
# Overall structure

modal aimed to be both a lua library that follows strudel syntax:

```lua
d1(every("<3 4>", "+ 7", note"[0 3 7]")
note"0 7":every(4, "+ 1"):d1()
```

and the **maxi** notation, discussed here: https://github.com/tidalcycles/strudel/discussions/96

```haskell
d1 $ every <3 4> (|+ note 7) note [0 4 7] 
```


# Syntax

## Literals

```lua
-- lua: strings mostly gets converted to pattern
d1(s"bd")
d2(note"0 .. 7":s"piano")
```

```haskell
-- modal: no quotes needed!
d1 $ s bd
d2 $ note [0 .. 7] |> s piano 
```


## Arithemtic

to be documented ...
working on this

```lua
note(1):every(2, "+ [3, 7]")
-- TODO: tidal operators, neccessary???
note(1):every(2, "+| [3, 7]")
```


## Mini-notation



### Structures


```haskell
-- () is just like lisp lists
(fast 2 bd)

-- [(,) (|), (.)] is fastcat / timecat / stack / randcat
[bd sd]
[bd sd, ~ cp]
[bd sd . cp!3]
[bd|sd|cp] -- idea: should be fasted length times to diff with <1|2|3>

-- <(|)> is slowcat / arrange
<bd sd>
<bd|sd|cp> -- equivalent to [bd|sd|cp] ... bit weird
<bd sd . cp!3> -- slowcat { {bd sd} , {cp, cp, cp}}

-- {(,)}%x is polymeter
{bd sd cp, hh}%5


-- should be able to combine these dynamically
[bd <sd cp>]
[(run 8)/8 3 5 2]
[(irand 8)/8 3 5 3]
```


### Modifiers

```haskell
-- these work outside structures
bd-2 
bd/2
bd?0.7
bd(3,8)
bd:2

-- these work inside all structures
[bd!3 sd]
<bd@3 sd>
<0 .. 3> -- eq to <0 1 2 3> actually more sensible than tidal/strudel?
[bd sd . sd] -- TODO
```


### ideas

1. dot method?
`lpf sine.range(200, 2000)`
2. literal lists that translates to lua table
`layer '((fast 2) rev) $ s [bd sd]`
or more tidal like
`layer (fast 2, rev) $ s [bd sd]` 


## Functions

In lua, most library functions support both strudel style method calling and tidal style function calling:

```lua
euclid(3, 8, 1, s"bd")

s"bd":euclid(3, 8, 1)
```


### Partial application


In modal, method calling does not make sense, also, currying the method calls make no sense as well.

In both case, the tidal style functions are -smartly curried* like in haskell, meaning you can do partial application easily like in Tidal

```lua
off(0.25, euclid(3,8,1), s"bd")
```

```haskell
off 0.25 (euclid 3 8 1) s bd
```

you can also pattern curried functions in higher order functions like `every`


```haskell
> every 4 [(+ 1), (fast 2)] 1 -- > compile lua: every(4, stack { function(x) return x + 1 end, function(x) return fast(2, x) end }, 1)
```


### Composing

```lua
-- OO-style method chaining
id = function(a)
   return a:fast(2):slow(2)
end

-- functional style piping
id = pipe(fast(2), slow(2))

```
**TODO**
```haskell
id = fast 2 . slow 2
```


## Embedding patterns


declare reusable patterns and sample names is especially easy in this environment

```haskell
-- declare literals
a = 1
['a 2 3]
-- declare patterns
ff = [bd!4]
['ff, ~ sd ~ sd]
-- declare functions
fast2 = (fast 2)
inc1 = (+ 1)
off 0.25 [fast2, inc1] 1 --- not working for now...
-- declare sample names, later should not be necessary with autoswap
bd = 808bd
['bd sd]
```

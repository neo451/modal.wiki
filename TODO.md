
There are many functions from tidal that have not landed yet.

## functionality
1. lib pats && auto sample name swap
```haskell
-- M.fonf = reify("bd sd bd sd") -- libaray patterns
> bd = 808bd
> fonf = 808bd sd 808 bd
```

2. sample.lua, fetch samples into dirt dir, read strudel.json, and do sample name swap

3. depend on a lua based sample editor like [ele](https://github.com/civboot/civlua/blob/main/cmd/ele/README.md) or [ple](https://github.com/philanc/ple/tree/master) and modify it to do block eval and edit in terminal.

## Internal

* trigJoin, ...

## Low priority or won't implement

* wedge
* flatpat
* <> operator (overlay/stack)
* steps
* stripe, slowstripe
* step / step'
* spread / spreadf / fastspread
* append: not implemented, as made redundant by cat append is redundant #89
* fastAppend: ditto with fastcat
* slowAppend: ditto with slowcat
* brak?

## Alteration

*  rangex
*  quantise
*  ply
*  stutter = echo
*  palindrome = every(2, rev)
*  trunc
*  linger
*  chunk, chunk'
*  shuffle
*  scramble
*  rot
*  spreadChoose / spreadr

## conditions

*  every' - what's this?
*  whenmod - strange, but people do use it..
*  sometimes, sometimesBy, someCycles, someCyclesBy
*  choose, chooseby, wchoose, wchooseby - wchooseBy named wchooseWith in strudel
*  struct
*  mask
*  sew
*  stitch
*  squeeze
*  euclid, euclidLegato
*  euclidInv, euclidFull
*  ifp - what's this?

## Time

*  hurry
*  compress: is this compressSpan?
*  within
*  rotL / rotR -- add as alias for early and late
*  jux
*  juxBy
*  swingBy / swing
*  ghost

## Harmony & Melody

* scale
  * do it properly, needs testing and more thought
  * want to do `scale dorain $ note [1 2 3] |> s piano` rather than inside note ...
* check out strudel impl:
  * scaleList
  * getScale
  * toScale
  * chordList
  * arpeggiate
  * arp

## Transitions

* anticipate / anticipateIn
* clutch / clutchIn
* histpan
* interpolate / interpolateIn
* jump / jumpIn / jumpIn' / jumpMod
* wait / waitT
* wash / washIn
* xfade / xfadeIn

## Sampling

*  chop
*  striate
*  striateBy
*  loopAt
*  segment
* discretise - old name for segment.. lets just stick with the new one
*  slice
*  splice

## Randomness

*  perlin / perlinWith
*  perlin2 / perlin2With

## Composition

have arrange now, these are low-priority

*  ur
*  seqP / seqPLoop

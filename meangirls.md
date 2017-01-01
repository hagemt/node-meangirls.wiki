# CRDTs (Convergent Replicated Data Types)

Are useful for understanding and implementing eventually-consistent (usually: distributed) systems.

Pure JS, inspired by the Ruby gem by aphyr: https://github.com/aphyr/meangirls (naming mostly consistent)

Two types of data-structures (Number-like and Set-like collections) are currently implemented:

# Counters (Number-like)

* GCounter (grow-only)
* PNCounter (positive-negative)

## Collections (Set-like)

* `GSet` (grow-only Set)
* `TwoPSet` (two-phase Set)

# Examples

## GSet

```
const meangirls = require('meangirls');
const GSet = meangirls.GSet; // grow-only

const one = new GSet([1]);
one.contains(0); // => false
one.contains(1); // => true

const two = new GSet().insert(2, 'two');

// contains three elements (g.size === 3):
const g = meangirls.merge(one, two).insert(3);
console.log(Array.from(g)); // => [1, 2, 3]
```
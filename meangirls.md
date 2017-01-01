# CRDTs (Convergent Replicated Data Types)

Are useful for understanding and implementing eventually-consistent (usually: distributed) systems.

Pure JS, inspired by the Ruby gem by aphyr: https://github.com/aphyr/meangirls

To install and use: `npm install meangirls && node --print "require('meangirls')"`

Two types of data-structures (Number-like and Set-like collections) are currently implemented:

## Counters (Number-like)

* `GCounter` (grow-only)
* `PNCounter` (positive-negative)

## Collections (Set-like)

* `GSet` (grow-only Set)
* `TwoPSet` (two-phase Set)

## Incomplete (Set-, arguably Map-like)

* `LWWESet` (last-write-wins element Set)
* `ORSet` (observed-removed Set)
* `MCSet` (max-change Set)

# Examples (v0.2)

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

console.log(GSet.toJSON(g)); // => { e: [1, 2, 3], type: 'g-set' }
GSet.fromJSON({ e: [1, 2, 3], type: 'g-set' }); // => new GSet(g)
```
# gren-collections

A generic package of collections / data-structures
for [Gren](https://gren-lang.org/).

## Tree

`Tree node` is a flat, ID-based tree. You can store any type as a
node. When you insert a value, the tree assigns it a unique `Int` ID
and gives it an empty children array. You then wire up parent–child
relationships by appending child IDs to a parent. This makes it easy
to build trees incrementally — insert nodes as you discover them,
connect them later.

Since everything is keyed by ID, lookups, updates, and removals are
straightforward. You can walk the tree depth-first from any starting
node, find a node's parent, list all descendants, or fold over every
node in the tree.

## Tree.SingleRootTree

`SingleRootTree node` is a thin wrapper around `Tree` that helps you
when you want to have one root node, and be able to append to it without
having to record the node ID yourself. You create it with a root value,
and the root can never be removed. It exposes the same functionality as
`Tree`, plus convenience functions for appending children to the root
or replacing its children entirely.

Use `Tree` when you need a general-purpose forest (zero or more
roots). Use `SingleRootTree` when your data naturally has a single entry
point and you want a slightly-more convenient API.

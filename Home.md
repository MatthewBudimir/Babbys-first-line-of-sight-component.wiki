# Welcome to the Babby's first line of sight component wiki!

## Why does this exist
As the title suggests this is Babby's first attempt to create a module which solves a problem in unity

## Use case
The Visibility Manager is a component that when given a set of geometry, generates a set of triangles which are later used for queries to determine whether visibility is possible or not.

For most applications users will be better off using Raycast to quickly determine line of sight, however Visibility Manager can offer a vast improvement in performance if the following conditions are met:

1. Line of sight can be defined from a top down perspective (height is not a factor, all obstacles are infinitely tall)
2. The observer's location relative to their environment is static.
3. There are so many objects that need to have their line of sight tested that ray casting every frame is no longer feasible.

In these scenarios it is possible to repeatedly fall back on the pre-calculated values and exploit the fast calculation provided by Visibility Manager's lookup system.






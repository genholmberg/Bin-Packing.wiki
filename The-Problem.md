The One Dimensional Minimum BPP seeks to fit varying weighted (size) items into bins which are fixed in capacity so as to minimize the number of bins used. The problem assumes there is no item with a weight greater than the bin capacity.

In a mathematical sense, there is a finite set of items (I), the number of items in the set I is a positive integer and the size/weight of the items are also positive integers that cannot exceed the capacity of the bin. All bins have the same maximum capacity C, also a positive integer. The goal is to partition the set I into a minimum number of disjoint sets with each new subset having a total weight as close to capacity C as possible (Garey and Johnson, 1979).

A small example is below.
A = {10, 8, 6, 5, 3, 1}
Capacity = 10
Bin 1 = {10}
Bin 2 = {8, 1}
Bin 3 = {6, 3}
Bin 4 = {5}

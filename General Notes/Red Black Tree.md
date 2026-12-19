It is a binary tree of sorts, so it must follow the binary tree rules where everything on the right side is always bigger than the node, and everything on the left side is always smaller.

A red black tree consists of red and black nodes, the leaf nodes, the which are called nils, are black by default:

![[Pasted image 20261127185025.png]]

## Properties
1. Each node is either Red or Balck
2. The root is always Black
3. Every leaf (nil) is Black
4. If a node is Red, both children must be Black
5. Every path from a node to its descendant nil nodes must have the same numbder of black nodes.

## Left Rotation:

![[Pasted image 20261127185757.png]]


## Right Rotation:
![[Pasted image 20261127185900.png]]


# Insertion
## Case: Empty tree 
Insert as black

## Case: Black parent
insert as Red

## Case: Parent is Red, needing adjustment
### If the parent of the inserted node is the left child of the grandparent
#### If the uncle (the sibling of the parent) is Red:
- Recolor both the parent and the uncle to Black
- Recolor the grandparent to Red
- Move upward to the grandparent and continue
#### If the uncle is Black:
##### If the inserted node is the right child of the parent:
- Perform a left rotation to correct the tree shape
- Recolor the parent to Black and the grandparent to Red
- Perform a right rotation on the grandparent to restore balance
##### If the inserted node is the left child of the parent:
- Recolor the parent to Black 
- Recolor the grandparent to Red
- Perform a right rotation on the grandparent
### If the parent of the inserted node is the right child of the grandparent
#### If the uncle is Red:
- Recolor both the parent and the uncle to Black
- Recolor the grandparent to Red
- Move upward to the grandparent and continue
#### If the uncle is Black:what about the the error label? and
##### If the inserted node is the left child of the parent
- Perform a right rotation to correct the tree shape
- Recolor the parent to Black and the grandparent to red
- Perform a left rotation on the grandparent to restore balance


## Finally: Ensure that the root is always Black

# Deletion
## If the node replacing the deleted node is Black
### If the replacing node is the left child of its parent
#### If the sibling is Red
- Recolor the sibling to Black
- Recolor the parent to Red
- Perform a left rotation
#### If the sibling and its children are Black
- Recolor the sibling to Red
- Move up the tree
#### If the sibling and its right child are Black, and the left child is Red
- Recolor the sibling to Red
- Recolor the left child to Black
- Perform a right rotation
#### If the sibling and its left child are Black, and the right child is Red
- Recolor the sibling to the color of the parent
- Recolor the parent to Black
- Recolor the right child to Black
- Perform a left rotation
### If the replacing node is the right child of its parent
#### If the sibling is Red
- Recolor the sibling to Black
- Recolor the parent to Red
- Perform a right rotation
#### If the sibling and its children are Black
- Recolor the sibling to Red
- Move up the tree
#### If the sibling and the right child are Black, and the left child is Red
- Recolor the sibling to the color of the parent
- Recolor the parent to Black
- Recolor the left child to Black
- Perform a right rotation
#### If the sibling and the left child are Black, and the right child is Red
- Recolor the sibling to Red
- Recolor the right child to Black
- Perform a left rotation
## Ensure that the replacing node is always set to Black

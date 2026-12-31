# Linked List in Go

A small data-structures exercise implementing a singly linked list of integers in Go. It is meant for reading and practicing pointer manipulation, not as a production collection library.

## Operations

- Insert at the head or tail and traverse the list.
- Practice insertion and deletion at an index.
- Reverse the list in place by changing node pointers.
- Print the list to visualize the result.

## Quick start

Requires Go 1.22.3 or a compatible newer release.

```bash
git clone https://github.com/oldvibe/linkedlist.git
cd linkedlist
go run .
```

The demonstration in `main()` runs a sequence of insertions, deletions and a reversal, printing the list after each operation.

## Code structure

| File | Purpose |
| --- | --- |
| [`linkedlist.go`](linkedlist.go) | Node/list types, operations, and demonstration entry point |
| [`go.mod`](go.mod) | Go module declaration |

## Learning notes

Head insertion and pointer reversal illustrate constant-space linked-list operations; traversal and tail operations may visit multiple nodes. The exercise does not yet guard every empty-list, single-node or invalid-index case, so treat it as a learning example. No automated tests are included.

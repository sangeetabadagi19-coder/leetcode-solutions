# Reverse Linked List

**LeetCode Link:** https://leetcode.com/problems/reverse-linked-list/

## Problem
Reverse a singly linked list and return the reversed list.

## Approach
1. Use three pointers: `prev`, `current`, and `next`.
2. Store the next node.
3. Reverse the current node's link.
4. Move the pointers forward.
5. Return `prev` as the new head.

## Time Complexity
O(n) – We visit every node once.

## Space Complexity
O(1) – We use only three pointers.

## Test Cases
- Input: 1 → 2 → 3
- Output: 3 → 2 → 1
- Input: Empty list
- Output: Empty list
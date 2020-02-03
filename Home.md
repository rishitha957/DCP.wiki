# LeetCode Problems

## 1 - Find Common Characters
Given an array A of strings made only from lowercase letters, return a list of all characters that show up in all strings within the list (including duplicates).  For example, if a character occurs 3 times in all strings but not 4 times, you need to include that character three times in the final answer.
### Approach
Compute the frequency of each character and store it in frequency array. Now check for frequency of each character in each string and append it to common characters vector.

## 2 - Two Sum
Given an array of integers, return indices of the two numbers such that they add up to a specific target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
### Approach
push the current element into the set, now when a new element is seen, check for target - integer in set, if present, return both.

## 3 - Add Two Numbers
You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order and each of their nodes contain a single digit. Add the two numbers and return them as a linked list. You may assume the two numbers do not contain any leading zero, except the number 0 itself.
### Approach
Just traverse through the linked list and calculate the sum and carry for each node, and place the value in a new linked list, return it.

## 4 - Longest Substring Without Repeating
Given a string, find the length of the longest substring without repeating characters. [Input: "abcabcbb";
Output: 3; Explanation: The answer is "abc", with a length of 3]
### Approach
Sliding window approach: We use Set to store the characters in the current window [i, j). Then we slide the index j to the right. If it is not in the HashSet, we slide j further. Doing so until s[j] is already in the HashSet. At this point, we found the maximum size of substrings without duplicate characters start with index i. If we do this for all i, we get our answer.

## 5 - Container With Most Water
Given n non-negative integers a1, a2, ..., an, where each represents a point at coordinate (i, ai). n vertical lines are drawn such that the two endpoints of line i is at (i, ai) and (i, 0). Find two lines, which together with x-axis forms a container, such that the container contains the most water.
### Approach
Consider two pointers, one at the start and one at the end, now calculate the area, now change the pointer of smaller wall. 
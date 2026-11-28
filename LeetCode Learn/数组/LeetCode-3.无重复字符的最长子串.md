---
aliases:
  - LeetCode-3
tags:
  - 字符串
  - 滑动窗口
  - 快慢指针
  - 双指针
difficulty: 2
日期: 2026-11-04
---
# 题目
## 描述
[LeetCode-3. 无重复字符的最长子串](https://leetcode.cn/problems/longest-substring-without-repeating-characters/description/)

给定一个字符串 `s` ，请你找出其中不含有重复字符的 **最长 子串** 的长度。
子字符串

*子字符串 是字符串中 **连续** 的 **非空** 字符序列。*

## 示例

**示例 1：**
	**输入:**  `s = "abcabcbb"`
	**输出:**  `3`
	**解释:** `因为无重复字符的最长子串是 `"abc"`，所以其长度为 3。注意 "bca" 和 "cab" 也是正确答案。`

**示例 2：**
	**输入:**  `s = "bbbbb"`
	**输出:** `1`
	**解释:** `因为无重复字符的最长子串是 `"b"`，所以其长度为 1。`

**示例 3：**
	**输入:** `s = "pwwkew"`
	**输出:** `3`
	**解释:** `因为无重复字符的最长子串是 `"wke"`，所以其长度为 3。请注意，你的答案必须是 **子串** 的长度，`"pwke"` 是一个_子序列，_不是子串。`

```Python
class Solution:  
    def lengthOfLongestSubstring(self, s: str) -> int:
```

# 代码
## 题解
滑动窗口：不满足条件时，快指针探路；满足条件时，慢指针移动
```Python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        low=0
        fast=0
        count=0
        my_set=set()
        while fast<len(s):
            if s[fast] in my_set:
                my_set.remove(s[low])
                low += 1
            else:
                my_set.add(s[fast])
                fast += 1
                count = max(count, len(my_set))
        return count
```

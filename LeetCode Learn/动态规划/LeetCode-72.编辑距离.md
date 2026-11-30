---
aliases:
  - LeetCode-72
tags:
  - 动态规划
difficulty: 2
日期: 2026-11-30
---
# 题目
## 描述
[LeetCode-72.编辑距离](https://leetcode.cn/problems/edit-distance/)
~~hard变middle~~

给你两个单词 `word1` 和 `word2`， _请返回将 `word1` 转换成 `word2` 所使用的最少操作数_  。

你可以对一个单词进行如下三种操作：

- 插入一个字符
- 删除一个字符
- 替换一个字符

## 示例

**示例 1：**
	**输入：** `word1 = "horse", word2 = "ros"`
	**输出：** `3`
	**解释：**
	horse -> rorse (将 'h' 替换为 'r')
	rorse -> rose (删除 'r')
	rose -> ros (删除 'e')

**示例 2：**
	**输入：** `word1 = "intention", word2 = "execution"`
	**输出：** `5`
	**解释：**
	intention -> inention (删除 't')
	inention -> enention (将 'i' 替换为 'e')
	enention -> exention (将 'n' 替换为 'x')
	exention -> exection (将 'n' 替换为 'c')
	exection -> execution (插入 'u')

```Python
class Solution:  
    def minDistance(self, word1: str, word2: str) -> int:
```

# 代码
## 题解

```Python

```

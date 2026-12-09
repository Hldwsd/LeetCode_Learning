---
aliases:
  - LeetCode-131
tags:
  - 回溯
  - 字符串
difficulty: 2
日期: 2026-11-19
---
# 题目
## 描述
[LeetCode-131.分割回文串](https://leetcode.cn/problems/palindrome-partitioning/description/)

给你一个字符串 `s`，请你将 `s` 分割成一些 子串，使每个子串都是 **回文串** 。返回 `s` 所有可能的分割方案。

## 示例

**示例 1：**
	**输入：** `s = "aab"`
	**输出：** `[["a","a","b"],["aa","b"]]`

**示例 2：**
	**输入：** `s = "a"`
	**输出：** `[["a"]]`

```Python
class Solution:  
    def partition(self, s: str) -> list[list[str]]:
```

# 代码
## 题解一
**回溯(多叉树)**：
	每轮决定选择几个字母
	以 `[a,a,b]` 为例：
	第一层：                               `[]`
	第二层：           `[a]        [aa]       [aab]X`
	第三层：    `[a,a] [a,ab]X  [aa,b]V`
	第四层：  `[a,a,b]V`

```mermaid
flowchart TD
	A["[ ]"] --> B["[a]"]
	A["[ ]"] --> C["[aa]"]
	A["[ ]"] --> C["[aa]"]

```

```Python
class Solution:  
    def partition(self, s: str) -> list[list[str]]:  
        res = []  
        path = []
        # 判断 是否是回文 函数
        def is_palindrome(left, right):  
            while left < right:  
                if s[left] != s[right]:  
                    return False  
                left+=1  
                right-=1  
            return True  
        def backtrack(start_index):  
            if start_index >= len(s):
                res.append(path[:])  
                return  
            for i in range(start_index, len(s)):
	            # 是回文 则添加进列表
                if is_palindrome(start_index, i):  
                    path.append(s[start_index : i + 1])
                    backtrack(i + 1)  
                    path.pop()  
        backtrack(0)  
        return res
```

## 题解二
选择法(二叉树)：
	是否选择 添加当前字符 或 输出添加到 `res`
```Python
class Solution:  
    def partition(self, s: str) -> list[list[str]]:  
        res = []  
        path = []
        # start_index:开始索引, i:往后寻找
        def backtrack(start_index, i):  
            if start_index == len(s):  
                res.append(path.copy())  
                return  
            if i == len(s):  
                return  
            backtrack(start_index, i + 1)  
            cur_str = s[start_index : i + 1]  
            if cur_str==cur_str[::-1]:  
                path.append(cur_str)  
                backtrack(i + 1, i + 1)  
                path.pop()  
        backtrack(0, 0)  
        return res
```

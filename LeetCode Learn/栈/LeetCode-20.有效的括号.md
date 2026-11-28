---
aliases:
  - LeetCode-20
tags:
  - 栈
  - 字符串
difficulty: 1
日期: 2026-11-10
---
# 题目
## 描述
[LeetCode-20. 有效的括号](https://leetcode.cn/problems/valid-parentheses/description/)

给定一个只包括 `'('`，`')'`，`'{'`，`'}'`，`'['`，`']'` 的字符串 `s` ，判断字符串是否有效。

有效字符串需满足：

1. 左括号必须用相同类型的右括号闭合。
2. 左括号必须以正确的顺序闭合。
3. 每个右括号都有一个对应的相同类型的左括号。

## 示例

**示例 1：**
	**输入：** `s = "()"`
	**输出：** `true`

**示例 2：**
	**输入：** `s = "()[]{}"`
	**输出：** `true`

**示例 3：**
	**输入：** `s = "(]"`
	**输出：** `false`

```Python
class Solution:  
    def isValid(self, s: str) -> bool:
```

# 代码
## 题解
```Python
class Solution:  
    def isValid(self, s: str) -> bool:  
        stack=[]  
        my_dict={"[":"]","{":"}","(":")"}  
        for cur in range(len(s)):  
            if s[cur] in my_dict:  
                stack.append(s[cur])  
            else:  
                if not stack or my_dict[stack.pop()]!=s[cur]:  
                    return False  
            cur+=1  
        return not stack
```
- 注意非空判断 `if not stack or my_dict[stack.pop()]!=s[cur]:`
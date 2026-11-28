---
aliases:
  - LeetCode-394
tags:
  - 栈
  - 字符串
difficulty: 2
日期: 2026-11-12
---
# 题目
## 描述
[LeetCode-394.字符串解码](https://leetcode.cn/problems/decode-string/)

给定一个经过编码的字符串，返回它解码后的字符串。

编码规则为: `k[encoded_string]`，表示其中方括号内部的 `encoded_string` 正好重复 `k` 次。注意 `k` 保证为正整数。

你可以认为输入字符串总是有效的；输入字符串中没有额外的空格，且输入的方括号总是符合格式要求的。

此外，你可以认为原始数据不包含数字，所有的数字只表示重复的次数 `k` ，例如不会出现像 `3a` 或 `2[4]` 的输入。

测试用例保证输出的长度不会超过 `105`。

## 示例

**示例 1：**
	**输入：** `s = "3[a]2[bc]"`
	**输出：** `"aaabcbc"`

**示例 2：**
	**输入：** `s = "3[a2[c]]"`
	**输出：** `"accaccacc"`

**示例 3：**
		**输入：** `s = "2[abc]3[cd]ef"`
	**输出：** `"abcabccdcdcdef"`

```Python
class Solution:  
    def decodeString(self, s: str) -> str:
```

# 代码
## 题解
利用栈：
```Python
class Solution:  
    def decodeString(self, s: str) -> str:  
        stack = []  
        num = 0  
        for i in range(len(s)):  
            # 为数字  
            if s[i].isdigit():  
                num = num * 10 + int(s[i])  
            # 为 [            
            elif s[i]=="[":  
                stack.append(num)  
                num = 0  
                stack.append("[")  
            # 为 ]            
            elif s[i]=="]":  
                pre_s=""  
                # 重复弹出 字母 并合并  
                while stack[-1]!="[":  
                    pre_s = stack.pop() + pre_s  
                # 弹出 [                
                stack.pop()  
                # 弹出 数字  
                pre_num = stack.pop()  
                stack.append(pre_num*pre_s)  
            # 为 字母  
            else:  
                stack.append(s[i])  
        return "".join(stack)
```

- `pre_s = stack.pop() + pre_s` ：字符串使用 `+` 拼接可能耗时，可添加进新列表，反向排序再取出，使用 `join` 拼接
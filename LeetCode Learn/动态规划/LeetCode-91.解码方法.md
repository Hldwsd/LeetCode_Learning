---
aliases:
  - LeetCode-91
tags:
  - 动态规划
difficulty: 2
日期: 2026-11-27
---
# 题目
## 描述
[LeetCode-91.解码方法](https://leetcode.cn/problems/decode-ways/)

一条包含字母 `A-Z` 的消息通过以下映射进行了 **编码** ：

`"1" -> 'A'   "2" -> 'B'   ...   "25" -> 'Y'   "26" -> 'Z'`

然而，在 **解码** 已编码的消息时，你意识到有许多不同的方式来解码，因为有些编码被包含在其它编码当中（`"2"` 和 `"5"` 与 `"25"`）。

例如，`"11106"` 可以映射为：

- `"AAJF"` ，将消息分组为 `(1, 1, 10, 6)`
- `"KJF"` ，将消息分组为 `(11, 10, 6)`
- 消息不能分组为  `(1, 11, 06)` ，因为 `"06"` 不是一个合法编码（只有 "6" 是合法的）。

注意，可能存在无法解码的字符串。

给你一个只含数字的 **非空** 字符串 `s` ，请计算并返回 **解码** 方法的 **总数** 。如果没有合法的方式解码整个字符串，返回 `0`。

题目数据保证答案肯定是一个 **32 位** 的整数。

## 示例

**示例 1：**
	**输入：** `s = "12"`
	**输出：** `2`
	**解释：** `它可以解码为 "AB"（1 2）或者 "L"（12）。`

**示例 2：**
	**输入：** `s = "226"`
	**输出：** `3`
	**解释：** `它可以解码为 "BZ" (2 26), "VF" (22 6), 或者 "BBF" (2 2 6) 。`

**示例 3：**
	**输入：** `s = "06"`
	**输出：** `0`
	**解释：** `"06" 无法映射到 "F" ，因为存在前导零（"6" 和 "06" 并不等价）。`

```Python
class Solution:  
    def numDecodings(self, s: str) -> int:
```

# 代码
## 题解
### 朴素递归:
f(i)：解码字符串前缀 `s[0..i]` 的方案数，其中 `i` 是**最后一个字符的下标**。

Python 字符串下标从 `0` 开始。若字符串长度为 `n`，最后一个字符的下标是：`i-1`
求末尾故返回：`f(len(s) - 1)`
```Python
from functools import cache  
class Solution:  
    def numDecodings(self, s: str) -> int:  
        VALID = {str(x) for x in range(10, 27)}  # {"10","11", ... ,"26"}  
        @cache  
        def f(i):  # 字符串s 0~i 范围的解码方法个数
	        # 一个数字时 补-1条件
            if i == -1:
                return 1
            # 第0位数字
            if i == 0:
	            # 第0位不为0
                if s[0] != "0":
                    return 1
                else:  
                    return 0  
            # 解码一个字符的情况
            if s[i] != "0":
                one = f(i - 1)  
            else:  
                one = 0  
            # 解码两个字符的情况  
            if s[i - 1:i + 1] in VALID:  
                two = f(i - 2)  
            else:  
                two = 0  
            # 当前 i 解码方法个数
            return one + two
        return f(len(s) - 1)
```

###  递推公式:
```Math
f(x) = (f(i-1) if s[i]!="0" else 0) + (f(i-2) if s[i-1:i+1] in VALID else 0)
```

### dp动态规划:
简化：
```Python
class Solution:  
    def numDecodings(self, s: str) -> int:  
        n = len(s)  
        dp = [0 for i in range(n)]  
        # 索引-1 用 n 位置代替  
        dp[-1] = 1  
        if s[0] != "0":  
            dp[0] = 1  
        else:  
            dp[0] = 0  
        for i in range(1,n):  
            dp[i] = (dp[i-1] if s[i]!="0" else 0) + (dp[i-2] if "10" <= s[i-1:i+1] <= "26" else 0)  
        return dp[n-1]
```

按照朴素递归修改：
```Python
class Solution:  
    def numDecodings(self, s: str) -> int:  
        dp = [_ for _ in range(len(s)+1)]  
        dp[-1] = 1  
        if s[0]=='0':  
            return 0  
        else:  
            dp[0] = 1  
        for x in range(1,len(s)):  
            if s[x] != '0':  
                one = dp[x-1]  
            else:  
                one = 0  
            if '10' <= s[x-1:x+1] <= '26':  
                two = dp[x-2]  
            else:  
                two = 0  
            dp[x] = one + two  
        return dp[-2]
```
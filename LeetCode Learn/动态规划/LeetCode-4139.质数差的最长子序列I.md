---
aliases:
  - LeetCode-4139
tags:
  - 动态规划
difficulty: 1
日期: 2026-12-13
---
# 题目
## 描述
[LeetCode-4139.质数差的最长子序列I](https://leetcode.cn/problems/longest-subsequence-with-prime-differences-i/description/)

给你一个整数数组 `nums`。

如果 `nums` 的一个 **子序列** 中每一对 **相邻** 元素在原数组中的 **下标** 差值都是一个 **质数** ，那么称它是一个好子数组。

换句话说，如果一个子序列是 `[nums[i1], nums[i2], ..., nums[ik]]`，其中 `i1 < i2 < ... < ik`，那么对于每个 `2 <= j <= k`，`ij - ij-1` 必须是质数。

仅包含单个元素的子序列总是被认为是好子序列。

返回 `nums` 的 **最长好子序列** 的长度。

**注意：**

- **子序列** 是指从另一个数组中删除一些或不删除元素，且不改变其余元素顺序而衍生出来的数组。
- **质数** 是指大于 1 的自然数，且只有 1 和它自身两个因数。

## 示例

**示例 1：**
	**输入：** nums = [5,20,11]
	**输出：** 2
**解释：**
- `nums` 的最长好子序列之一是 `[5, 11]`。
- 选中的元素下标分别为 0 和 2。
- 它们的下标差值为 `2 - 0 = 2`，这是一个质数。
- 因此，答案为 2。

**示例 2：**
	**输入：** nums = [12,5,10,13,15,6]
	**输出：** 3
**解释：**
- `nums` 的最长好子序列之一是 `[12, 13, 6]`。
- 选中的元素下标分别为 0、3 和 5。
- 相邻元素之间的下标差值分别为 `3 - 0 = 3` 和 `5 - 3 = 2`，两者均为质数。
- 因此，答案为 3。

```Python
class Solution:
    def longestGoodSubsequence(self, nums: list[int]) -> int:
```

# 代码
## 题解

### 朴素递归:
题目只关心：子序列中相邻两个元素在**原数组中的下标差**是不是质数
	故: ==设 `dfs(i)`: 以 `nums[i]` 结尾的最长好子序列长度==
那么对于 `i`，可以枚举它前面的位置 `j`：
- 如果 `i - j` 是质数，说明可以把以 `j` 结尾的 *好子序列* 接上 `nums[i]`；
- 此时候选长度为 `dfs(j) + 1`；
- 如果没有任何合法的 `j`，那就只能选 `nums[i]` 自己，长度为 1。

故: `dfs(i) = max(1, dfs(j) + 1)`

```Python
from functools import cache  
class Solution:  
    def longestGoodSubsequence(self, nums: list[int]) -> int:  
        def is_prime(x):  
            if x < 2:  
                return False  
            if x == 2:  
                return True  
            if x % 2 == 0:  
                return False  
            i = 3  
            while i * i <= x:  
                if x % i == 0:  
                    return False  
                i += 2  
            return True  
        @cache
        def dfs(i): #  以nums[i]结尾的最长好子序列长度
	        # base case可不写, 下句的res = 1可包括
            # if i == 0:
			#     return 1
			res = 1 # 仅包含单个元素的子序列总是被认为是好子序列
			# 枚举i前面的位置j
            for j in range(i):
                if is_prime(i - j):
	                # 若差是质数, 以nums[j]结尾的最长长度 与当前的 1 取最大值
                    res = max(dfs(j)+1, 1)  
            return res
        # 遍历得出nums[0~n-1]结尾的最长子序列, 取最大值
        return max(dfs(i) for i in range(len(nums)))
```

### dp动态规划:

```Python
class Solution:  
    def longestGoodSubsequence(self, nums: list[int]) -> int:  
        def is_prime(x):  
            if x < 2:  
                return False  
            if x == 2:  
                return True  
            if x % 2 == 0:  
                return False  
            i = 3  
            while i * i <= x:  
                if x % i == 0:  
                    return False  
                i += 2  
            return True  
        n = len(nums)  
        dp = [1]*n
        # dp初始化时, 索引为0已经是1, i直接从1开始
        for i in range(1, n):  
            for j in range(i):
                if is_prime(i - j):  
                    dp[i] = max(dp[j]+1, 1)  
        return max(dp)
```
本题不可用使用 滚动数组 优化
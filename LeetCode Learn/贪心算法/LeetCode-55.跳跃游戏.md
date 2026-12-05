---
aliases:
  - LeetCode-55
tags:
  - 动态规划
  - 贪心算法
difficulty: 2
日期: 2026-12-05
---
# 题目
## 描述
[LeetCode-55.跳跃游戏](https://leetcode.cn/problems/jump-game/)

给你一个非负整数数组 `nums` ，你最初位于数组的 **第一个下标** 。数组中的每个元素代表你在该位置可以跳跃的最大长度。

判断你是否能够到达最后一个下标，如果可以，返回 `true` ；否则，返回 `false` 。

## 示例

**示例 1：**
	**输入：** `nums = [2,3,1,1,4]`
	**输出：** `true`
	**解释：** `可以先跳 1 步，从下标 0 到达下标 1, 然后再从下标 1 跳 3 步到达最后一个下标。`

**示例 2：**
	**输入：** `nums = [3,2,1,0,4]`
	**输出：** `false`
	**解释：** `无论怎样，总会到达下标为 3 的位置。但该下标的最大跳跃长度是 0 ， 所以永远不可能到达最后一个下标。`

```Python
class Solution:  
    def canJump(self, nums: list[int]) -> bool:
```

# 代码
## 题解一
**动态规划**
### 朴素递归:

```Python
from functools import cache  
class Solution:  
    def canJump(self, nums: list[int]) -> bool:  
        @cache  
        def f(i):   # 是否能到第i位  
            # base case  
            if i == 0:  
                return True  
            # 前i个位置都可能跳到i, 遍历前面位置  
            for j in range(i):  
                # 第j位可走的最大步 > 距离 && 可以走到第j位  
                if nums[j] >= i-j and f(j):  
                    return True  
            return False        return f(len(nums)-1)
```

### dp动态规划:
普通改写会超时
```Python
class Solution:  
    def canJump(self, nums: list[int]) -> bool:  
        n = len(nums)  
        dp = [False] * n  
        dp[0] = True
        # 会重复遍历i前的列表 导致超时
        for i in range(1,n):  
            for j in range(i):  
                if nums[j] >= i-j and dp[j]:  
                    dp[i] = True  
        return dp[-1]
```

更改：使用 `max_reach` 存储 前 i 位能到达的最远位置
```Python
class Solution:  
    def canJump(self, nums: list[int]) -> bool:  
        n = len(nums)  
        dp = [False] * n  
        dp[0] = True  
        max_reach = nums[0]  
        for i in range(1,n):  
            dp[i] = max_reach>=i
            # 当前位置可到达 才更新max_reach  
            if dp[i]:
                max_reach = max(max_reach, i+nums[i])  
        return dp[-1]
```

## 题解二
**贪心算法**
	维护最远可达位置 `max_reach`
```Python
class Solution:  
    def canJump(self, nums: list[int]) -> bool:  
        n = len(nums)  
        max_reach = nums[0]  
        # 遍历  
        for i in range(1,n):  
            # 最远到达>=当前位置  
            if i <= max_reach:  
                # 更新max_reach, 防max_reach前有更大的数  
                max_reach = max(max_reach, nums[i]+i)   # nums[i]+i: 把相对坐标转化 索引0为起点 的位置  
            # 最远到达<当前位置: 当前位置不可达  
            else:  
                return False  
        return True
```
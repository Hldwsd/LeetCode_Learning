---
aliases:
  - LeetCode-198
tags:
  - 动态规划
difficulty: 2
日期: 2026-11-26
---
# 题目
## 描述
[LeetCode-198.打家劫舍](https://leetcode.cn/problems/house-robber/description/)

你是一个专业的小偷，计划偷窃沿街的房屋。每间房内都藏有一定的现金，影响你偷窃的唯一制约因素就是相邻的房屋装有相互连通的防盗系统，**如果两间相邻的房屋在同一晚上被小偷闯入，系统会自动报警**。

给定一个代表每个房屋存放金额的非负整数数组，计算你 **不触动警报装置的情况下** ，一夜之内能够偷窃到的最高金额。

## 示例

**示例 1：**
	**输入：** `[1,2,3,1]`
	**输出：** `4`
	**解释：** `偷窃 1 号房屋 (金额 = 1) ，然后偷窃 3 号房屋 (金额 = 3)。`
	     `偷窃到的最高金额 = 1 + 3 = 4 。`

**示例 2：**
	**输入：** `[2,7,9,3,1]`
	**输出：** `12`
	**解释：** `偷窃 1 号房屋 (金额 = 2), 偷窃 3 号房屋 (金额 = 9)，接着偷窃 5 号房屋 (金额 = 1)。`
	     `偷窃到的最高金额 = 2 + 9 + 1 = 12 。`

```Python
class Solution:  
    def rob(self, nums: List[int]) -> int:
```

# 代码
## **动态规划类解题思路:**
### 一、先写 朴素递归:
1. **状态定义**：根据题目，设 返回值 为 当前到最后 的钱：
	1. 问什么定义什么
	2. 要定义一个范围
```Python
from functools import cache  
class Solution:  
    def rob(self, nums: list[int]) -> int:  
        # 从 i 到 最后 的钱(max_money)  
        @ cache  
        def f(i): 
	        # base case 
            if i >= len(nums):  
                return 0  
            # 偷  
            steal = f(i + 2) + nums[i]  
            # 不偷  
            skip = f(i + 1)  
            return max(steal, skip)  
        return f(0)
```

### 二、写出 递推公式:
根据递归:
```Python
steal = f(i + 2) + nums[i]  
skip = f(i + 1)  
return max(steal, skip)
```

**推出递推公式:**
```Math
f(i) = max( f(i + 2) + nums[i], f(i + 1) )
```

### 三、写出 dp动态规划
本题是从后往前递推，故 从后往前 遍历 填dp数组
```Python
class Solution:  
    def rob(self, nums: list[int]) -> int:  
        n = len(nums)  
        dp = [0]*(n + 2)  
        for i in range(n - 1, -1, -1):  
            dp[i] = max(dp[i + 2] + nums[i], dp[i + 1])  
        return dp[0]
```
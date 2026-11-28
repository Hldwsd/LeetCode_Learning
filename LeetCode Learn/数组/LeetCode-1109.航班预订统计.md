---
aliases:
  - LeetCode-1109
tags:
  - 数组
  - 差分数组
difficulty: 2
日期: 2026-11-07
---
# 题目
## 描述
[LeetCode-1109. 航班预订统计](https://leetcode.cn/problems/corporate-flight-bookings/)

这里有 `n` 个航班，它们分别从 `1` 到 `n` 进行编号。

有一份航班预订表 `bookings` ，表中第 `i` 条预订记录 `bookings[i] = [firsti, lasti, seatsi]` 意味着在从 `firsti` 到 `lasti` （**包含** `firsti` 和 `lasti` ）的 **每个航班** 上预订了 `seatsi` 个座位。

请你返回一个长度为 `n` 的数组 `answer`，里面的元素是每个航班预定的座位总数。
## 示例

**示例 1：**
	**输入：**` bookings = [[1,2,10],[2,3,20],[2,5,25]], n = 5`
	**输出：** `[10,55,45,25,25]`
	**解释：**
	`航班编号        1   2   3   4   5`
	`预订记录 1 ：   10  10`
	`预订记录 2 ：       20  20`
	`预订记录 3 ：       25  25  25  25`
	`总座位数：      10  55  45  25  25`
	`因此，answer = [10,55,45,25,25]`

**示例 2：**
	**输入：** `bookings = [[1,2,10],[2,2,15]], n = 2`
	**输出：** `[10,25]`
	**解释：**
	`航班编号        1   2`
	`预订记录 1 ：   10  10`
	`预订记录 2 ：       15`
	`总座位数：      10  25`
	`因此，answer = [10,25]`

```Python
class Solution:  
    def corpFlightBookings(self, bookings: list[list[int]], n: int) -> list[int]:
```

# 代码
## 题解
使用差分数组：
	为方便理解，使用 **上下公交车** 为例
```Python
class Solution:  
    def corpFlightBookings(self, bookings: list[list[int]], n: int) -> list[int]: 
        # 创建差分数组：记录每站 上下车人数
        diff=[0]*(n+1)  
        for first,last,seats in bookings:  
            diff[first-1]+=seats  
            diff[last]-=seats  
        # 创建记录数组：记录 算出的每站人数
        answer=[0]*n  
        for i in range(n):  
            answer[i]=answer[i-1]+diff[i]
        return answer
```
1. 创建**差分数组**：
	==长度要为 `n+1`== —— 数组索引最后都会清零 —— (底站全部下车)
2. 创建记录数组：
	 题目要求返回的 `answer` 数组长度要为 `n`：
	1. 不能遍历 `diff` 给 `answer`：`answer`长度为 `n+1` 会超长度
	2. 应遍历 `answer` 长度(`n`)，利用 索引 给 `answer` 赋值
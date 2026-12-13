---
aliases:
  - LeetCode-4140
tags:
  - 数组
difficulty: 2
日期: 2026-12-13
---
# 题目
## 描述
[LeetCode-4140.统计数位和相等且满足下标间距的数对](https://leetcode.cn/problems/count-pairs-with-equal-digit-sum-and-index-gap/description/)

给你一个长度为 `n` 的整数数组 `nums` 和一个整数 `d`。

如果下标对 `(i, j)` 满足以下条件，则称它是 **有效** 下标对：

- `0 <= i < j < n`
- `j - i >= d`
- `nums[i]` 和 `nums[j]` 的数位和相等。

返回有效下标对的 **数量**。

## 示例

**示例 1：**
	**输入：** nums = [12,21,30,3], d = 1
	**输出：** 6
	**解释：**
	`nums` 中各元素的数位和依次为 `[3, 3, 3, 3]`。
	如果下标对 `(i, j)` 对应的两个元素的数位和相等，且 `j - i >= 1`，则该下标对是有效下标对。
	有效下标对如下：
		当 `i = 0` 时，有 `(0, 1)`、`(0, 2)`、`(0, 3)`
		当 `i = 1` 时，有 `(1, 2)`、`(1, 3)`
		当 `i = 2` 时，有 `(2, 3)`
	因此，答案为 6。

**示例 2：**
	**输入：** `nums = [13,23,5,31], d = 2`
	**输出：** `1`
	**解释：**
	`nums` 中各元素的数位和依次为 `[4, 5, 5, 4]`。
	如果下标对 `(i, j)` 对应的两个元素的数位和相等，且 `j - i >= 2`，则该下标对是有效下标对。
	唯一有效下标对是 `(0, 3)`。因此，答案为 1。

**示例 3：**
	**输入：** `nums = [5], d = 1`
	**输出：** `0`
	**解释：**
	由于数组中只有一个元素，不存在满足 `0 <= i < j < n` 的下标对 `(i, j)`。
	因此，答案为 0。

```Python
class Solution:  
    def countPairs(self, nums: list[int], d: int) -> int:
```

# 代码
## 题解

```Python
class Solution:  
    def countPairs(self, nums: list[int], d: int) -> int:  
        n = len(nums)  
        digit_sum = [sum(int(s) for s in str(x)) for x in nums]  
        # 创建哈希表, "下标":"对应元素的数位和"  
        freq = {}  
        ans = 0  
        for j in range(n):  
            # 边遍历, 边存入当前含有的数字个数  
            # j-i>=d(i>=0), 即如果存在i  
            if j >= d:  
                i = j - d  
                s = digit_sum[i]  
                # get获取个数, 若无法get则为0, 个数+1  
                freq[s] = freq.get(s, 0) + 1  
            # 遍历, 求符合条件个数  
            ans += freq.get(digit_sum[j], 0)  
        return ans
```

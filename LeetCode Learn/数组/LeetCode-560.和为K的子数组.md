---
aliases:
  - LeetCode-560
tags:
  - 数组
  - 前缀和
  - 哈希表
difficulty: 2
日期: 2026-11-06
---
# 题目
## 描述
[LeetCode-560. 和为 K 的子数组](https://leetcode.cn/problems/subarray-sum-equals-k/description/)
*~~(难死我了)综合题 难度必须2.5(doge)~~*

给你一个整数数组 `nums` 和一个整数 `k` ，请你统计并返回 _该数组中和为 `k` 的子数组的个数_ 。

子数组是数组中元素的连续非空序列。
## 示例

**示例 1：**
	**输入：** `nums = [1,1,1], k = 2`
	**输出：** `2`

**示例 2：**
	**输入：** `nums = [1,2,3], k = 3`
	**输出：** `2`


```Python
class Solution:  
    def subarraySum(self, nums: list[int], k: int) -> int:
```

# 代码
## 题解
前缀和列表 与 哈希表 综合：
==🔴注：本题由于没限制符号，不能使用滑动窗口==
```Python
class Solution:  
    def subarraySum(self, nums: list[int], k: int) -> int:  
        # 创建 前缀和列表  
        preSum=[0]*(len(nums)+1)  
        for i in range(len(nums)):  
            preSum[i+1]=preSum[i]+nums[i]  
        # 创建 哈希表：value存 两个和出现的次数  
        hash_table={}
        count=0  
        for sum1 in preSum:  
            # k=sum1-sum2  
            sum2 = sum1 - k  
            if sum2 in hash_table:  
                count+=hash_table[sum2]  
            hash_table[sum1]=hash_table.get(sum1,0)+1  
        return count
```
1. 使用 ==***前缀和列表*** ==：把找 列表元素求和 转化成 找 ==对应数字个数== 问题
	1. 符合条件的 *子数组* 内的和 = `sum1 - sum2`
	2. 只需要找到：遍历 前缀和列表 `sum1` 对应 `sum2` 的个数

2. 使用 ==***哈希表***== ：边遍历添加 边寻找 `sum2` 计数
	1. 遍历
		for 遍历 *前缀和列表* `for sum1 in preSum:`
		求出每轮要寻找 `sum2` 的值 `sum2 = sum1 - k` 给判断做准备
		给 *哈希表* 添加元素，本次 ==*哈希表* value = 和出现的次数 ==：`get`拿到先前的value`+1`
		
	2. 判断 
		`sum2` 在 `hash_table` 内时，`count` =  表内 `sun2` 出现次数 + `count` 旧值

注：创建前缀和也可使用 `enumerate` ~~更优雅写法(doge)~~
```Python
# enumerate 写法
preSum=[0]*(len(nums)+1)  
for index,num in enumerate(nums):  
    preSum[index+1]=preSum[index]+num
```

**优化**

```Python
class Solution:  
    def subarraySum(self, nums: list[int], k: int) -> int:  
        n = len(nums)  
        pre_sum = [0]*(n+1)  
        for i, num in enumerate(nums):  
            pre_sum[i+1] = pre_sum[i] + num  
        hash_table = {}  
        res = 0  
        for prefix in pre_sum:
	        # 把if换成get, num 换成 prefix-k
            res += hash_table.get(prefix - k, 0)  
            hash_table[prefix] = hash_table.get(prefix, 0) + 1  
        return res
```
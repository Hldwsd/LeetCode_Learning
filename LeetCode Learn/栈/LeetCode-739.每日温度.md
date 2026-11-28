---
aliases:
  - LeetCode-739
tags:
  - 栈
  - 单调栈
difficulty: 2
日期: 2026-11-11
---
# 题目
## 描述
[LeetCode-739. 每日温度](https://leetcode.cn/problems/daily-temperatures/description/)

给定一个整数数组 `temperatures` ，表示每天的温度，返回一个数组 `answer` ，其中 `answer[i]` 是指对于第 `i` 天，下一个更高温度出现在几天后。如果气温在这之后都不会升高，请在该位置用 `0` 来代替。

## 示例

**示例 1：**
	**输入:**  `temperatures = [73,74,75,71,69,72,76,73]`
	**输出:**  `[1,1,4,2,1,1,0,0]`

**示例 2：**
	**输入:**  `temperatures = [30,40,50,60]`
	**输出:**  `[1,1,1,0]`

**示例 3：**
	**输入:**  `temperatures = [30,60,90]`
	**输出:**  `[1,1,0]`

```Python
class Solution:  
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
```

# 代码
## 题解
单调栈：
	利用栈的 *先进后出* 自动排出 差值最小的 `cur`
```Python
class Solution:  
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:  
        answer=[0]*len(temperatures)  
        # 创建栈
        stack=[]  
        for n in range(len(temperatures)):  
	        # 当栈 不为空 且 当前温度>栈顶的温度
            while stack and temperatures[n]>temperatures[stack[-1]]:  
                cur=stack.pop()  
                answer[cur]=n-cur  
            stack.append(n)  
        return answer
```

1. 创建 `answer` 返回列表：
	提前使用 `0` 占位，后续不需要自行添加 `0`
	
2. 创建循环：边循环判断出栈操作，边循环 `n` 进栈
	出栈：栈不为空 且 当前温度>栈顶的温度
---
aliases:
  - LeetCode-227
tags:
  - 栈
  - 字符串
difficulty: 2
日期: 2026-11-12
---
# 题目
## 描述
[LeetCode-227. 基本计算器 II](https://leetcode.cn/problems/basic-calculator-ii/description/)

给你一个字符串表达式 `s` ，请你实现一个基本计算器来计算并返回它的值。

整数除法仅保留整数部分。

你可以假设给定的表达式总是有效的。所有中间结果将在 `[-231, 231 - 1]` 的范围内。

**注意：** 不允许使用任何将字符串作为数学表达式计算的内置函数，比如 `eval()` 。

## 示例

**示例 1：**
	**输入：** `s = "3+2*2"`
	**输出：** `7`

**示例 2：**
	**输入：** `s = " 3/2 "`
	**输出：** `1`

**示例 3：**
	**输入：** `s = " 3+5 / 2 "`
	**输出：** `5`

```Python
class Solution:  
    def calculate(self, s: str) -> int:
```

# 代码
## 题解
利用栈：
	不符合条件——先进，符合条件——再出
```Python
class Solution:  
    def calculate(self, s: str) -> int:  
        stack=[]  
        num=0  
        pre_sign="+"  
        s = s.replace(" ","")  
        for i in range(len(s)):  
	        # 使用 isdigit() 判断是否为数字
            if s[i].isdigit():  
                num=num*10+int(s[i])  
            if not s[i].isdigit() or i == len(s)-1:  
                if pre_sign=="+":  
                    stack.append(num)  
                elif pre_sign=="-":  
                    stack.append(-num)  
                elif pre_sign=="*":  
                    pre_num = stack.pop()  
                    stack.append(num*pre_num)  
                elif pre_sign=="/":  
                    pre_num = stack.pop()  
                    stack.append(int(pre_num/num))  
                num=0  
                pre_sign=s[i]  
        return sum(stack)
```

1. 遍历字符串
2. 字符串为 *数字* 时：求出位数，继续遍历防止漏位数==(小技巧)==——用中间值存储
3. 为 *符号* 时：说明没有遗漏位数——数字进栈
	1. 第一轮 `pre_sign` 总为 `+` ：第一个数字总是进栈，然后赋值 `pre_sign`
	2. 符号为 `+ -` ：不做运算
	3. 符号为 `* /` ：直接运算，把结果进栈
		1.  栈顶出栈 `pre_num` 进行运算
		2. 除法注意精度：向 `0` 取整—— `int(pre_num/num)`
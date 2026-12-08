---
aliases:
  - LeetCode-155
tags:
  - 栈
difficulty: 2
日期: 2026-11-11
---
# 题目
## 描述
[LeetCode-155. 最小栈](https://leetcode.cn/problems/min-stack/)

设计一个支持 `push` ，`pop` ，`top` 操作，并能在常数时间内检索到最小元素的栈。

实现 `MinStack` 类:

- `MinStack()` 初始化堆栈对象。
- `void push(int value)` 将元素 `value` 推入堆栈。
- `void pop()` 删除堆栈顶部的元素。
- `int top()` 获取堆栈顶部的元素。
- `int getMin()` 获取堆栈中的最小元素。
## 示例

**示例 1：**
	**输入：**
	`["MinStack","push","push","push","getMin","pop","top","getMin"]`
	`[[],[-2],[0],[-3],[],[],[],[]]`
	**输出：**
	`[null,null,null,null,-3,null,0,-2]`
	**解释：**
	`MinStack minStack = new MinStack();`
	`minStack.push(-2);`
	`minStack.push(0);`
	`minStack.push(-3);`
	`minStack.getMin();   --> 返回 -3.`
	`minStack.pop();`
	`minStack.top();      --> 返回 0.`
	`minStack.getMin();   --> 返回 -2.`

```Python
class MinStack:  
  
    def __init__(self):  
  
    def push(self, value: int) -> None:  
  
    def pop(self) -> None:  
  
    def top(self) -> int:  
  
    def getMin(self) -> int:  
  
  
# Your MinStack object will be instantiated and called as such:  
# obj = MinStack()  
# obj.push(value)  
# obj.pop()  
# param_3 = obj.top()  
# param_4 = obj.getMin()
```

# 代码
## 题解
额外创建 **最小栈** ：
```Python
class MinStack:  
  
    def __init__(self):  
        self.stack=[]  
        self.minstack=[]  
  
    def push(self, value: int) -> None:  
        self.stack.append(value)  
        if not self.minstack or value<=self.minstack[-1]:  
            self.minstack.append(value)  
  
    def pop(self) -> None:  
        if self.stack.pop()==self.minstack[-1]:  
            self.minstack.pop()  
  
    def top(self) -> int:  
        return self.stack[-1]  
  
    def getMin(self) -> int:  
        return self.minstack[-1]  
  
  
# Your MinStack object will be instantiated and called as such:  
# obj = MinStack()  
# obj.push(value)  
# obj.pop()  
# param_3 = obj.top()  
# param_4 = obj.getMin()
```

- 最小栈添加元素：注意比对存入的数字大小
	- 注意 `value<=self.minstack[-1]` 要为 `<=` ：防止一直传入最小值，然后弹出一个最小值、再求最小时报错
	- 即: 等于最小值时也要进栈
- 最小栈删除元素：删除的元素若为最小栈的元素，要同步删除
---
aliases:
  - LeetCode-206
tags:
  - 链表
difficulty: 1
日期: 2026-11-09
---
# 题目
## 描述
[LeetCode-206. 反转链表](https://leetcode.cn/problems/reverse-linked-list/description/)

给你单链表的头节点 `head` ，请你反转链表，并返回反转后的链表。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2021/02/19/rev1ex1.jpg)
	**输入：** `head = [1,2,3,4,5]`
	**输出：** `[5,4,3,2,1]`

**示例 2：**
	![](https://assets.leetcode.com/uploads/2021/02/19/rev1ex2.jpg)
	**输入：** `head = [1,2]`
	**输出：** `[2,1]`

**示例 3：**
	**输入：** `head = []`
	**输出：** `[]`

```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, val=0, next=None):  
#         self.val = val  
#         self.next = next  
class Solution:  
    def reverseList(self, head: ListNode | None) -> ListNode | None:
```

# 代码
## 题解一
新建链表，倒序添加：
	从尾创建节点，使用 `cur` 往前传地址
```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, val=0, next=None):  
#         self.val = val  
#         self.next = next  
class Solution:  
    def reverseList(self, head: ListNode | None) -> ListNode | None:  
        cur=None  
        while head!=None:  
            cur=ListNode(head.val,cur)  
            head=head.next  
        return cur
```

## 题解二
原地反转：
	定义 `pre` 和 `nex` 指针，三指针位移赋值
```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, val=0, next=None):  
#         self.val = val  
#         self.next = next  
class Solution:  
    def reverseList(self, head: ListNode | None) -> ListNode | None:  
        pre=None  
        while head!=None:  
            nex=head.next  
            head.next=pre  
            pre=head  
            head=nex  
        return pre
```
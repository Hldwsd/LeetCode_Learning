---
aliases:
  - LeetCode-2
tags:
  - 链表
difficulty: 2
日期: 2026-12-17
---
# 题目
## 描述
[LeetCode-2.两数相加](https://leetcode.cn/problems/add-two-numbers/description/)

给你两个 **非空** 的链表，表示两个非负的整数。它们每位数字都是按照 **逆序** 的方式存储的，并且每个节点只能存储 **一位** 数字。

请你将两个数相加，并以相同形式返回一个表示和的链表。

你可以假设除了数字 0 之外，这两个数都不会以 0 开头。

## 示例

**示例 1：**
	![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2021/01/02/addtwonumber1.jpg)
	**输入：** `l1 = [2,4,3], l2 = [5,6,4]`
	**输出：** `[7,0,8]`
	**解释：** `342 + 465 = 807`

**示例 2：**
	**输入：** `l1 = [0], l2 = [0]`
	**输出：** `[0]`

**示例 3：**
	**输入：** `l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]`
	**输出：** `[8,9,9,9,0,0,0,1]`

```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, val=0, next=None):  
#         self.val = val  
#         self.next = next  
class Solution:  
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:
```

# 代码
## 题解
遍历 `l1 l2` 求和接到 `dummy` 虚拟头节点上

```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, val=0, next=None):  
#         self.val = val  
#         self.next = next  
class Solution:  
    def addTwoNumbers(self, l1: ListNode | None, l2: ListNode | None) -> ListNode | None:  
        dummy = ListNode(0)  
        head = dummy  
        # 进位
        cin = 0  
        # 循环条件包含 cin：即使 l1、l2 都走完，若还有进位，也要再循环一次，把它写成新节点
        while l1 or l2 or cin:
	        # 1.防止两条链表长度不等; 2.为空时给0, 防止最后给单独进位走一遍时报错
            n1 = l1.val if l1 else 0  
            n2 = l2.val if l2 else 0  
            cur_sum = n1 + n2 + cin
            # 创建新节点
            node = ListNode(cur_sum % 10)
            cin = cur_sum // 10
            head.next = node
            head = head.next
            # 1.防止输入链表本身为空; 2.防止最后给单独进位走一遍时报错
            l1 = l1.next if l1 else None  
            l2 = l2.next if l2 else None  
        return dummy.next
```

循环条件包含 `cin`：即使 l1、l2 都走完，若还有进位，也要再循环一次，把它写成新节点
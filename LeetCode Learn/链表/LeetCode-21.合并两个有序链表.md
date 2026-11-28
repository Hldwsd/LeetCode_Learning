---
aliases:
  - LeetCode-21
tags:
  - 链表
  - 虚拟头节点
difficulty: 1
日期: 2026-11-09
---
# 题目
## 描述
[LeetCode-21. 合并两个有序链表](https://leetcode.cn/problems/merge-two-sorted-lists/description/)

将两个升序链表合并为一个新的 **升序** 链表并返回。新链表是通过拼接给定的两个链表的所有节点组成的。
## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2020/10/03/merge_ex1.jpg)
	**输入：** `l1 = [1,2,4], l2 = [1,3,4]`
	**输出：** `[1,1,2,3,4,4]`

**示例 2：**
	**输入：** `l1 = [], l2 = []`
	**输出：** `[]`

**示例 3：**
	**输入：** `l1 = [], l2 = [0]`
	**输出：** `[0]`

```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, val=0, next=None):  
#         self.val = val  
#         self.next = next  
class Solution:  
    def mergeTwoLists(self, list1: ListNode | None, list2: ListNode | None) -> ListNode | None:
```

# 代码
## 题解
使用 **虚拟头节点** `dummy`：
```Python
# class ListNode:  
#     def __init__(self, val=0, next=None):  
#         self.val = val  
#         self.next = next  
class Solution:  
    def mergeTwoLists(self, list1: ListNode | None, list2: ListNode | None) -> ListNode | None:  
        # 创建虚拟头节点  
        dummy=ListNode()  
        current=dummy  
        while list1!=None and list2!=None:  
            if list1.val<=list2.val:  
                current.next=list1  
                current=current.next  
                list1=list1.next  
            else:  
                current.next=list2  
                current=current.next  
                list2=list2.next  
        if list1==None:  
            current.next=list2  
        else:  
            current.next=list1  
        return dummy.next
```

1. 创建 `current` 指针指向新链表
2. 判断两链表节点大小：小的接在 `current` 后， `current` 和 *节点指针* 再移位
3. 其中一个链表为空时：在循环外打补丁，让 `current` 指向剩余节点
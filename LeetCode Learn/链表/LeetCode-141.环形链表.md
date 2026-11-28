---
aliases:
  - LeetCode-141
tags:
  - 链表
  - 哈希表
  - 双指针
  - 快慢指针
difficulty: 1
日期: 2026-11-10
---
# 题目
## 描述
[LeetCode-141. 环形链表](https://leetcode.cn/problems/linked-list-cycle/)

给你一个链表的头节点 `head` ，判断链表中是否有环。

如果链表中有某个节点，可以通过连续跟踪 `next` 指针再次到达，则链表中存在环。 为了表示给定链表中的环，评测系统内部使用整数 `pos` 来表示链表尾连接到链表中的位置（索引从 0 开始）。**注意：`pos` 不作为参数进行传递** 。仅仅是为了标识链表的实际情况。

_如果链表中存在环_ ，则返回 `true` 。 否则，返回 `false` 。
## 示例

**示例 1：**
	![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2018/12/07/circularlinkedlist.png)
	**输入：** `head = [3,2,0,-4], pos = 1`
	**输出：** `true`
	**解释：** `链表中有一个环，其尾部连接到第二个节点。`

**示例 2：**
	![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2018/12/07/circularlinkedlist_test2.png)
	**输入：** `head = [1,2], pos = 0`
	**输出：** `true`
	**解释：** `链表中有一个环，其尾部连接到第一个节点。`

**示例 3：**
	![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2018/12/07/circularlinkedlist_test3.png)
	**输入：** `head = [1], pos = -1`
	**输出：** `false`
	**解释：** `链表中没有环。`

```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, x):  
#         self.val = x  
#         self.next = None  
  
class Solution:  
    def hasCycle(self, head: Optional[ListNode]) -> bool:
```

# 代码
## 题解
双指针：
	~~本题使用哈希表太low(doge)~~
```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, x):  
#         self.val = x  
#         self.next = None  
  
class Solution:  
    def hasCycle(self, head: Optional[ListNode]) -> bool:  
        fast=head  
        low=head  
        while fast!=None and fast.next!=None:  
            fast=fast.next.next  
            low=low.next  
            if fast==low:  
                return True  
        return False
```

创建快慢指针：快指针走2，慢指针走1——若有环，则一定会相遇(两者步长差1)
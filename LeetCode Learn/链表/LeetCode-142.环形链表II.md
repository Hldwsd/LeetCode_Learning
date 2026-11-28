---
aliases:
  - LeetCode-142
tags:
  - 链表
  - 双指针
  - 快慢指针
  - Floyd判圈算法
difficulty: 2
日期: 2026-11-10
---
# 题目
## 描述
[LeetCode-142. 环形链表 II](https://leetcode.cn/problems/linked-list-cycle-ii/)

给定一个链表的头节点  `head` ，返回链表开始入环的第一个节点。 _如果链表无环，则返回 `null`。_

如果链表中有某个节点，可以通过连续跟踪 `next` 指针再次到达，则链表中存在环。 为了表示给定链表中的环，评测系统内部使用整数 `pos` 来表示链表尾连接到链表中的位置（**索引从 0 开始**）。如果 `pos` 是 `-1`，则在该链表中没有环。**注意：`pos` 不作为参数进行传递**，仅仅是为了标识链表的实际情况。

**不允许修改** 链表。

## 示例

**示例 1：**
	![](https://assets.leetcode.com/uploads/2018/12/07/circularlinkedlist.png)
	**输入：** `head = [3,2,0,-4], pos = 1`
	**输出：** `返回索引为 1 的链表节点`
	**解释：** `链表中有一个环，其尾部连接到第二个节点。`

**示例 2：**
	![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2018/12/07/circularlinkedlist_test2.png)
	**输入：** `head = [1,2], pos = 0`
	**输出：** `返回索引为 0 的链表节点`
	**解释：** `链表中有一个环，其尾部连接到第一个节点。`

**示例 3：**
	![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2018/12/07/circularlinkedlist_test3.png)
	**输入：** `head = [1], pos = -1`
	**输出：** `返回 null`
	**解释：** `链表中没有环。`

```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, x):  
#         self.val = x  
#         self.next = None  
  
class Solution:  
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:
```

# 代码
## 题解
Floyd判圈算法：
	先用 *双指针* 找到相遇点，一个指针从头、一个指针从相遇点往后走，两指针相遇的点为 入环第一个节点
```Python
# Definition for singly-linked list.  
# class ListNode:  
#     def __init__(self, x):  
#         self.val = x  
#         self.next = None  
  
class Solution:  
    def detectCycle(self, head: Optional[ListNode]) -> Optional[ListNode]:  
        low=head  
        fast=head  
        while fast!=None and fast.next!=None:  
            fast=fast.next.next  
            low=low.next  
            if fast==low:  
                low=head  
                while fast!=low:  
                    low=low.next  
                    fast=fast.next  
                return fast  
        return None
```

1. Floyd判圈算法
	详情可见——[# 环形链表 II 为什么重置就能找到入口？一个动画讲懂 Floyd 判圈](https://www.bilibili.com/video/BV1yQwrz1EhN/?spm_id_from=333.337.search-card.all.click&vd_source=48320233b01136f9d008414242aba803)
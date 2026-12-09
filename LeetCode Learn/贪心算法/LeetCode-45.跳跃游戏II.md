---
aliases:
  - LeetCode-45
tags:
  - BFS最短路径
  - 贪心算法
difficulty: 2
日期: 2026-12-06
---
# 题目
## 描述
[LeetCode-45.跳跃游戏II](https://leetcode.cn/problems/jump-game-ii/)

给定一个长度为 `n` 的 **0 索引**整数数组 `nums`。初始位置在下标 0。

每个元素 `nums[i]` 表示从索引 `i` 向后跳转的最大长度。换句话说，如果你在索引 `i` 处，你可以跳转到任意 `(i + j)` 处：

- `0 <= j <= nums[i]` 且
- `i + j < n`

返回到达 `n - 1` 的最小跳跃次数。测试用例保证可以到达 `n - 1`。

## 示例

**示例 1：**
	**输入:**  `nums = [2,3,1,1,4]`
	**输出:**  `2`
	**解释:**  `跳到最后一个位置的最小跳跃数是 2。`
	     `从下标为 0 跳到下标为 1 的位置，跳 `1` 步，然后跳 `3` 步到达数组的最后一个位置。`

**示例 2：**
	**输入:**  `nums = [2,3,0,1,4]`
	**输出:**  `2`

```Python
class Solution:  
    def jump(self, nums: list[int]) -> int:
```

# 代码
## 题解一
BFS最短路径
	转化为图，进行层序遍历。
	以 索引 i 能到的最远位置 为边界，边界以内为一层
	`nums = [2,3,1,2,3,1,1,1]`

```mermaid
flowchart LR
	subgraph 0
	A((0))
	end
	
	subgraph 1
    A((0)) --> B((1))
    A((0)) --> C((2))
    end
    
    subgraph 2
    B((1)) --> C((2))
    B((1)) --> D((3))
    B((1)) --> E((4))
    
    C((2)) --> D((3))
    end
    
    subgraph 3
    D((3)) --> E((4))
    D((3)) --> F((5))
    
    E((4)) --> F((5))
    E((4)) --> G((6))
    E((4)) --> H((7))
    end
    
    F((5)) --> G((6))
    
    G((6)) --> H((7))
```

```Python
from collections import deque  
class Solution:  
    def jump(self, nums: list[int]) -> int:  
        n = len(nums)  
        if n == 1:  
            return 0  
        count = 0  
        # 创建队列, 存储下一层的节点  
        queue = deque()  
        queue.append(0)  
        # 创建哈希表, 判断是否遍历过  
        hash_table = [False] * n  
        while queue:  
            # 遍历每层节点, 确保后续添加不会改变次数  
            for _ in range(len(queue)):  
                cur = queue.popleft()  
                hash_table[cur] = True  
                for i in range(cur, nums[cur] + cur + 1):  
                    if i == n-1:  
                        return count + 1  
                    if not hash_table[i]:  
                        hash_table[i] = True  
                        queue.append(i)  
            count += 1
```

## ## 题解二
贪心算法
	从`0` 算出当前 `max_reach`, 最远到达 `max_reach` 说明 `0+1 ~ max_reach` 都可达, 故可为一层。
	再从一层中算出当前 `max_reach` 往复 且 层的起点为: `上一层的 max_reach + 1`, 直到 `max_reach = len(nums) - 1`
```Python
class Solution:  
    def jump(self, nums: list[int]) -> int:  
        start, end = 0, 0  
        count = 0  
        while end<len(nums)-1:  
            max_reach = 0  
            for i in range(start, end+1):  
                max_reach = max(max_reach, i + nums[i])  
            start = end + 1  
            end = max_reach  
            count += 1  
        return count
```
---
aliases:
  - AcWing-2
tags:
  - 动态规划
  - 背包问题
difficulty: 1
日期: 2026-11-30
---
# 题目
## 描述
~~LeetCode没纯粹01背包问题，故收录AcWing~~
[AcWing-2.01背包问题](https://www.acwing.com/problem/content/2/)

有 N 件物品和一个容量是 V 的背包。**每件物品只能使用一次**( **01** )。

第 i 件物品的体积是 vi，价值是 wi。

求解将哪些物品装入背包，可使这些物品的总体积不超过背包容量，且总价值最大。  
输出最大价值。( **背包** )

#### 输入格式

第一行两个整数，N，V，用空格隔开，分别表示物品数量和背包容积。

接下来有 N 行，每行两个整数 vi,wi，用空格隔开，分别表示第 i 件物品的体积和价值。

#### 输出格式

输出一个整数，表示最大价值。

#### 数据范围

0<N,V≤1000  
0<vi,wi≤1000

## 示例

#### 输入样例

```
4 5
1 2
2 4
3 4
4 5
```

#### 输出样例：

```
8
```

- 注：此平台为ACM模式，需要 `input` 接收，自行处理成需要数据格式，`output` 输出到控制台

# 代码
## 题解
### 朴素递归:
	直接提交会超时、超递归

```Python
from functools import cache  
  
bag = input().split()  
n = int(bag[0])  
v = int(bag[1])  
  
item_v = []     # 物品体积  
item_w = []     # 物品价值  
for _ in range(n):  
    item = input().split()  
    item_v.append(int(item[0]))  
    item_w.append(int(item[1]))  
  
@cache
# 前i个 -> 索引:0~i-1
def f(i, rest_v):   # 在前i个物品中 背包剩余rest_v 时 的最大价值  
    # base case 前0个物品 无价值  
    if i == 0:  
        return 0  
    # 判断是否可以选当前的物品, 注意: 当前物品索引为i-1  
    if rest_v - item_v[i - 1] >= 0:  
        # 选
        # 注: 两位 i-1 含义不同; 1:前i-1个物品中...; 2:当前物品的索引
        a = f(i - 1, rest_v - item_v[i - 1]) + item_w[i - 1]  
        # 不选  
        b = f(i - 1, rest_v)  
        return max(a, b)  
    else:  
        # 只能不选  
        return f(i - 1, rest_v)  
  
print(f(n, v))
```

### dp动态规划:

```Python
bag = input().split()  
n = int(bag[0])  
v = int(bag[1])  
  
item_v = []     # 物品体积  
item_w = []     # 物品价值  
for _ in range(n):  
    item = input().split()  
    item_v.append(int(item[0]))  
    item_w.append(int(item[1]))  
  
dp = [[0]*(v+1) for _ in range(n+1)]  
  
for i in range(1,n+1):  
    for j in range(1,v+1):  
        if j - item_v[i - 1] >= 0:  
            # 选  
            a = dp[i - 1][j - item_v[i - 1]] + item_w[i - 1]  
            # 不选  
            b = dp[i - 1][j]  
            dp[i][j] = max(a, b)  
        else:  
            # 只能不选  
            dp[i][j] = dp[i - 1][j]  
  
print(dp[n][v])
```

### 滑动数组:

```Python
bag = input().split()  
n = int(bag[0])  
v = int(bag[1])  
  
item_v = []  # 物品体积  
item_w = []  # 物品价值  
for _ in range(n):  
    item = input().split()  
    item_v.append(int(item[0]))  
    item_w.append(int(item[1]))  

dp = [0] * (v + 1)  
  
for i in range(n):
    previous = dp[:]  
    for j in range(v + 1):  
        if j >= item_v[i]:  
            # 选  
            a = previous[j - item_v[i]] + item_w[i]  
            # 不选  
            b = previous[j]  
            dp[j] = max(a, b)  
        else:  
            # 只能不选  
            dp[j] = previous[j]  
print(dp[v])
```
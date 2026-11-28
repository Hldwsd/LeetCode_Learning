---
tags:
  - Markdown
  - Learning
---
# 快捷键
# 符号篇
## 井号 ' # '
1. 标题：
	`# ` ：一级大标题
	‘ # ’个数代表标题级别，范围1~6
2. 标签：
	`#标签`： #标签
	标签不区分大小写，不能为纯数字，不能包含空格
## 星号 ' * '  
1. `*内容*` ：斜体 *示例*
2. `**内容**` ：加粗 **示例**                    快捷键：Ctrl+B
3. `***内容***` ：加粗 斜体***示例***
## 等于号 ' = '
高亮：`==内容==`
==示例==
## 波浪号 ' ~ '
`~~内容~~` ：删除线
~~示例~~
## 中括号 ' \[ ] '
1. wikilink：`[[名字]]`
	表示双链，中间填写笔记名字，可以进行跳转笔记
	示例：[[Obsidian Learning]]

2. Markdown默认双链：`[名字]()`
	若有特殊字符需要转译
	示例：[Obsidian Help]([首页 - Obsidian 帮助](https://obsidian.md/help/))
		可在 *小括号* ’ ( ) ‘内使用 *尖括号* ’ < > ‘ 强制使用特殊字符
		示例：[Obsidian Help](<https://obsidian.md/help/>)

3. 引用图片：`![]()`
![](data:image/webp;base64,UklGRmgEAABXRUJQVlA4IFwEAABwHgCdASqgALQAPp1MnUqlqC+kqjSpEfATiWNu/HxXgXQB3dfFGZ6XDzO37eXnbEKk7E5U8PXkaquR5rwUs/waH18dIVQW3bKW4DtVMRLYn2CD1nbhaPpXaf1OE+WqaHhq2Lgo3qHcqJqSO2LNId2g0eo5Jw+dRDmztPnJ84+xKKsUPe0kIFaLPY/7zsounTMq2Pforwwfu6zbgguUGTnRCtH95MIXkp/t17gcrrVruSwLRebUkw0pLi83MsMsPOPisid8QTcqrzTy91k1mo7n5SXpOrnb/mJPmny8Qs0DU70RzspGqAsBnkvGfy8gfU4kTRqpiS1KRL0+tgAA/vmQwAHYDAXdBd+RniD+fz0Aol3SHJazMUbPzAv8Bty5tB40XeSoqXS1QUIcx1dKjUkNU4I8Z4MFm699Vgy3IHMEAVSgafAUQAbPSW8bQGNvgviYkYvn9FIglG67kN8aiaYosjl1afHkjkhcChleXp4Xvm8SacFbfqhlPGQJZTL8Dk8L5opn53qSwlmi81N8xMPzV/sraXg6+x7eDR0EgF5Tiu+f24vYVhIMU4XZ86m4MriwphGKT/sFYu9Z/OPHoJaARW7g4NaWzyLvUyKWmj21jJFTDnSWK+VX/NZPfIn0KYIS6hRSwPTGDZs1S6aS/ZchzZNpAymfOyHGVh46DcNrjhmNIflVW8nMfzyX/C0FBQ77/Mmj2MuXDtazfsf+RnTas1cddiKMSS7VLsRnEP9RGAygZ+qgQsKFj09BJi7AUwUawq5XTNOCztrj1zzgxly5sva4bInhVkzUaY4MpZo1cp3WRafA9s3aB3VRF3lMCsGt1qeyfXr58/dCeeXbYR9+2UkbXReCmGHaxVrWCgdPu/rfjxAbct7tOkrNbtNaBOIaJo0vakBXCtNQTRzBdjNUEhffA5YgHquF+pcwqM6YIzPNSA0jU+W8yXvapPCzpBFEfNUBxXoLWMMiA5160c/IwkRKC6Yas8/CHhro+09n2DYbeB91TODMOO+sKcZk6aJhFrnGIRlIIMNz4jcYOcD+a91tP+ZcwaiqEyLmkeFpfKAMHY8af/nthw5TCjnRm5wdcSoYv+OUlnWHe7LbR7iRyK256eGggRyh/L7njyHgtGkPo2qtJGM/Nj5xbb1/Ugn3Q5wjgqAyX3fKbeW4d0BPzs0tjMxbmRXT8BqDnAJq/9edw7sYTlvuAJxgza2Vi1aMemxy5A/HYNxCzLAcvz4bHUiCpGuguYqEz1FM6uemOgA84xa6UpYOd37TEVTXM4Fg7U6uUxNHP0MweUeJOR62+XsUww88gABMl8h4e0nFmwdO324IuzXJaNM44DDUxkJuvma0fArU4jDYyvXuTMX3qjIC48h/LEiH1LKZfg/pW3CF27mwdDXIAl1Bm2NgMKJSK4zRa7osktDv7HwWXCTxVADywp/Xsiccb1BmCPsocjx45CLAwDTUuXWflROgVO1F8NCy8AAAAAAAAAA=)
## 大于号 ' > '
1. 引用 ： `> 内容`
>	Hello World

2. 标注：`>[!] `
>[!Note] 标题
>可在空格前选择加上 ’ + ‘ 或 ’ - ‘ 表示默认 展开 和 折叠 ：
>>[!Bug]+ 展开
>正文
>
>>[!Note]- 折叠
>正文
## 减号 ' - '
1. 无序列表 ： `- `
	- Hello
	- World
2. 任务列表 ： `- [ ] `
	- [ ] 任务1
	- [ ] 任务2
3. 分割线 ： `---`
---
## 句号 ' . '
’ 数字 ‘ + ’ . ‘ + ’ 空格 ‘ ：有序列表
1. Hello
2. World
## 反引号 ' \` '
使用三对 '``` ` ```' 来添加代码块
```Python
print('Hello World')
```
## 脱字符 ' ^ '
脚注 ： ```[^]```
[^1]脚注示例

[^1]: 这是脚注
## 百分号 ' % '
注释：`%%注释%%`
%%这是注释%%
阅读模式注释不会显示
## 反斜杠 ' \ '
取消符号渲染：
正常：***内容***
消除格式：\*\*\*内容***
# 高级功能
## 表格
1. 创建：
	Ctrl + P 创建表格，也可手敲代码：
```Markdown 
|     |     |
| --- | --- |
|     |     |

```

| 列1  | 列2  |
| --- | --- |
| 1.1 | 1.2 |
| 2.1 | 2.2 |
## 公式
`$$内容$$`： 
$$
\begin{vmatrix}a & b\\
c & d
\end{vmatrix}=ad-bc
$$

行内数学表达式：`$内容$`
$e^{2i\pi}=1$
## 流程图

```mermaid
	sequenceDiagram
	Alice->>+John:你好 John,你好吗?
	Alice->>+John: John,你能听到我吗?
	John -->>-Alice:嗨Alice,我能听到你!
	John -->>-Alice:我感觉很好!
```

```mermaid
graph TD

生物学 -->化学

class 生物学,化学 internal-link;
```
## 视频
1. 国外视频：`![](链接)`
2. 国内视频：`<iframe src="链接"></iframe>`
## HTML语法
<u>Example</u>
<span style="font-family: cursive">your text</span>
<span style="color:red">这里写需要变红的文字</span>
<span style="background-color: #ffcccb; padding: 2px 6px; border-radius: 4px;">红色荧光笔高亮</span>
<span style="font-family:'Kaiti'">这是温润的手写楷体字</span>
<span style="font-size:0.8em;color:gray;">(注:这是一行灰色的小字备注)
</span>
<span style="font-size:1.25em;font-weight:bold;">这行字被放大了</span>
<span style="color: white; background-color: #dc2626; padding: 2px 8px; border-
radius:6px;font-weight: bold; font-size:0.9em;">核心结论</span>

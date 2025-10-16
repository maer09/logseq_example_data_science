# 块(Block) - 知识的基本单元
#card #Logseq概念
	- 在Logseq中，每个列表项( bullet point )就是一个"块"，它是知识表达和引用的最小单位。块可以包含文本、图片、链接或其他媒体内容。
	- **关键理解**：传统笔记以"页"为单位，而Logseq以"块"为单位，实现了更精细的知识管理。
	- 比如引用其他笔记的块： ((68eff117-1c2c-4cf9-a289-8bb88835379a))
- # 页面链接 - 知识的连接桥梁
  #card #Logseq概念
	- 使用双方括号`[[页面名]]`可以创建页面间的双向链接。这种链接不只是单向的引用，而是会在被链接的页面自动显示所有引用它的地方。
	- [[第2课：笔记页面的创建与管理]]
- # 反向链接 - 智能的关联发现
  #card #Logseq概念
	- 每个页面底部都会自动显示反向链接(即所有链接到该页面的其他块)，帮助您发现知识间意想不到的关联，形成知识网络。
	- ## 块的反向链接展示
		- 去配置中打开“显示块引用的所有行”
		- ![image.png](../assets/storages/logseq-image-tiny/20251016/image_ETSB.3d5w.webp)
		- 打开块引用，可以看到这个块被哪些块引用了
		- ![image.png](../assets/storages/logseq-image-tiny/20251016/image_3RJ2.2ydz.webp)
		- ![image.png](../assets/storages/logseq-image-tiny/20251016/image_8HEX.3rz7.webp)
- # 标签 - 灵活的内容分类
  #card #Logseq概念
	- 使用`#标签名`语法可以为内容添加标签，实现跨页面的内容分类。标签本质上也是一种特殊的页面链接。
	- ## 分级标签
	  id:: 68f0b52c-8076-4de9-b29a-6e9531e68661
		- 标签还可以分级：#一级标签/二级标签/三级标签
		- ![image.png](../assets/image_1760605475696_0.png)
- # 查询 - 动态的知识聚合
  card-last-interval:: 4
  card-repeats:: 1
  card-ease-factor:: 2.36
  card-next-schedule:: 2025-10-20T19:36:48.796Z
  card-last-reviewed:: 2025-10-16T19:36:48.797Z
  card-last-score:: 3
  collapsed:: true
  #card #Logseq概念
	- Logseq提供了强大的查询系统，可以通过类似代码的查询语句，按特定条件(如标签、时间范围、任务状态)动态查找和聚合内容。
	- [[第6课：查询功能从基础到高级]]
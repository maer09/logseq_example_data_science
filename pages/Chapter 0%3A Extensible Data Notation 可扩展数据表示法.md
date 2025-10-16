原文:: [Chapter 0: Extensible Data Notation](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-0.md)
DeepSeek问答:: https://chat.deepseek.com/share/9dc2txv1drgylltzy6
title:: Chapter 0: Extensible Data Notation 可扩展数据表示法

- # 可扩展数据表示法
	- 在 Datomic 中，Datalog 查询使用[可扩展数据表示法（edn）](http://edn-format.org)编写。EDN 是一种类似于 JSON 的数据格式，但它：
		- 支持用户定义的值类型（可扩展）
		- 具有更多的基础数据类型
		- 是 [Clojure](http://clojure.org) 数据的子集
	- ## EDN 的组成部分
		- EDN 包含以下数据类型：
			- 数字：`42`、`3.14159`
			- 字符串：`"这是一个字符串"`
			- 关键字：`:kw`、`:命名空间/关键字`、`:foo.bar/baz`
			- 符号：`max`、`+`、`?title`
			- 向量：`[1 2 3]`、`[:find ?foo ...]`
			- 列表：`(3.14 :foo [:bar :baz])`、`(+ 1 2 3 4)`
			- 时间点：`#inst "2013-02-26"`
			- ...以及本教程中不需要的其他一些内容
	- ## 示例查询
		- 以下是一个查询示例，用于查找示例数据库中的所有电影标题：
			- ```clojure
			  [:find ?title
			  :where
			  [_ :movie/title ?title]]
			  ```
	- ## 查询结构分析
		- 请注意，该查询是一个包含四个元素的向量：
			- 关键字 `:find`
			- 符号 `?title`
			- 关键字 `:where`
			- 向量 `[_ :movie/title ?title]`
	- ## 动手实践要求
		- 我们稍后会详细讲解查询的各个部分，但现在你只需在下面的文本框中逐字输入上述查询，按下**运行查询**按钮，然后继续本教程的下一部分。
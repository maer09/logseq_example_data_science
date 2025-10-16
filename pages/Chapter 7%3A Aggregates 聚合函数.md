原文:: [Chapter 7: Aggregates](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-7.md)
title:: Chapter 7: Aggregates 聚合函数

- # 聚合函数
	- 诸如 `sum`、`max` 等聚合函数在 Datomic 的 Datalog 实现中 readily available。它们在查询的 `:find` 子句中编写：
		- ```clojure
		  [:find (max ?date)
		  :where
		  ...]
		  ```
	- ## 聚合函数类型
		- 聚合函数从多个 datoms 收集值并返回：
			- **单个值**：`min`、`max`、`sum`、`avg` 等
			- **值的集合**：`(min n ?d)`、`(max n ?d)`、`(sample n ?e)` 等，其中 `n` 是指定集合大小的整数
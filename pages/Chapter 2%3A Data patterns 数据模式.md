原文:: [Chapter 2: Data patterns](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-2.md)
title:: Chapter 2: Data patterns 数据模式

- # 数据模式
	- 在上一章中，我们学习了**数据模式**，即 `:where` 子句后面的向量，例如 `[?e :movie/title "Commando"]`。
	- ## 多数据模式
		- 在 `:where` 子句中可以有多个数据模式：
			- ```clojure
			  [:find ?title
			  :where
			  [?e :movie/year 1987]
			  [?e :movie/title ?title]]
			  ```
		- 这里需要注意的重要点是模式变量 `?e` 在两个数据模式中都被使用了。当一个模式变量在多个位置使用时，查询引擎要求它在每个位置都绑定到相同的值。因此，这个查询只会查找 1987 年制作的电影标题。
	- ## 数据模式的顺序
		- 数据模式的顺序无关紧要（除了性能考虑），所以前面的查询也可以这样写：
			- ```clojure
			  [:find ?title
			  :where
			  [?e :movie/title ?title]
			  [?e :movie/year 1987]]
			  ```
		- 在这两种情况下，结果集都将完全相同。
	- ## 复杂查询示例
		- 假设我们想找出谁出演了《致命武器》（Lethal Weapon）。我们将需要三个数据模式来实现这个查询。
		- 第一个数据模式找到标题为《致命武器》的电影实体 ID：
			- ```clojure
			  [?m :movie/title "Lethal Weapon"]
			  ```
		- 使用相同的实体 ID `?m`，我们可以通过以下数据模式找到演员：
			- ```clojure
			  [?m :movie/cast ?p]
			  ```
		- 在这个模式中，`?p` 现在将是一个人员实体（的实体 ID），因此我们可以通过以下方式获取实际姓名：
			- ```clojure
			  [?p :person/name ?name]
			  ```
		- 因此，完整的查询将是：
			- ```clojure
			  [:find ?name
			  :where
			  [?m :movie/title "Lethal Weapon"]
			  [?m :movie/cast ?p]
			  [?p :person/name ?name]]
			  ```
-
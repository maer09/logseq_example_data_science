原文:: [Chapter 5: Predicates](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-5.md)
title:: Chapter 5: Predicates 谓词

- # 谓词
	- 到目前为止，我们只处理了**数据模式**：`[?m :movie/year ?year]`。我们还没有看到处理诸如"*查找1984年之前发行的所有电影*"这类问题的适当方法。这就是**谓词子句**发挥作用的地方。
	- ## 基础谓词查询
		- 让我们从上面问题的查询开始：
			- ```clojure
			  [:find ?title
			  :where
			  [?m :movie/title ?title]
			  [?m :movie/year ?year]
			  [(< ?year 1984)]]
			  ```
		- 最后一个子句 `[(< ?year 1984)]` 是一个谓词子句。谓词子句过滤结果集，只包含谓词返回"真值"（非nil、非false）的结果。
	- ## 使用函数和方法作为谓词
		- 您可以使用任何Clojure函数或Java方法作为谓词函数：
			- ```clojure
			  [:find ?name
			  :where 
			  [?p :person/name ?name]
			  [(.startsWith ?name "M")]]
			  ```
	- ## 命名空间要求
		- Clojure函数必须完全限定命名空间，所以如果您定义了自己的谓词 `awesome?`，必须写成 `(my.namespace/awesome? ?movie)`。
		- 一些普遍存在的谓词可以在没有命名空间限定的情况下使用：`<, >, <=, >=, =, not=` 等等。
		-
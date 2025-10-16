原文:: [Chapter 6: Transformation Functions](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-6.md)
title:: Chapter 6: Transformation Functions 转换函数

- # 转换函数
	- **转换函数**是纯函数（无副作用）或方法，可在查询中用于转换值并将其结果绑定到模式变量。
	- ## 转换函数示例
		- 例如，假设存在一个类型为 `:db.type/instant` 的属性 `:person/born`。给定生日，很容易计算一个人的（非常近似的）年龄：
			- ```clojure
			  (defn age [birthday today]
			   (quot (- (.getTime today)
			            (.getTime birthday))
			         (* 1000 60 60 24 365)))
			  ```
		- 有了这个函数，我们现在可以**在查询内部**计算一个人的年龄：
			- ```clojure
			  [:find ?age
			  :in $ ?name ?today
			  :where
			  [?p :person/name ?name]
			  [?p :person/born ?born]
			  [(tutorial.fns/age ?born ?today) ?age]]
			  ```
	- ## 转换函数子句结构
		- 转换函数子句的形式为 `[(<fn> <arg1> <arg2> ...) <result-binding>]`，其中 `<result-binding>` 可以是与[第3章](/chapter/3)中相同的绑定形式：
			- 标量：`?age`
			- 元组：`[?foo ?bar ?baz]`
			- 集合：`[?name ...]`
			- 关系：`[[?title ?rating]]`
	- ## 嵌套限制
		- 需要注意的一点是转换函数不能嵌套。您不能写成：
			- ```clojure
			  [(f (g ?x)) ?a]
			  ```
		- 相反，您必须将中间结果绑定到临时模式变量中：
			- ```clojure
			  [(g ?x) ?t]
			  [(f ?t) ?a]
			  ```
原文:: [Chapter 4: More Queries](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-4.md)
title:: Chapter 4: More Queries 更多查询类型

- # 更多查询类型
	- 如前所述，一个 datom 是由四部分组成的元组 `[eid attr val tx]`。到目前为止，我们只询问了关于值和/或实体 ID 的问题。重要的是要记住，也可以询问关于属性和事务的问题。
	- ## 属性查询
		- 例如，假设我们想查找数据库中与人员实体关联的所有属性。我们确定 `:person/name` 是其中一个属性，但是否还有其他我们尚未见过的属性？
			- ```clojure
			  [:find ?attr
			  :where 
			  [?p :person/name]
			  [?p ?attr]]
			  ```
		- 上面的查询返回一组指向我们感兴趣属性的实体 ID。要获取实际的关键字，我们需要使用 `:db/ident` 属性来查找它们：
			- ```clojure
			  [:find ?attr
			  :where
			  [?p :person/name]
			  [?p ?a]
			  [?a :db/ident ?attr]]
			  ```
		- 这是因为属性在我们的数据库中也是实体！
	- ## 事务查询
		- 也可以运行查询来查找有关事务的信息，例如：
			- 事实是何时被断言的？
			- 事实是何时被撤销的？
			- 哪些事实是事务的一部分？
			- 等等。
		- 事务实体是 datom 向量中的第四个元素。与事务关联的唯一属性（默认情况下）是 `:db/txInstant`，这是事务提交到数据库的时间点。
		- 以下是我们如何使用第四个元素来查找"James Cameron"被设置为该人员实体名称的时间：
			- ```clojure
			  [:find ?timestamp
			  :where
			  [?p :person/name "James Cameron" ?tx]
			  [?tx :db/txInstant ?timestamp]]
			  ```
原文:: [Chapter 3: Parameterized Queries](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-3.md)
title:: Chapter 3: Parameterized Queries 参数化查询

- # 参数化查询
	- 观察这个查询：
		- ```clojure
		  [:find ?title
		  :where
		  [?p :person/name "Sylvester Stallone"]
		  [?m :movie/cast ?p]
		  [?m :movie/title ?title]]
		  ```
	- ## 输入参数
		- 如果能够复用这个查询来查找任何演员的电影标题，而不仅仅是"Sylvester Stallone"，那将会很有用。这可以通过 `:in` 子句实现，它为查询提供输入参数，类似于编程语言中函数或方法参数的作用。
		- 这是带有演员输入参数的查询：
			- ```clojure
			  [:find ?title
			  :in $ ?name
			  :where
			  [?p :person/name ?name]
			  [?m :movie/cast ?p]
			  [?m :movie/title ?title]]
			  ```
		- 这个查询接受两个参数：`$` 是数据库本身（如果没有指定 `:in` 子句，则隐式包含），`?name` 预计是某个演员的名字。
		- 上述查询的执行方式类似于 `(q query db "Sylvester Stallone")`，其中 `query` 是我们刚才看到的查询，`db` 是一个数据库值。一个查询可以有任意数量的输入。
	- ## 输入类型
		- 在上面的查询中，输入模式变量 `?name` 绑定到一个标量——在这种情况下是一个字符串。有四种不同的输入类型：标量、元组、集合和关系。
	- ## 关于数据库参数的说明
		- 等等，那个 `$` 在哪里使用？在查询中，每个数据模式实际上是一个 **5元组**，形式为：
			- ```clojure
			  [<database> <entity-id> <attribute> <value> <transaction-id>]
			  ```
		- 只是 `database` 部分是隐式的，类似于 `:in` 子句中的第一个参数。这个查询在功能上与之前的查询相同：
			- ```clojure
			  [:find ?title
			  :in $ ?name
			  :where
			  [$ ?p :person/name ?name]
			  [$ ?m :movie/cast ?p]
			  [$ ?m :movie/title ?title]]
			  ```
	- ## 元组输入
		- 元组输入写作例如 `[?name ?age]`，当您想要解构输入时可以使用。假设您有向量 `["James Cameron" "Arnold Schwarzenegger"]`，并且想使用它作为输入来查找这两个人合作的所有电影：
			- ```clojure
			  [:find ?title
			  :in $ [?director ?actor]
			  :where
			  [?d :person/name ?director]
			  [?a :person/name ?actor]
			  [?m :movie/director ?d]
			  [?m :movie/cast ?a]
			  [?m :movie/title ?title]]
			  ```
		- 当然，在这种情况下，您也可以使用两个不同的输入：
			- ```clojure
			  :in $ ?director ?actor
			  ```
	- ## 集合输入
		- 您可以使用集合解构在查询中实现一种逻辑 **或**。假设您想查找由 James Cameron **或** Ridley Scott 导演的所有电影：
			- ```clojure
			  [:find ?title
			  :in $ [?director ...]
			  :where
			  [?p :person/name ?director]
			  [?m :movie/director ?p]
			  [?m :movie/title ?title]]
			  ```
		- 在这里，模式变量 `?director` 最初绑定到"James Cameron"和"Ridley Scott"。请注意，`?director` 后面的省略号是字面量，不是省略的代码。
	- ## 关系输入
		- 关系——一组元组——是最有趣和最强大的输入类型，因为您可以将外部关系与数据库中的 datoms 进行连接。
		- 作为一个简单的例子，让我们考虑一个包含元组 `[电影标题 票房收入]` 的关系：
			- ```clojure
			  [
			  ...
			  ["Die Hard" 140700000]
			  ["Alien" 104931801]
			  ["Lethal Weapon" 120207127]
			  ["Commando" 57491000]
			  ...
			  ]
			  ```
		- 让我们使用这个数据和数据库中的数据来查找特定导演的票房收入：
			- ```clojure
			  [:find ?title ?box-office
			  :in $ ?director [[?title ?box-office]]
			  :where
			  [?p :person/name ?director]
			  [?m :movie/director ?p]
			  [?m :movie/title ?title]]
			  ```
		- 请注意，模式变量 `?box-office` 没有出现在 `:where` 子句的任何数据模式中。
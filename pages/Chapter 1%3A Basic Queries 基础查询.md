原文:: [Chapter 1: Basic Queries](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-1.md)
title:: Chapter 1: Basic Queries 基础查询

- # 基础查询
	- 我们将使用的示例数据库主要包含（但不限于）80 年代的*电影*数据。您将找到关于电影标题、发行年份、导演、演员等信息。随着教程的深入，我们将了解更多关于数据库内容和组织方式的信息。
	- ## Datomic 数据模型
		- Datomic 中的数据模型基于称为 **datoms** 的原子事实。一个 datom 是由以下四部分组成的元组：
			- 实体 ID
			- 属性
			- 值
			- 事务 ID
	- ## Datoms 示例
		- 您可以将数据库视为一个扁平的 **datoms 集合**，形式如下：
			- [<e-id>  <attribute>      <value>          <tx-id>]
			  ...
			  [ 167    :person/name     "James Cameron"    102  ]
			  [ 234    :movie/title     "Die Hard"         102  ]
			  [ 234    :movie/year      1987               102  ]
			  [ 235    :movie/title     "Terminator"       102  ]
			  [ 235    :movie/director  167                102  ]
			  ...
		- 请注意，最后两个 datom 共享相同的实体 ID，这意味着它们是关于同一部电影的事实。还要注意最后一个 datom 的值与第一个 datom 的实体 ID 相同，即 `:movie/director` 属性的值本身就是一个实体。上述集合中的所有 datom 都是在同一事务中被添加到数据库中的，因此它们共享相同的事务 ID。
	- ## 查询结构
		- 查询以关键字 `:find` 开头的向量表示，后跟一个或多个**模式变量**（以 `?` 开头的符号，例如 `?title`）。在 find 子句之后是 `:where` 子句，它限制查询只匹配给定的**数据模式**的 datoms。
	- ## 查询示例
		- 例如，这个查询查找所有具有属性 `:person/name` 且值为 `"Ridley Scott"` 的实体 ID：
			- ```clojure
			  [:find ?e
			  :where
			  [?e :person/name "Ridley Scott"]]
			  ```
	- ## 数据模式
		- 数据模式是一个部分内容被模式变量替换的 datom。查询引擎的工作是找出每个模式变量的所有可能值，并返回在 `:find` 子句中指定的那些值。
	- ## 通配符和省略
		- 符号 `_` 可以用作通配符，用于忽略数据模式中您不关心的部分。您还可以省略数据模式中的尾部值。因此，之前的查询等同于下一个查询，因为我们忽略了 datoms 的事务部分：
			- ```clojure
			  [:find ?e
			  :where
			  [?e :person/name "Ridley Scott" _]]
			  ```
-
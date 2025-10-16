原文:: [Chapter 8: Rules](https://github.com/jonase/learndatalogtoday/blob/master/resources/chapters/chapter-8.md)
title:: Chapter 8: Rules 规则

- # 规则
	- 在本教程中，我们多次不得不编写以下三行重复的查询代码：
		- ```clojure
		  [?p :person/name ?name]
		  [?m :movie/cast ?p]
		  [?m :movie/title ?title]
		  ```
	- ## 规则定义
		- **规则**是 Datalog 中的抽象手段。您可以将查询中可重用的部分抽象为规则，给它们起有意义的名称，并忘记实现细节，就像在您喜欢的编程语言中使用函数一样。让我们为上面的三行代码创建一个规则：
			- ```clojure
			  [(actor-movie ?name ?title)
			  [?p :person/name ?name]
			  [?m :movie/cast ?p]
			  [?m :movie/title ?title]]
			  ```
		- 第一个向量称为规则的*头部*，其中第一个符号是规则的名称。规则的其余部分称为主体。
		- 可以使用 `(...)` 或 `[...]` 来包围它，但通常使用 `(...)` 来帮助区分规则的头部和主体，以及规则调用和普通数据模式。
	- ## 规则的多向性
		- 您可以将规则视为一种函数，但请记住这是逻辑编程，因此我们可以使用相同的规则来：
			- 给定演员姓名查找电影标题，和
			- 给定电影标题查找演员姓名。
		- 换句话说，我们可以在 `(actor-movie ?name ?title)` 中同时使用 `?name` 和 `?title` 作为输入和输出。如果我们不提供任何值，我们将得到数据库中所有可能的组合。如果我们提供一个或两个值，它将按预期约束查询返回的结果。
	- ## 规则使用
		- 要使用上述规则，您只需编写规则的头部而不是数据模式。任何已有绑定值的变量将作为输入，其余变量将作为输出。
		- 查找某部电影演员的查询，之前我们必须写成：
			- ```clojure
			  [:find ?name
			  :where
			  [?p :person/name ?name]
			  [?m :movie/cast ?p]
			  [?m :movie/title "The Terminator"]]
			  ```
		- 现在变为：
			- ```clojure
			  [:find ?name
			  :in $ %
			  (actor-movie ?name "The Terminator")]
			  ```
	- ## 规则集合
		- `:in` 子句中的 `%` 符号代表规则。您可以编写任意数量的规则，将它们收集到向量中，并像任何其他输入一样传递给查询引擎：
			- ```clojure
			  [[(rule-a ?a ?b)
			   ...]
			  [(rule-b ?a ?b)
			   ...]
			  ...]
			  ```
		- 您可以在规则主体中使用[数据模式](/chapter/2)、[谓词](/chapter/5)、[转换函数](/chapter/6)和其他规则的调用。
	- ## 规则与逻辑或
		- 规则也可以用作编写逻辑 OR 查询的另一个工具，因为相同的规则名称可以使用多次：
			- ```clojure
			  [[(associated-with ?person ?movie)
			   [?movie :movie/cast ?person]]
			  [(associated-with ?person ?movie)
			   [?movie :movie/director ?person]]]
			  ```
		- 后续的规则定义只会在前面的规则不满足时使用。
		- 使用这个规则，我们可以非常轻松地找到导演和演员：
			- ```clojure
			  [:find ?name
			  :in $ %
			  :where
			  [?m :movie/title "Predator"]
			  (associated-with ?p ?m)
			  [?p :person/name ?name]]
			  ```
	- ## 递归规则
		- 鉴于规则可以包含对其他规则的调用，如果一个规则调用自身会发生什么？事实证明会发生有趣的事情，但让我们在练习中找出答案。
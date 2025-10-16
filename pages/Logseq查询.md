原文:: [Logseq查询](https://docs.logseq.com/#/page/queries)

- # 简单查询
	- 也称为简单查询
	- ## 什么是"查询"？
		- 查询用于从您的知识库和外部世界（将来）提出问题。
			- [:div [:img {:src "https://cdn.logseq.com/%2F5ff0a01d-47d4-487d-b346-4a43ded21ad02020_12_29_photo-1444703686981-a3abbc4d4fe3.jpeg?Expires=4762830816&Signature=h~yT-Tq1VtBtEm09Z78eT5kkEbQGUVG-VBEDuGLgykW8vb~AkZNuoRNmwL-fcHgnG8HdYBhqXeJowN9q3my4UN1bxiJtAXl0dAEjmWAqpbedH9PPdyz2tZXcuPxwdk5wICFLrB~0VWMwV02LFZEKkgPYGhkUU8oakBphifgvTdYPKLQG95FTJh9kg7GhV5ZCc1Q3JrOlLGG2fuUObf1opScwbNbEdsQStO8Ou12AaTPccAmpxAJVuut-jZ9pRvdsa00X962QD9c67BEw1SfhKEcChNIbdp~44ltuRj1Bvc1Bs2ezKupQ1sWFD5BG97UEA7GuOyANjPC331ShW8aHSQ__&Key-Pair-Id=APKAJE5CCD6X7MP6PTEA"}]]
			- [:div.text-sm "By " [:a {:href "https://unsplash.com/photos/oMpAz-DN-9I" :target "_blank"} "Greg Rakozy"]]
	- ## 如何编写查询？
		- 有两种类型的查询：
			- 1. 使用 `{{query }}` 的简单查询，格式如下：
				- ```
				  {{query 您要查找的内容}}
				  ```
				- 您可以输入 `/query` 来创建简单查询。
			- 2. [[Logseq高级查询]]
	- ## 查询操作符
		- 这三个操作符可以应用于任何查询过滤器周围。
		- **and**
			- 示例：
				- ```
				  (and [[页面1]] [[页面2]])
				  ```
				- ```
				  (and (task now later done) [[页面]])
				  ```
		- **or**
			- 示例：
				- ```
				  (or [[页面1]] [[页面2]])
				  ```
		- **not**
			- 示例：
				- ```
				  (not [[页面1]] [[页面2]])
				  ```
	- ## 查询过滤器
		- 大多数过滤器适用于块。一些过滤器仅适用于页面。
		- 以下仅适用于页面的过滤器不能与块过滤器混合使用：`page`、`page-property`、`page-tags` 和 `all-page-tags`。
		- **between**
			- 格式 `(between start end)` 仅支持日记页面上的块。
			- 有几个内置符号：
				- 1. `today|yesterday|tomorrow|now`
				- 2. `+|-` 数字 `y|m|w|d|h|min`
			- 示例：
				- ```
				  (between -7d +7d)
				  ```
				- ```
				  (between -2w today)
				  ```
		- **page**
			- 示例：[[questions]]
			- ```
			  {{query((page "term/alias"))}}
			  ```
		- **property** [[属性]]
			- 此过滤器匹配属性值中的任何页面或标签。对于示例 `type:: [[book]]`，`(property type book)` 将匹配。对于示例 `description:: 我喜欢这本 #book 和 #movie`，`(property description book)` 或 `(property description movie)` 将匹配。但是，`(property description liked)` 不会匹配，因为 "liked" 不是页面或标签。
			- 示例：
				- ```
				  {{query((property type book))}}
				  ```
		- **全文查询**
			- 示例：
		- **task**（曾经是 `todo`）
			- 示例：
				- ```
				  (task now)
				  ```
				- ```
				  (task now later)
				  ```
		- **priority**
			- 示例：
				- ```
				  (priority a)
				  ```
				- ```
				  (priority a b c)
				  ```
		- **page-property**
			- 示例：
				- ```
				  {{query((page-property related "Block embed"))}}
				  ```
		- **page-tags**
			- 示例：
				- ```
				  {{query((page-tags embed))}}
				  ```
		- **all-page-tags**
			- 示例：
				- ```
				  {{query((all-page-tags))}}
				  ```
		- **sort-by**
			- 此过滤器为块或页面提供默认排序。请注意，`created-at` 和 `updated-at` 仅适用于页面。
			- 格式：`(sort-by 属性名称 顺序)` 或 `(sort-by 属性名称)`
			- `key`：可以是任何用户属性以及内置属性 `created-at` 和 `updated-at`。
			- `order`：`desc` 或 `asc`，省略表示 `desc`。
			- ```
			  (and (task now later) (sort-by created-at desc))
			  ```
	- ## 更多查询示例
		- 1. 查找包含页面 "tag1" 的块
			- ```
			  {{query [[tag1]]}}
			  ```
			- ```
			  {{query([[tag1]])}}
			  ```
		- 2. 查找同时包含 `tag1` 和 `tag2` 的块
			- ```
			  {{query (and [[tag1]] [[tag2]])}}
			  ```
			- ```
			  {{query((and [[tag1]] [[tag2]]))}}
			  ```
		- 3. 查找包含 `tag1` 或 `tag2` 的块
			- ```
			  {{query (or [[tag1]] [[tag2]])}}
			  ```
			- ```
			  {{query((or [[tag1]] [[tag2]]))}}
			  ```
		- 4. 查找包含 `tag2` 但不包含 `tag1` 的块
			- ```
			  {{query (and [[tag2]] (not [[tag1]]))}}
			  ```
			- ```
			  {{query((and [[tag2]] (not [[tag1]])))}}
			  ```
		- 5. 查找在 [[2020年12月5日]] 到 [[2020年12月7日]] 之间创建的日记块
			- ```
			  {{query (between [[Dec 5th, 2020]] [[Dec 7th, 2020]] )}}
			  ```
			- ```
			  {{query((between [[Dec 5th,2020]] [[Dec 7th,2020]] ))}}
			  ```
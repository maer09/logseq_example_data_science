原文:: [Logseq高级查询](https://docs.logseq.com/#/page/advanced%20queries)

- # 高级查询
	- 高级查询使用 [Datalog](https://en.wikipedia.org/wiki/Datalog) 编写，并查询 [Datascript](https://github.com/tonsky/datascript) 数据库。
	- ## 介绍
	- ## 高级查询结构
		- 高级查询格式如下：
			- ```clojure
			  {:title  [:h2 "您的查询标题"]
			  :query  [:find (pull ?b [*])
			           :where ...]
			  :inputs [...]
			  :view (fn [query-result] [:div ...]) ;; 或来自 config.edn 的 :keyword
			  :result-transform (fn [query-result] ...) ;; 或来自 config.edn 的 :keyword
			  :collapsed? true
			  :group-by-page? true
			  :remove-block-children? true
			  :rules [...]}
			  ```
		- | 名称 | 描述 | 默认值 | 是否可选 |
		  |---|---|---|---|
		  | title | 查询标题，支持 hiccup | | 是 |
		  | query | datascript 查询或简单查询 | | 否 |
		  | inputs | 查询输入，可以是多个值 | | 是 |
		  | view | 函数或关键字 | | 是 |
		  | collapsed? | 是否折叠结果 | false | 是 |
		  | result-transform | 函数或关键字 | | 是 |
		  | rules | 应用于查询的规则列表 | | 是 |
		  | group-by-page? | 按页面分组结果，仅适用于列表视图 | true | 是 |
		  | remove-block-children? | 移除作为结果子项的结果，见下文。仅适用于块查询。 | true | 是 |
	- ## 查询提示
		- ### 查询选项
			- #### remove-block-children?
				- 当此选项为 true 时，如果子块已作为父块的子项显示，则不单独返回子块。
					- 这是默认设置，这样子结果不会在视觉上多次出现并混淆用户。
				- 当此选项为 false 时，返回父块及其所有子项，以及也匹配查询条件的子块。
					- 这仅在属性 group-by-page? 设置为 false 时适用。
				- 仅适用于返回块的查询。
		- ### 查询输入
			- 这些是查询 `:inputs` 键的特殊值：
			- #### 特殊页面和块输入
				- `:current-page` - 用户当前所在页面的规范化、小写名称。
				- `:query-page` - 查询所在页面的规范化、小写名称。当查询要显示在嵌入页面中且用户不希望查询更改页面时，这很有用。
				- `:current-block` - 当前块的 `:db/id`。
				- `:parent-block` - 父块的 `:db/id`
			- #### 特殊日期输入
				- 描述：用于查询相对于今天日期的日记页面或块
				- `:today` - 今天的日期。
				- `:yesterday` - 昨天的日期
				- `:tomorrow` - 明天的日期
				- `:right-now-ms` - 当前时间的时间戳
			- #### 相对日期输入
				- 描述：用于查询相对于特定日期的日记页面或块
				- 相对日期查询由 3 部分组成：方向（`+` 或 `-`）、数量（任意数字 `X`）和单位（`d` 表示天，`w` 表示周，`m` 表示月，`y` 表示年）。
					- `:+200d` - 未来 200 天
					- `:-11w` - 过去 11 周
					- `:+1m` - 未来 1 个月
					- `:-2y` - 过去 2 年
				- `:-Xd` - 今天之前 X 天的日期
				- `:-Xw` - 今天之前 X 周的日期
				- `:-Xm` - 今天之前 X 个月的日期
				- `:-Xy` - 今天之前 X 年的日期
				- `:+Xd` - 今天之后 X 天的日期
				- `:+Xw` - 今天之后 X 周的日期
				- `:+Xm` - 今天之后 X 个月的日期
				- `:+Xy` - 今天之后 X 年的日期
			- #### 相对时间戳输入
				- 描述：用于查询使用毫秒时间戳的块属性，例如 `:block/created-at`
				- 相对时间戳输入可以通过向任何相对日期输入添加**时间后缀**来创建。多个**时间后缀**不能组合。支持的**时间后缀**如下：
					- `-start` - 返回查询日期的开始时间，返回 00:00:00.000 的时间戳。
						- `:+1d-start` 将返回今晚午夜 00:00:00.000 的毫秒时间戳
						- `:-1d-start` 将返回前天午夜 00:00:00.000 的毫秒时间戳
						- 这在功能上等同于**时间后缀** `-00`、`-0000`、`-000000` 和 `-000000000`
					- `-end` - 返回查询日期的结束时间，返回 23:59:59:999 的时间戳。
						- `:+1d-end` 将返回明天晚上午夜前 23:59:59.999 的毫秒时间戳
						- `:-1d-end` 将返回昨晚午夜前 23:59:59.999 的毫秒时间戳
						- 这在功能上等同于**时间后缀** `-235959999`
					- `-HH` - 查询日期的特定小时，使用 24 小时制。
						- `:+1d-14` 将返回明天下午 2:00:00.000 的毫秒时间戳
						- `:-2w-00` 将返回 14 天前上午 00:00:00.000 的毫秒时间戳
						- `:+1m-23` 将返回一个月后今天下午 11:00:00.000 的毫秒时间戳
					- `-HHMM` - 查询日期的特定小时和分钟，使用 24 小时制。
						- `:+1d-1430` 将返回明天下午 2:30:00.000 的毫秒时间戳
						- `:-2w-0000` 将返回 14 天前上午 00:00:00.000 的毫秒时间戳
						- `:+1m-2359` 将返回一个月后今天下午 11:59:00.000 的毫秒时间戳
					- `-HHMMSS` - 查询日期的特定小时、分钟和秒，使用 24 小时制。
						- `:+1d-143015` 将返回明天下午 2:30:15.000 的毫秒时间戳
						- `:-2w-000000` 将返回 14 天前上午 00:00:00.000 的毫秒时间戳
						- `:+1m-235959` 将返回一个月后今天下午 11:59:59.000 的毫秒时间戳
					- `-HHMMSSmmm` - 查询日期的特定小时、分钟、秒和毫秒，使用 24 小时制。
						- `:+1d-143015777` 将返回明天下午 2:30:15.777 的毫秒时间戳
						- `:-2w-000000000` 将返回 14 天前上午 00:00:00.000 的毫秒时间戳
						- `:+1m-235959999` 将返回一个月后今天下午 11:59:59.999 的毫秒时间戳
					- `-ms` - 当查询过去的日期时，返回时间戳 00:00:00.000，当查询未来的日期时，返回时间戳 23:59:59.999。
						- `:-1d-ms` 将返回前天午夜 00:00:00.000 的时间戳。
							- 功能上等同于 `:-1d-start`
						- `:+1d-ms` 将返回明天晚上午夜前 23:59:59.999 的时间戳。
							- 功能上等同于 `:+1d-end`
				- 需要注意的是，大多数**时间后缀**（除了 `-ms` 之外的所有）都可以与 `:today` 特殊日期组合使用。
					- `:today-start` - 返回今天 00:00:00.000 的时间戳
					- `:today-end` - 返回今天 23:59:59.000 的时间戳
					- `:today-HH` - 返回今天 HH:00:00.000 的时间戳
					- `:today-HHMM` - 返回今天 HH:MM:00.000 的时间戳
					- `:today-HHMMSS` - 返回今天 HH:MM:SS.000 的时间戳
					- `:today-HHMMSSmmm` - 返回今天 HH:MM:SS.mmm 的时间戳
			- #### 已弃用的输入
				- 以前我们支持基本查询和高级查询之间的不同输入。这些现在已经统一，但是我们暂时仍然支持以下查询。如果您正在使用以下任何内容，请将它们升级到每个项目提到的新语法
				- `:Xd` - 今天之前 X 天的日期。**新语法：** `:-Xd`
				- `:Xd-before` - 今天之前 X 天的日期。**新语法：** `:-Xd`
				- `:Xd-after` - 今天之后 X 天的日期。**新语法：** `:+Xd`
				- `:Xd-before-ms` - X 天前今天的时间戳。**新语法：** `:-Xd-ms`
				- `:Xd-after-ms` - X 天后今天的时间戳。**新语法** `:+Xd-ms`
				- `:start-of-today-ms` - 今天开始的时间戳。**新语法** `:today-start`
				- `:end-of-today-ms` - 今天结束的时间戳。**新语法** `:today-end`
	- ## 查询示例
		- 1. 获取所有任务
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "All tasks"
			  :query [:find (pull ?b [*])
			          :where
			          [?b :block/marker _]]}
			  #+END_QUERY
			  ```
		- 2. 获取所有带有"project"标签的任务
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "All blocks with tag project"
			  :query [:find (pull ?b [*])
			          :where
			          [?p :block/name "project"]
			          [?b :block/refs ?p]]}
			  #+END_QUERY
			  ```
		- 3. 过去 7 天中带有"datalog"页面引用的块
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "Journal blocks in last 7 days with a page reference of datalog"
			  :query [:find (pull ?b [*])
			  :in $ ?start ?today ?tag
			  :where
			  (between ?b ?start ?today)
			  (page-ref ?b ?tag)]
			  :inputs [:-7d :today "datalog"]}
			  #+END_QUERY
			  ```
		- 4. 所有 TODO 任务
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "TODO tasks"
			  :query [:find (pull ?b [*])
			          :where
			          (task ?b #{"TODO"})]}
			  #+END_QUERY
			  ```
		- 5. 在 front matter 中指定的所有标签（tags: tag1, tag2）
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "All page tags"
			  :query [:find ?tag-name
			         :where
			         [?tag :block/name ?tag-name]]
			  :view (fn [tags]
			       [:div
			        (for [tag (flatten tags)]
			          [:a.tag.mr-1 {:href (str "#/page/" tag)}
			           (str "#" tag)])])}
			  #+END_QUERY
			  ```
		- 6. 所有带有"programming"标签的页面
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "All pages have a *programming* tag"
			  :query [:find ?name
			        :in $ ?tag
			        :where
			        [?t :block/name ?tag]
			        [?p :block/tags ?t]
			        [?p :block/name ?name]]
			  :inputs ["programming"]
			  :view (fn [result]
			        [:div.flex.flex-col
			         (for [page result]
			           [:a {:href (str "#/page/" page)} (clojure.string/capitalize page)])])}
			  #+END_QUERY
			  ```
		- 7. 获取所有具有"type"属性且值为"programming_lang"的块
			- ```clojure
			  #+BEGIN_QUERY
			  {:title [:h2 "Programming languages list"]
			  :query [:find (pull ?b [*])
			          :where
			          (property ?b :type "programming_lang")]}
			  #+END_QUERY
			  ```
		- 8. 使用当前页面标记的 TODO 任务
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "本页待办"
			   :query [:find (pull ?b [*])
			           :in $ ?current-page
			           :where
			           [?p :block/name ?current-page]
			           [?b :block/page ?p]  ; 关键修正：使用 :block/page 而非 :block/refs
			           (task ?b #{"NOW" "LATER" "TODO" "DOING"})]
			   :inputs [:current-page]}
			  #+END_QUERY
			  ```
		- 9. 过去 2 周的活动任务
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "🟢 ACTIVE"
			   :query [:find (pull ?b [*])
			           :in $ ?start ?today
			           :where
			           (task ?b #{"NOW" "DOING"})
			           (between ?b ?start ?today)]
			   :inputs [:-2w :today]
			   :result-transform (fn [result]
			                       (sort-by (fn [h]
			                                  (get h :block/priority "Z")) result))
			   :collapsed? false}
			  #+END_QUERY
			  ```
		- 10. 引用过去截止日期的任务
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "⚠️ OVERDUE"
			   :query [:find (pull ?b [*])
			           :in $ ?start ?today
			           :where
			           (task ?b #{"NOW" "LATER" "TODO" "DOING"})
			           (between ?b ?start ?today)]
			   :inputs [:-56d :today]
			   :collapsed? false}
			  #+END_QUERY
			  ```
		- 11. 引用未来 10 天内截止日期的任务
			- ```clojure
			  #+BEGIN_QUERY
			     {:title "📅 NEXT"
			   :query [:find (pull ?b [*])
			           :in $ ?start ?next
			           :where
			           (task ?b #{"NOW" "LATER" "TODO" "DOING"})
			           (between ?b ?start ?next)]
			   :inputs [:today :+10d]
			   :collapsed? false}
			  #+END_QUERY
			  ```
		- 12. 上周仍未完成的任务（可能很快会延迟！）
			- ```clojure
			  #+BEGIN_QUERY
			    {:title "🟠 SLIPPING"
			   :query [:find (pull ?b [*])
			           :in $ ?start ?today
			           :where
			           (task ?b #{"NOW" "LATER" "TODO" "DOING"})
			           (between ?b ?start ?today)]
			   :inputs [:-7d :today]
			   :result-transform (fn [result]
			                       (sort-by (fn [h]
			                                  (get h :block/created-at)) result))
			   :collapsed? true}
			  #+END_QUERY
			  ```
		- 13. 创建超过 1 周但不到 2 个月且仍未完成的任务
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "🔴 STALLED"
			   :query [:find (pull ?b [*])
			           :in $ ?start ?today
			           :where
			           (task ?b #{"NOW" "LATER" "TODO" "DOING"})
			           (between ?b ?start ?today)]
			   :inputs [:-2m :-1w]
			   :result-transform (fn [result]
			                       (sort-by (fn [h]
			                                  (get h :block/created-at)) result))
			   :collapsed? true}
			  ]}
			  #+END_QUERY
			  ```
		- 14. 未来 7 天的截止日期或计划
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "next 7 days' deadline or schedule"
			   :query [:find (pull ?block [*])
			           :in $ ?start ?next
			           :where
			           (or
			             [?block :block/scheduled ?d]
			             [?block :block/deadline ?d])
			           [(> ?d ?start)]
			           [(< ?d ?next)]]
			   :inputs [:today :+7d]
			   :collapsed? false}
			  #+END_QUERY
			  ```
		- 15. 使用规则作为输入的查询
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "Blocks containing TODO that are not tasks"
			  :query [:find (pull ?b [*])
			          :in $ ?query %
			          :where
			          (block-content ?b ?query)
			          (not-task ?b)]
			          :inputs ["TODO"
			                   [[(not-task ?b)
			                     (not [?b :block/marker _])]]]}
			  #+END_QUERY
			  ```
		- 16. 通过 :rules 使用规则的查询
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "Blocks that start with an https link"
			  :query [:find (pull ?b [*])
			          :in $ %
			          :where (starts-with ?b "https://")]
			  :rules [[(starts-with ?b ?substr)
			          [?b :block/content ?content]
			          [(clojure.string/starts-with? ?content ?substr)]]]}
			  #+END_QUERY
			  ```
		- 17. 使用简单查询的查询
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "DOING tasks with priority A"
			  :query (and (todo DOING) (priority A))
			  :collapsed? true}
			  #+END_QUERY
			  ```
		- 18. 使用 :current-block 输入的查询
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "Get children blocks of current query block"
			  :inputs [:current-block]
			  :query  [:find (pull ?b [*])
			  :in $ ?current-block
			  :where [?b :block/parent ?current-block]]}
			  #+END_QUERY
			  ```
		- 19. 聚合查询
			- ```clojure
			  #+BEGIN_QUERY
			  {:title "Count number of blocks in the current page"
			  :query [:find (count ?b)
			          :in $ ?current-page
			          :where
			          [?p :block/name ?current-page]
			          [?b :block/page ?p]]
			  :inputs [:current-page]}
			  #+END_QUERY
			  ```
	- ## 附加链接
		- 对于初学者用户
			- https://qwxlea.github.io/#/page/datalog%2Fintro%20to%20datalog - 适合初学者的 datalog 介绍
			- [[Learn Datalog Today]] - 用户友好的交互式 datalog 教程
			- https://mschmidtkorth.github.io/logseq-msk-docs/#/page/queries%2Fadvanced%20queries%2Ftutorial - 高级查询逐行解释
			- https://max-datom.com/ - 有趣、交互式的 datalog 教程
			- https://bgrolleman.gitlab.io/logseq_publish_toolsontech/#/page/logseq%2Fadvanced%20queries - 关于高级查询的一些有用提示
			- https://mschmidtkorth.github.io/logseq-msk-docs/#/page/queries%2Fadvanced%20queries - 更多关于高级查询的有用提示
		- 对于高级用户（即工程师）
			- https://siferiax.github.io/#/page/logseq%2Fadvanced%20queries - 更高级概念的查询参考
			- [Datomic 查询文档](https://docs.datomic.com/query.html) - Datomic Datalog 方言的详尽参考。很好地解释了大多数 datalog 概念
			- https://nextjournal.com/try/learn-xtdb-datalog-today/learn-xtdb-datalog-today - 面向工程师的交互式 datalog 教程
			- [Datascript 的介绍文档](https://github.com/tonsky/datascript/wiki/Getting-started)
			- [Logseq 的数据库模式](https://github.com/logseq/logseq/blob/master/deps/db/src/logseq/db/schema.cljs)
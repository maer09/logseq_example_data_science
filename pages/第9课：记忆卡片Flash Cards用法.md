- **FlashCard记忆卡片使用技巧**：
	- **给card打标签以后**，可以在全局记忆卡片或者`{{cards}}`的Block中直接输入标签的文字，从而达到获取带有该标签的卡片，起到卡片分类效果。比如，如果标签是`#rust闭包`的话，获取卡片分类的写法如下：
		- 全局记忆卡片：在Switch To中搜索“rust闭包”
		  logseq.order-list-type:: number
		- `{{cards}}`块写法：`{{cards rust闭包}}`
		  logseq.order-list-type:: number
	- 或者可以按照Page获取该Page下的所以记忆卡片：
		- 全局记忆卡片：在Switch To中输入`[[《Rust语言圣经》4.2. 函数式编程: 闭包、迭代器]]`，需要把双中括号带上。
		  logseq.order-list-type:: number
		- `{{cards}}`块写法：``{{cards [[《Rust语言圣经》4.2. 函数式编程: 闭包、迭代器]]}}``
		  logseq.order-list-type:: number
	- [善用 Logseq 复盘每周 DailyLog 笔记](https://sspai.com/post/92446)
		- > 借助 card 命令实现分标签复习
		  `{{cards (and "日记/新知" "areas/生活常识")}} `，这段命令的意思是：使用同时包含「card」「日记/新知」「areas/生活常识」三个标签的 Block 生成卡片并复习。
- 比如对指定标签的卡片查询：
  {{cards Logseq概念}}
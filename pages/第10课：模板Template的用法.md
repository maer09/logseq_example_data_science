- **模板定义及查询所有模板**：[[templates]]
- # 模板
	- 平台：除 [[发布网页]] 外的 [[所有平台]]
	- 您可以将一个块及其子块作为模板以供重复使用。
	- ## 创建模板示例
		- 例如，让我们创建一个会议笔记模板块以供重复使用：
			- MEETING TITLE
			  author:: logseq
			  project:: to-be-filled
			  tag:: to-be-filled
			  template:: meeting
				- <%today%>
				- [[Meeting Tasks]]
					-
					-
					-
				- discussion
				- related notes of same project
				  {{query (property project change-me-later)}}
	- ## 创建模板的两种方法
		- 1. 您可以右键单击块点并点击"制作模板"来为其命名：
			- ![template_1621928689810_0.gif](../assets/template_1621928689810_0_1760696995412_0.gif)
		- 2. 或者您可以直接添加 `template` 的[[属性]]及其名称：
			- ![template2_1621928922947_0.gif](../assets/template2_1621928922947_0_1760697025096_0.gif)
	- ## 使用模板
		- 要使用模板，只需输入 `/Template` 命令并选择模板名称：
			- ![template3.gif](../assets/template3_1621929392325_0.gif){:height 506, :width 773}
	- ## 其他学习资源
		- [[Cobblebot]] 贡献了这个精彩的[论坛教程](https://discuss.logseq.com/t/templates-how-to-create-edit-and-insert/200)
		- [[OneStutteringMind]] 的这个很棒的视频也展示了如何使用模板（请注意此视频中的属性语法不再使用，请查看[[属性]]了解最新语法）
			- {{youtube(https://www.youtube.com/watch?v=l4keRsRFnuc)}}
	- ## [[动态变量]]支持
		- **注意：** [[宏]]也支持动态变量
		- **语法：** `<% 某内容 %>`
		- **支持的变量：**
			- `today` => `[[今天的日记页面]]`
			- `yesterday` => `[[昨天的日记页面]]`
			- `tomorrow` => `[[明天的日记页面]]`
			- `time` => `当前时间`，例如 22:44
			- `current page` => `[[当前页面]]`
			- [自然语言日期](https://github.com/wanasit/chrono)
			  `Last Friday` => `[[2021年2月12日]]`
				- > - 今天、明天、昨天、上周五等
					- 2013年8月17日 - 2013年8月19日
					- 本周五 13:00 - 16.00
					- 5天前
					- 2周后
					- 2013年8月17日周六 18:40:39 GMT+0900 (JST)
					- 2014-11-30T08:15:30-05:30
					  示例来自 https://github.com/wanasit/chrono
	- ## 模板包含父级设置
		- ```
		  template-including-parent:: false
		  ```
		  是一个模板属性，用于指示是否包含所选块模板的顶级内容
		- 示例：
			- 我默认包含在 template-example-1 中
			  template:: template-example-1
				- line1
					- line2
			- 由于 template-including-parent 设置，我不被包含
			  template:: template-example-2
			  template-including-parent:: false
				- line1
					- line2
	- ## 待办事项
		- TODO 整理此页面 #docs
原文:: [Basic Syntax | The Markdown elements outlined in the original design document.](https://www.markdownguide.org/basic-syntax/)

- # 基本语法
- ## 概览
	- 几乎所有的Markdown应用程序都支持原始Markdown设计文档中概述的基本语法。Markdown处理器之间存在细微的变异和差异 - 这些差异会在可能的地方内联标注。
- ## 标题
	- 要创建标题，在单词或短语前添加数字符号（`#`）。使用的数字符号数量应与标题级别相对应。例如，要创建三级标题（`<h3>`），使用三个数字符号（例如，`### 我的标题`）。
	- ### Markdown
	- ### 渲染输出
		- `# Heading level 1`
		- Heading level 1
		- ================
		- `## Heading level 2`
		- Heading level 2
		- ---------------
		- `### Heading level 3`
		- ### Heading level 3
		- `#### Heading level 4`
		- #### Heading level 4
		- `##### Heading level 5`
		- ##### Heading level 5
		- `###### Heading level 6`
		- ###### Heading level 6
	- ### 标题最佳实践
		- Markdown应用程序在处理数字符号（`#`）与标题名称之间的缺失空格时意见不一。为了兼容性，始终在数字符号与标题名称之间留一个空格。
		- ✅ 这样做
			- `# 这是一个标题`
		- ❌ 不要这样做
			- `#这是一个标题`
		- 你还应该在标题前后留空行以确保兼容性。
		- ✅ 这样做
			- `尝试在标题前留一个空行...      # 标题      ...和在标题后留一个空行。`
		- ❌ 不要这样做
			- `没有空行，这可能看起来不对。   # 标题   不要这样做！`
- ## 段落
	- 要创建段落，使用空行来分隔一行或多行文字。
	- ### Markdown
		- `I really like using Markdown.      I think I'll use it to format all of my documents from now on.`
	- ### 渲染输出
		- I really like using Markdown.
		- I think I'll use it to format all of my documents from now on.
	- ### 段落最佳实践
		- 除非[段落位于列表中](/basic-syntax/#paragraphs)，否则不要用空格或制表符缩进段落。
		- **注意：** 如果您需要在输出中缩进段落，请参见如何[缩进（制表符）](/hacks/#indent-tab)一节。
		- ✅ 这样做
			- `不要在你的段落前放置制表符或空格。      保持行左对齐，像这样。      `
		- ❌ 不要这样做
			- `这可能会导致意外的格式问题。        不要在段落前添加制表符或空格。`
- ## 换行
	- 要创建换行符或新行（`<br>`），在行尾添加两个或更多空格，然后按回车。
	- ### Markdown
		- `This is the first line.   And this is the second line.`
	- ### 渲染输出
		- This is the first line.
		  And this is the second line.
	- ### 换行最佳实践
		- 您可以在几乎每个Markdown应用程序中使用两个或更多空格（通常称为"尾随空格"）来实现换行，但这存在争议。在编辑器中很难看到尾随空格，而且许多人无意识或有意地在每个句子后都打两个空格。由于这个原因，您可能需要使用其他方法来实现换行。如果您的Markdown应用程序[支持HTML](/basic-syntax/#html)，您可以使用`<br>` HTML标签。
		- 为了兼容性，在行尾使用尾随空格或`<br>` HTML标签。
		- 我不推荐另外两种选项。CommonMark和其他几种轻量级标记语言允许您在行尾输入反斜杠（`\`），但并非所有Markdown应用程序都支持此功能，因此从兼容性角度来看这不是一个好选择。而且至少有几种轻量级标记语言不需要在行尾添加任何内容 - 只需按回车键就会创建换行符。
		- ✅ 这样做
			- `第一行后有两个空格。   下一行。      第一行后有HTML标签。<br>   下一行。      `
		- ❌ 不要这样做
			- `第一行后有反斜杠。\\   下一行。      第一行后没有任何内容。   下一行。      `
- ## 强调
	- 您可以通过使文字加粗或斜体来添加强调。
	- ### 加粗
		- 要使文字加粗，在单词或短语前后各添加两个星号或下划线。要使单词中间加粗以强调，在字母周围添加两个星号但不留空格。
	- ### Markdown及渲染输出
		- `I just love **bold text**.`
		- I just love **bold text**.
		- `I just love __bold text__.`
		- I just love **bold text**.
		- `Love**is**bold`
		- Love**is**bold
	- #### 加粗最佳实践
		- Markdown应用程序在处理单词中间的下划线时意见不一。为了兼容性，使用星号来使单词中间加粗以强调。
		- ✅ 这样做
		- ❌ 不要这样做
			- `Love**is**bold`
			- `Love__is__bold`
	- ### 斜体
		- 要使文字斜体化，在单词或短语前后各添加一个星号或下划线。要使单词中间斜体化以强调，在字母周围添加一个星号但不留空格。
	- ### Markdown及渲染输出
		- `Italicized text is the *cat's meow*.`
		- Italicized text is the _cat's meow_.
		- `Italicized text is the _cat's meow_.`
		- Italicized text is the _cat's meow_.
		- `A*cat*meow`
		- A_cat_meow
	- #### 斜体最佳实践
		- Markdown应用程序在处理单词中间的下划线时意见不一。为了兼容性，使用星号来使单词中间斜体化以强调。
		- ✅ 这样做
		- ❌ 不要这样做
			- `A*cat*meow`
			- `A_cat_meow`
	- ### 加粗和斜体
		- 要同时使用加粗和斜体来强调文字，在单词或短语前后各添加三个星号或下划线。要使单词中间加粗和斜体化以强调，在字母周围添加三个星号但不留空格。
	- ### Markdown及渲染输出
		- `This text is ***really important***.`
		- This text is _**really important**_.
		- `This text is ___really important___.`
		- This text is _**really important**_.
		- `This text is __*really important*__.`
		- This text is _**really important**_.
		- `This text is **_really important_**.`
		- This text is _**really important**_.
		- `This is really***very***important text.`
		- This is really_**very**_important text.
	- **注意：** 根据您使用的Markdown处理器，`em`和`strong`标签的顺序可能会颠倒。
	- #### 加粗和斜体最佳实践
		- Markdown应用程序在处理单词中间的下划线时意见不一。为了兼容性，使用星号来使单词中间加粗和斜体化以强调。
		- ✅ 这样做
			- `This is really***very***important text.`
		- ❌ 不要这样做
			- `This is really___very___important text.`
- ## 引用
	- 要创建引用，在段落前添加`>`。
	- > Dorothy followed her through many of her castle's beautiful rooms.
	- 渲染输出看起来像这样：
	- > Dorothy followed her through many of her castle's beautiful rooms.
	- ### 多段落引用
		- 块引用可以包含多个段落。在段落之间的空行上添加`>`。
	- > Dorothy followed her through many of her castle's beautiful rooms.
	- >
	  > The Witch bade her clean the pots and kettles and sweep the floor and keep the fire fed with wood.
	- 渲染输出看起来像这样：
	- > Dorothy followed her through many of her castle's beautiful rooms.
	  > 
	  > The Witch bade her clean the pots and kettles and sweep the floor and keep the fire fed with wood.
	- ### 嵌套引用
		- 引用可以嵌套。在您想要嵌套的段落前添加`>>`。
	- > Dorothy followed her through many of her castle's beautiful rooms.
	- >
	  >> The Witch bade her clean the pots and kettles and sweep the floor and keep the fire fed with wood.
	- 渲染输出看起来像这样：
	- > Dorothy followed her through many of her castle's beautiful rooms.
	  > 
	  > > The Witch bade her clean the pots and kettles and sweep the floor and keep the fire fed with wood.
	- ### 包含其他元素的块引用
		- 块引用可以包含其他格式化的Markdown元素。并非所有元素都可以使用 - 您需要尝试看看哪些有效。
	- > #### 季度结果看起来很棒！
	  >
	  > - 收入超出预期。
	  > - 利润高于以往。
	  >
	  > *一切* 都按照**计划**进行。
	- 渲染输出看起来像这样：
	- > #### 季度结果看起来很棒！
	  > 
	  > *   收入超出预期。
	  > *   利润高于以往。
	  > 
	  > _一切_ 都按照**计划**进行。
	- ### 块引用最佳实践
		- 为了兼容性，在块引用前后留空行。
		- ✅ 这样做
		- ❌ 不要这样做
			- `尝试在块引用前留一个空行...      > 这是一个块引用      ...和在块引用后留一个空行。`
			- `没有空行，这可能看起来不对。   > 这是一个块引用   不要这样做！`
- ## 列表
	- 您可以将项目组织为有序列表和无序列表。
	- ### 有序列表
		- 要创建有序列表，添加带点数字的行项。数字不必按数字顺序排列，但列表应该从数字1开始。
	- ### Markdown及渲染输出
		- `1. First item   2. Second item   3. Third item   4. Fourth item`
		- 1.  First item
		- 2.  Second item
		- 3.  Third item
		- 4.  Fourth item
		- `1. First item   1. Second item   1. Third item   1. Fourth item`
		- 1.  First item
		- 2.  Second item
		- 3.  Third item
		- 4.  Fourth item
		- `1. First item   8. Second item   3. Third item   5. Fourth item`
		- 1.  First item
		- 2.  Second item
		- 3.  Third item
		- 4.  Fourth item
		- `1. First item   2. Second item   3. Third item       1. Indented item       2. Indented item   4. Fourth item`
		- 1.  First item
		- 2.  Second item
		- 3.  Third item
			- 1.  Indented item
			- 2.  Indented item
		- 4.  Fourth item
	- #### 有序列表最佳实践
		- CommonMark和其他几种轻量级标记语言允许您使用括号（`)`）作为分隔符（例如，`1) 第一项`），但并非所有Markdown应用程序都支持此功能，因此从兼容性角度来看这不是一个好选项。为了兼容性，只使用点号。
		- ✅ 这样做
		- ❌ 不要这样做
			- `1. First item   2. Second item`
			- `1) First item   2) Second item`
	- ### 无序列表
		- 要创建无序列表，在行项前添加破折号（`-`）、星号（`*`）或加号（`+`）。缩进一个或多个项目以创建嵌套列表。
	- ### Markdown及渲染输出
		- `- First item   - Second item   - Third item   - Fourth item`
		- *   First item
		- *   Second item
		- *   Third item
		- *   Fourth item
		- `* First item   * Second item   * Third item   * Fourth item`
		- *   First item
		- *   Second item
		- *   Third item
		- *   Fourth item
		- `+ First item   + Second item   + Third item   + Fourth item`
		- *   First item
		- *   Second item
		- *   Third item
		- *   Fourth item
		- `- First item   - Second item   - Third item       - Indented item       - Indented item   - Fourth item`
		- *   First item
		- *   Second item
		- *   Third item
			- *   Indented item
			- *   Indented item
		- *   Fourth item
	- #### 数字开头的无序列表项
		- 如果您需要以数字加点开头的无序列表项，可以使用反斜杠（`\`）来[转义](#escaping-characters)点号。
	- ### Markdown
		- `- 1968\\. A great year!   - I think 1969 was second best.`
	- ### 渲染输出
		- *   1968\. A great year!
		- *   I think 1969 was second best.
	- #### 无序列表最佳实践
		- Markdown应用程序在处理同一列表中不同分隔符时意见不一。为了兼容性，不要在同一列表中混合和匹配分隔符 - 选择一种并坚持下去。
		- ✅ 这样做
			- `- First item   - Second item   - Third item   - Fourth item`
		- ❌ 不要这样做
			- `+ First item   * Second item   - Third item   + Fourth item`
	- ### 在列表中添加元素
		- 要在保持列表连续性的情况下在列表中添加另一个元素，将该元素缩进四个空格或一个制表符，如下面的示例所示。
		- **提示：** 如果事情没有按预期显示，请仔细检查您是否将列表中的元素缩进了四个空格或一个制表符。
	- #### 段落
	- 渲染输出看起来像这样：
		- *   这是第一个列表项。
		- *   这是第二个列表项。
		  
		  我需要在第二个列表项下添加另一个段落。
		- *   这是第三个列表项。
	- #### 块引用
	- 渲染输出看起来像这样：
		- *   这是第一个列表项。
		- *   这是第二个列表项。
		  
		  > 在第二个列表项下放一个块引用会看起来很棒。
		- *   这是第三个列表项。
	- #### 列表
		- 您可以将无序列表嵌套在有序列表中，反之亦然。
		- 1. First item
			- 2. Second item
			- 3. Third item
				- Indented item
				- Indented item
			- 4. Fourth item
- ## 代码
	- 要将单词或短语表示为代码，将其用反引号（`` ` ``）括起来。
	- ### Markdown
		- ``At the command prompt, type `nano`.``
	- ### 渲染输出
		- At the command prompt, type `nano`.
	- ### 转义反引号
		- 如果您想要表示为代码的单词或短语包含一个或多个反引号，您可以通过用双反引号（` `` `）括起单词或短语来转义它。
	- ### Markdown
		- `` ``Use `code` in your Markdown file.`` ``
	- ### 渲染输出
		- ``Use `code` in your Markdown file.``
	- ### 代码块
		- 用三个反引号包围代码段，反引号后声明这段代码是什么语言的代码，比如以下html代码块：
		- ```html
		  <html>
		    <head>
		      <title>Test</title>
		    </head>
		  </html>
		  ```
		-
- ## 分割线
	- 要创建分割线，在一行中使用三个或更多星号（`***`）、破折号（`---`）或下划线（`___`）。
	  
	  ***
	  
	  ---
	  
	  _________________
	- 所有三种的渲染输出看起来相同：
		- * * *
	- ### 分割线最佳实践
		- 为了兼容性，在水平规则前后留空行。
		- ✅ 这样做
		- ❌ 不要这样做
			- `尝试在水平规则前留一个空行...      ---      ...和在水平规则后留一个空行。`
			- `没有空行，这将是一个标题。   ---   不要这样做！`
- ## 链接
	- 要创建链接，将链接文本括在括号中（例如，`[Duck Duck Go]`），然后立即在括号后加上URL（例如，`(https://duckduckgo.com)`）。
	  
	  My favorite search engine is [Duck Duck Go](https://duckduckgo.com).
	- **注意：** 要链接到同一页面上的元素，请参阅[链接到标题ID](/extended-syntax/#linking-to-heading-ids)。要创建在新标签页或窗口中打开的链接，请参阅[链接目标](/hacks/#link-targets)一节。
	- ### 添加标题
		- 您可以为链接选择性地添加标题。当用户将鼠标悬停在链接上时，这将以工具提示的形式出现。要添加标题，将其用引号括起来，放在URL后面。
	- My favorite search engine is [Duck Duck Go](https://duckduckgo.com "The best search engine for privacy").
	- ### URL和电子邮件地址
		- 要快速将URL或电子邮件地址转换为链接，将其用尖括号括起来。
	- <https://www.markdownguide.org>
	- <fake@example.com>
	- ### 格式化链接
		- 要[强调](#emphasis)链接，在括号和前后加星号。要将链接表示为[代码](#code)，在括号中添加反引号。
	- I love supporting the **[EFF](https://eff.org)**.
	- This is the *[Markdown Guide](https://www.markdownguide.org)*.
	- See the section on [`code`](#code).
	- ### 引用样式链接
		- 引用样式链接是一种特殊类型的链接，它使URL在Markdown中更容易显示和阅读。引用样式链接由两部分构成：您与文字保持内联的部分，以及您存储在文件其他位置以使文字易于阅读的部分。
		- #+BEGIN_WARNING
		  Logseq原生并不支持“引用样式链接（脚注）”，这里推荐用“页面引用”和“块引用”功能代替。
		  #+END_WARNING
	- ### 链接最佳实践
		- Markdown应用程序在处理URL中间的空格时意见不一。为了兼容性，尝试使用`%20`对任何空格进行URL编码。或者，如果您的Markdown应用程序[支持HTML](#html)，您可以使用`a` HTML标签。
		- ✅ 这样做
		- ❌ 不要这样做
			- `[link](https://www.example.com/my%20great%20page)      <a href="https://www.example.com/my great page">link</a>      `
			- `[link](https://www.example.com/my great page)      `
		- URL中间的括号也可能存在问题。为了兼容性，尝试使用`%28`对开始括号（`(`）进行URL编码，使用`%29`对结束括号（`)`）进行URL编码。或者，如果您的Markdown应用程序[支持HTML](#html)，您可以使用`a` HTML标签。
		- ✅ 这样做
			- `[a novel](https://en.wikipedia.org/wiki/The_Milagro_Beanfield_War_%28novel%29)`
		- ❌ 不要这样做
			- `[a novel](https://en.wikipedia.org/wiki/The_Milagro_Beanfield_War_(novel))`
- ## 图片
	- 要添加图片，添加一个感叹号（`!`），后跟括号中的alt文本，以及括号中图片资产的路径或URL。您可以在路径或URL后选择性地用引号添加标题。
	  
	  `![The San Juan Mountains are beautiful](/assets/images/san-juan-mountains.jpg "San Juan Mountains")`
	- 渲染输出看起来像这样：
	  
	  ![The San Juan Mountains are beautiful](https://mdg.imgix.net/assets/images/san-juan-mountains.jpg "San Juan Mountains")
	- **注意：** 要调整图片大小，请参见[图片大小](https://www.markdownguide.org/hacks/#image-size)一节。要添加说明文字，请参见[图片说明文字](https://www.markdownguide.org/hacks/#image-captions)一节。
	- ### 链接图片
		- 要为图片添加链接，将图片的Markdown代码括在括号中，然后在括号后添加链接。
		- `![An old rock in the desert](/assets/images/shiprock.jpg "Shiprock, New Mexico by Beau Rogers")`
		- 渲染输出看起来像这样：
			- ![An old rock in the desert](https://mdg.imgix.net/assets/images/shiprock.jpg "Shiprock, New Mexico by Beau Rogers")
- ## 转义字符
	- 要显示Markdown文档中用于格式化文字的字面字符，在字符前添加反斜杠（`\`）。
		- \* Without the backslash, this would be a bullet in an unordered list.
	- 渲染输出看起来像这样：
		- \* Without the backslash, this would be a bullet in an unordered list.
	- ### 可以转义的字符
	  id:: 68f0785a-6e26-4818-9d3f-885094e86d28
		- 您可以使用反斜杠来转义以下字符。
		- <table>
		    <tr>
		      <th>转义写法</th>
		      <th>Name</th>
		      <th>渲染效果</th>
		    </tr>
		    <tr>
		      <td>\\</td>
		      <td>反斜杠</td>
		      <td>\</td>
		    </tr>
		    <tr>
		      <td>\`</td>
		      <td>反引号</td>
		      <td>`</td>
		    </tr>
		    <tr>
		      <td>\*</td>
		      <td>星号</td>
		      <td>*</td>
		    </tr>
		    <tr>
		      <td>\_</td>
		      <td>下划线</td>
		      <td>_</td>
		    </tr>
		    <tr>
		      <td>{ }</td>
		      <td>大括号</td>
		      <td>{ }</td>
		    </tr>
		    <tr>
		      <td>[ ]</td>
		      <td>方括号</td>
		      <td>[ ]</td>
		    </tr>
		    <tr>
		      <td>&lt; &gt;</td>
		      <td>尖括号</td>
		      <td>< ></td>
		    </tr>
		    <tr>
		      <td>( )</td>
		      <td>圆括号</td>
		      <td>( )</td>
		    </tr>
		    <tr>
		      <td>\#</td>
		      <td>井号</td>
		      <td>#</td>
		    </tr>
		    <tr>
		      <td>\+</td>
		      <td>加号</td>
		      <td>+</td>
		    </tr>
		    <tr>
		      <td>\-</td>
		      <td>减号（连字符）</td>
		      <td>-</td>
		    </tr>
		    <tr>
		      <td>\.</td>
		      <td>点号</td>
		      <td>.</td>
		    </tr>
		    <tr>
		      <td>\!</td>
		      <td>感叹号</td>
		      <td>!</td>
		    </tr>
		    <tr>
		      <td>\|</td>
		      <td>竖线</td>
		      <td>|</td>
		    </tr>
		  </table>
- ## HTML
	- 许多Markdown应用程序允许您在Markdown格式的文字中使用HTML标签。如果您更喜欢某些HTML标签而非Markdown语法，这很有帮助。例如，有些人发现使用HTML标签处理图片更容易。当您需要更改元素的属性（如指定[文字颜色](https://www.markdownguide.org/hacks/#color)或更改图片宽度）时，使用HTML也很有帮助。
	- 要使用HTML，将标签放在Markdown格式文件的文字中。
		- This **word** is bold. This <em>word</em> is italic.
	- 渲染输出看起来像这样：
		- This **word** is bold. This _word_ is italic.
	- 比如刚刚的转义字符对比表格就是用HTML做的 ((68f0785a-6e26-4818-9d3f-885094e86d28))
	- ### HTML最佳实践
		- 出于安全原因，并非所有Markdown应用程序都支持Markdown文档中的HTML。如有疑问，请查看Markdown应用程序的文档。某些应用程序只支持HTML标签的子集。
		- 使用空行将块级HTML元素（如`<div>`、`<table>`、`<pre>`和`<p>`）与周围内容分开。尽量不要用制表符或空格缩进标签 - 这可能会干扰格式。
		- 您不能在块级HTML标签内使用Markdown语法。例如，`<p>italic and **bold**</p>`不起作用。
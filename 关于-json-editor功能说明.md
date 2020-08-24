## JSONEditor功能组件
> 用于可视化json编辑能力的实现（以可视化表单形式编辑json数据），避免用户直接编辑json数据内容

### 支持的数据类型
* 1、支持11种基础类型组件（input、boolean、 date、date-time、 time、 url、 textarea、number、color、radio、 select）
* 2、支持8个特殊类型组件（Object、Array、Json、datasource、Event、CodeArea、htmlArea、quantity）

## 特点
* 1、弹性布局
* 2、提供大屏和小屏两种展示模式
* 3、支持11种基础类型组件（input、boolean、 date、date-time、 time、 url、 textarea、number、color、radio、 select）
* 4、支持8个特殊类型组件（Object、Array、Json、datasource、Event、CodeArea、htmlArea、quantity）
* 5、支持JSONView源码模式：Object和Array类型可查看源码模式，也可以在JSONEditor的配置中将jsonView设置为true切换到全局源码模式。

### 11种基础类型组件简介
* 1、input 文本输入类型组件
* 2、textarea 多行文本输入类型组件
* 3、boolean 开发选择类型组件
* 4、date 时间类型组件(用于选择年月日)
* 5、date-time 时间类型组件(用于选择年月日时分秒)
* 6、time 时间类型组件(用于选择时分秒)
* 7、url 地址输入类型组件
* 8、number 数值输入类型组件
* 9、color 颜色选择类型组件
* 10、radio 单选类型组件
* 11、select 多选类型组件


### 8个特殊类型组件简介
* 1、Quantity  计量单位输入类型(组合类型组件，用于输出尺寸、大小类型的数值)
* 2、Json  json数据类型组件(用于编辑和展示JSON数据)
* 3、CodeArea  函数类型组件(用于编辑和展示JS function类型的数据)
* 4、HtmlArea  页面代码类型组件(用于编辑和展示HTML代码片段)
* 5、Object  对象类型组件，可嵌套11种基础类型组件，以及Oject和Array复杂类型（Object嵌套Object和Array可以设置复杂数据类型）
* 6、Array  数组类型组件，一级子项只能放置Object对象类型，其Object子项可嵌套11种基础类型组件和Array复杂类型（Object子项没有放开嵌套Object，避免数据过于复杂）
* 7、DataSource  数据源类型组件，包含本地数据源类型和远程数据源类型
* 8、Event 事件类型组件，包含触发事件类型和注册监听事件类型


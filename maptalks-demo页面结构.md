# 总体结构 

与[现有的example](https://maptalks.github.io/docs/examples/cn/index.html)一致

左右两栏结构

| 导航 | 示例内容

需要做成响应式设计, 移动端也需要能顺畅浏览, 可以参考[mapbox的example页](https://www.mapbox.com/mapbox-gl-js/example/data-driven-circle-colors/)在移动端上的效果

# 左边的导航栏设计

导航栏和现有导航栏一致, 需增加:

* 增加maptalks的logo
* 中文版/英文版的下拉选择框
* 关键字查找文本框
* demo列表不折叠, 字体和间距尽量缩小, 让一屏能展示尽量多的内容
* 打包下载链接

demo详细列表点击[这里](https://github.com/maptalks/maptalks-demo/wiki/demo-index)
(不需要把列表填入页面, 我们会用程序生成)

# 右边的示例内容设计

每个示例都包含下面五项内容

* 标题
* 内容描述 (markdown)
* 按钮(Source, Edit, Open, Copy)
* 地图效果
* 示例代码

结构可以参考[mapbox的example页](https://www.mapbox.com/mapbox-gl-js/example/data-driven-circle-colors/)

与它不同的是, 我们的页面内容会多一些, 但我们会控制长度, 不会太多

# 页面生成方式

我们是用node程序自动生成example页面的, 所以需要考虑模板程序怎么编写更方便

页面合成时, 程序会读取每个example, 把内容填到写好的模板里, 涉及到的资源如下:

* 模板 example.hbs
  * index.html
  * index.css
  * index.js
  * README.md / README-cn.md (中文版描述)
 
[参考源代码](https://github.com/maptalks/maptalks-demo/tree/master/src/examples/map/load)

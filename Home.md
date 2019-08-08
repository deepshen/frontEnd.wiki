# q:css加载会造成阻塞吗？
### css加载不会造成dom树的解析，但是会阻塞dom树的渲染，会阻塞后面js语句的执行。
### 原理解析：浏览器解析html，html解析文件生成dom树，css解析生成css style tree,这2个可以理解是并行的。根据这2个依赖会形成
    dom renderTree,然后layout，最后渲染。

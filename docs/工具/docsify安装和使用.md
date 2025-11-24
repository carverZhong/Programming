## docsify安装和使用
docsify是个非常好用的文档工具，非常适合部署个人的文档。

### 安装
```bash
npm install -g docsify-cli
```
### 初始化
```bash
# 创建一个单独的目录，docsify所有的文档都在该目录
mkdir knowledgeBase
cd knowledgeBase
# 初始化
docsify init
```
### 启动
```bash
# 启动
docsify serve
# 结合pm2后台启动
pm2 start docsify -- serve
```
### 配置
index.html配置
```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>编码知识库</title>
  <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1" />
  <meta name="description" content="Description">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, minimum-scale=1.0">
  <link rel="stylesheet" href="//cdn.jsdelivr.net/npm/docsify@4/lib/themes/vue.css">
</head>

<body>
    <!-- 支持滑动 -->
  <style type="text/css">
    .content {
      overflow: auto; 
    }
  </style>
  <div id="app"></div>
  <script>
    window.$docsify = {
      name: '编码知识库', // 标题
      repo: '',
      coverpage: true, // 支持封面，内容在_coverpage.md配置
      loadSidebar: true // 支持侧边栏，侧边栏内容在_sidebar.md配置
    }
  </script>
  <script>
    // 搜索配置
    window.$docsify = {
      search: {
        maxAge: 86400000,
        paths: auto,
        placeholder: '搜索',
        noData: '找不到结果',
        depth: 4,
        hideOtherSidebarContent: false,
        namespace: 'docsify-demo',
      }
    }
  </script>
  <!-- Docsify v4 -->
  <script src="//cdn.jsdelivr.net/npm/docsify@4"></script>
  <!-- docsify的js依赖 -->
  <script src="//cdn.jsdelivr.net/npm/docsify/lib/docsify.min.js"></script>
  <!-- emoji表情支持 -->
  <script src="//cdn.jsdelivr.net/npm/docsify/lib/plugins/emoji.min.js"></script>
  <!-- 图片放大缩小支持 -->
  <script src="//cdn.jsdelivr.net/npm/docsify/lib/plugins/zoom-image.min.js"></script>
  <!-- 搜索功能支持 -->
  <script src="//cdn.jsdelivr.net/npm/docsify/lib/plugins/search.min.js"></script>
</body>

</html>
```

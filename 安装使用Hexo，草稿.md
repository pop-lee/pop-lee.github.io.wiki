### Github Page 的使用

请参看如下官方问题，其实很简单  
https://pages.github.com/  
此处需要注意的是，在输入项目名的时候，`是xxx.github.io的格式，并且xxx一定要准确的匹配您的github的用户名`，不可以随便起名字，否则将不会生效

### 遇到的问题  
安装还算顺利，仅遇到了一个问题，在执行hexo d的时候，停留在了这里`delete mode 100644 placeholder`。  
其实只要自己提交一下到Git上就可以了，以后就不会有这个问题了，可能是没有找到仓库或者什么其他原因吧。


### 管理博客界面
https://github.com/jaredly/hexo-admin

#### 安装
在项目所在的目录执行`npm install --save hexo-admin`,  
用yarn就是 `yarn add hexo-admin`，
然后`hexo server d`之后，访问
http://localhost:4000/admin就可以了
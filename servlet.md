Welcome to the Song wiki!
![图片](https://user-images.githubusercontent.com/94096974/177134880-8b216011-5603-4d24-b866-d801b3aa6741.png)
默认情况下，第一次访问servlet时服务器创建servlet对象，接着调用init()方法，然后服务器调用service()，多次刷新servlet界面，会多次继续调用service()，但是init()只会在第一次访问servlet时创建，内存释放与服务器关闭调用destory()
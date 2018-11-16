##### Java的Nashorn引擎在提供了JavaScript的基础实现后还添加了一些很方便的特性  
* Packages
这个变量是指向Java类的，比如Bukkit类，在js中就是这样引用：Packages.org.bukkit.Bukkit  
当然，每次引用都要写这么一长串代码肯定很乱，这时可以用变量来储存一下：var Bukkit = Packages.org.bukkit.Bukkit，这样代码使用这个变量时就相当于指向了Bukkit类  
* print  
在控制台打印字符串，与System.out.println相似  
* Java  
别误会，这并不是指向java包的变量，这是Nashorn引擎提供的一个连接Java与JavaScript的工具  
这里就讲几个常用的函数，其他函数如果有需要可以直接去搜索  
Java.type  
作用与Packages相似，都是用来获取类的，示例：Java.type("org.bukkit.Bukkit")  
Java.extend  
使一个JavaScript对象继承Java类成为新类  
示例：
```
Java.extend("java.lang.Runnable", {
    run: function() {
        print("线程测试");
    }
})
```
这个函数有几个坑，首先就是继承后的类不会包含超类没有的方法（也就是说无法通过继承为一个类添加新方法）  
其次就是继承后的类不会包含非函数的变量，也是就是说{a:2}继承后等价于{}  
抛开这些，这个函数还是很方便的（super的用法和Java一样，可以访问超类的方法）
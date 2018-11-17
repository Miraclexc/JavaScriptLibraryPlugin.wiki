我们知道js有个神奇的特性，就是可以用[""]来代替.获取属性  
那这样使用nms就显得很方便了  
首先还是需要获取nms版本：`var version = Packages.org.bukkit.Bukkit.getServer().getClass().getPackage().getName().split("\.")[3];`  
然后......就可以用`Packages.net.minecraft.server[version].类名`访问nms了，是不是很简单233  
示例：`Packages.org.bukkit.craftbukkit[version].inventory.CraftItemStack.asNMSCopy(itemStack);`（获取nms物品堆）  
<br/>
另外由于js中类型是动态的，所以不用担心类型转换问题，直接用就好
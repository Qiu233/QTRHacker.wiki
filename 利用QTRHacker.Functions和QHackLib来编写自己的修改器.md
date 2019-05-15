## 前言
也许现有的修改器QTRHacker的功能不能满足你，或者是你想开发新的功能，甚至想开发新的修改器，而不满足于仅仅为修改器开发插件，那么这一篇文章将会教会你使用**QTRHacker.Functions**这个库来开发属于你自己的修改器。 
 
## 开发环境
以下是在开始前你必须准备的东西，不确定是否有更好的选择，但至少对于我(作者)来说，这是这个程序的开发环境。
* Windows 7 x64或更新版本的x64的Windows系统
* Visual Studio 2017 或更新版本的Visual Studio
* Visual C++运行库
* .NET Framework 4.6.1
* XNA 4.0
* Terraria 原版游戏本体

除上面提到的外，我们还需要两个第三方库，其中一个是[clrmd](https://www.nuget.org/packages/Microsoft.Diagnostics.Runtime/)点击这里去下载，当然你也可以从修改器的文件夹中直接复制(我不确定这是否会侵犯作者的权益)，总之，将它添加到你的工程的引用中  
另一个是Newtonsoft.Json，[Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json/releases)点击这里去下载，同样你也可以从修改器的文件夹中直接复制，然后将它添加到你的工程的引用中  
然后我们要从修改器中提取需要的库，也就是**QTRHacker.Functions**和**QHackLib**  
可以直接从修改器的文件夹里面复制这两个dll出来，更加推荐的方法是下载修改器的源码并且自行对其编译。但无论如何要将这两个库添加到你的工程的引用中  
至此我们的开发环境就准备好了，接下来对这两个库的用法进行简介

## QHackLib
在进入我们的主题之前，不得不先提到**QHackLib**这个库。这个库被**QTRHacker.Functions**所引用，但本身不具备任何对Terraria游戏的直接修改功能，像是修改生命值那样的，而是提供了一套基础的修改功能，可以对.Net进程进行简单的操作。  
简而言之，**QTRHacker.Functions**是建立在**QHackLib**的基础之上的，如果你要实现复杂的功能，那就必须先对**QHackLib**足够了解。最好的办法是速读一次**QHackLib**的代码，毕竟它的代码不多。具体的使用方法可以参考**QTRHacker.Functions**的代码。

## QTRHacker.Functions
接下来是我们的正题，这个库提供了所有我完成开发的针对Terraria的修改功能，注意，是直接修改的功能  
很遗憾，我在开发时并没有为这个库提供扩展的接口，所以任何额外的功能都不能和这个库完美契合，尤其是与**游戏对象**(后面会提到)有关的部分，除非你直接修改它的代码  

#### GameContext(游戏上下文环境)
GameContext类是修改器的游戏上下文环境，其作用是提供与Terraria游戏密切相关的各种信息，比如玩家地址、鼠标所指方块这类的信息  
在进行修改前，要先对GameContext进行初始化，具体操作是调用GameContext类的静态方法OpenGame，传入Terraria游戏的进程ID(不是句柄，是PID，可在进程管理器中找到)即可获得GameContext的实例，所有定义于**QTRHacker.Functions**的修改操作都围绕GameContext的实例展开。  
**在一切修改操作结束后，要释放GameContext的实例，具体操作是调用它的Dispose方法**  

#### GameObject类(游戏对象)
GameObject是一个非常重要的基类，所有继承于它的子类都代表了游戏中的一个对象，例如Projectile(弹幕)，Item(物品)  
通过访问一个GameObject实例的属性，我们可以方便地访问游戏的对象，简言之，GameObject为修改器和游戏搭了一座桥  
具体的使用方法会在例子中体现


## 例子
#### 修改最大生命值：  
````C#
static void Main(string[] args)
{
	using (GameContext gc = GameContext.OpenGame(Process.GetProcessesByName("Terraria")[0].Id))
	{
		gc.MyPlayer.MaxLife = 200;
		Console.ReadKey();
	}
}
````
#### 将第一格物品设置为猫刀并且设置攻击力为2000
````C#
static void Main(string[] args)
{
	using (GameContext gc = GameContext.OpenGame(Process.GetProcessesByName("Terraria")[0].Id))
	{
		var player = gc.MyPlayer;
		var itm = player.Inventory[0];
		itm.SetDefaults(3063);
		itm.Stack = 1;
		itm.Damage = 2000;
		Console.ReadKey();
	}
}
````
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

除上面提到的外，我们还需要一个第三方库，[clrmd](https://www.nuget.org/packages/Microsoft.Diagnostics.Runtime/)点击这里去下载，当然你也可以从修改器的文件夹中直接复制(我不确定这是否会侵犯作者的权益)，总之，将它添加到你的工程的引用中  
然后我们要从修改器中提取需要的库，也就是**QTRHacker.Functions**和**QHackLib**  
可以直接从修改器的文件夹里面复制这两个dll出来，更加推荐的方法是下载修改器的源码并且自行对其编译。但无论如何要将这两个库添加到你的工程的引用中  
至此我们的开发环境就准备好了，接下来对这两个库的用法进行简介

## QHackLib
在进入我们的主题之前，不得不先提到**QHackLib**这个库。这个库被**QTRHacker.Functions**所引用，但本身不具备任何对Terraria游戏的直接修改功能，像是修改生命值那样的，而是提供了一套基础的修改功能，可以对.Net进程进行简单的操作。  
简而言之，**QTRHacker.Functions**是建立在**QHackLib**的基础之上的，如果你要实现复杂的功能，那就必须先对**QHackLib**足够了解。最好的办法是速读一次**QHackLib**的代码，毕竟它的代码不多。具体的使用方法可以参考**QTRHacker.Functions**的代码，这里提供一些简要的说明，如果你觉得多余了，可以直接跳往下一段[QTRHacker.Functions]()。

## **QTRHacker.Functions**

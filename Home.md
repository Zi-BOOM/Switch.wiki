# 简介
这里有我在使用大气层过程中收集的资源地址,以及相关的配置和大神的整合包.  
本人有点强迫症,喜欢干净的系统,所以没用其他大神的整合包,自己从零开始做的整合.  
大家完全可以自己动手自制整合包.

# 整合
## Atmosphere和patches
其实大气层整合的关键就是一个[Atmosphere](https://github.com/Atmosphere-NX/Atmosphere/releases)和[pathes](https://github.com/ITotalJustice/patches/releases),至此就可以已经可以玩游戏了.

## hekate
[hekate](https://github.com/ITotalJustice/patches/releases)我只用来制作虚拟系统,之后并没使用它提供的引导.

## Homebrew
整合包还有一部分内容就是[自制软件](Homebrew),我整理了一些常用的.

# 引导方式
## fusee-primary
我推荐是大气层原生引导,也就是直接使用[fusee-primary.bin](https://github.com/Atmosphere-NX/Atmosphere/releases)注入开机.

## hekate_ctcaer
还有就是通过hekate的[hekate_ctcaer.bin](https://github.com/CTCaer/hekate/releases),这样还有两个分支:

* **chain-boot** : 一个是chain-boot fusee-primary.bin二次引导大气层原生.  
* **fss0** : Hekate使用fusee-secondary引导大气层,这种不能使用Tinfoil.

## 差异
我看到网上好多观点是原生大气层慢,在我看来简直扯淡.  
好些人慢是因为使用了`chain-boot(二次引导)`,这样一般还会配置个`bootwait(等待时间)`.  
其实最后大家都是用的大气层的`fusee-secondary`能有啥速度上的区别

关于差异我想`DeepSea`作者`Team-Neptune`大佬的说明应该最有说服力:
>[Fusee-Primary vs FSS0/Hekate](https://github.com/Team-Neptune/DeepSea/wiki/Boot-methods)

# 安装游戏
我个人推荐的是[DBI](https://github.com/rashevskyv/dbi/releases),除了界面简陋一点,是功能最全面的也是更新最及时的.    
它可以USB,U盘,网络安装,xci,nsp,nsz格式也都支持.  
除此之外DBI还可以删除冗余的文件

# 黑商店
为什么我使用fusee-primary.bin来引导除了强迫症外,还有一点是可以使用Tinfoil.  
虽然我不使用和商店下载游戏,但是我会通过它来看游戏是否有更新,游戏内容是否完整.

# 最后
大家有什么问题欢迎联系我!




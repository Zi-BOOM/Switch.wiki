# 我的教程

:bulb: 此教程只针对RCM注入破解**大气层原生引导**的虚拟系统的方式,并不适合所有人


## 升级大气层步骤
1. 下载并解压[atmosphere-master-hbl-hbmenu.zip](https://github.com/Atmosphere-NX/Atmosphere/releases)
2. 下载并解压[fusee.zip](https://github.com/ITotalJustice/patches/releases)
3. 使用以上合并文件覆盖sd即可

## 引导文件
* **方式一** : 通过`fusee-primary.bin`来引导原生大气层
* **方式二** : 通过`hekate_ctcaer.bin`引导hekate,二次引导大气层

:bulb: 建议方式一大气层原生引导,这样可以使用tinfoil来查看黑商店

## 配置文件
* atmosphere\config\system_settings.ini
```ini
[atmosphere]
; 金手指edzion的bug就是自动开启金手指,关掉就行
dmnt_cheats_enabled_by_default = u8!0x0
```

* atmosphere\config\override_config.ini
```ini
[hbl_config]
; Program Specific Config
; Up to 8 program-specific configurations can be set.
; These use `program_id_#`, `override_address_space_#`, and `override_key_#`
; where # is in range [0,7].
; program_id_0=010000000000100D
; override_address_space=39_bit
; override_key_0=!R
```
:bulb: 这里的配置可以使用

* atmosphere\hosts\emummc.txt

:globe_with_meridians: [emummc.txt](https://github.com/Zi-BOOM/Switch/blob/main/atmosphere/hosts/emummc.txt)

:bulb: 屏蔽服务器用的


## 制作虚拟系统
1. 下载[hekate_ctcaer_Nyx.zip](https://github.com/CTCaer/hekate/releases)
2. 使用`hekate_ctcaer.bin`引导开机
3. 制作虚拟系统网上一堆教程不赘述

:bulb: 我使用的大气层原生引导,hekate只用来做引导用,所以没配置什么

---
title: Windows 8、RT、Phone 常见问题
categories: [常见问题]
article:
  author: bingtangxh
date: 2026-12-23 22:17:00
updated: 2026-12-23 22:17:00
description: 编写与发布较早的教程可能反而在技术社区或社交平台当中占据了更靠前的搜索优先度，导致一些早已解决的问题却反复有人提问。
---

# Windows RT 常见问题（Surface 或联想、桌面应用）

下面提到的我的网盘就是这个网页点进去的第一个[Windows on ARM32 和 Windows RT 资源汇总](https://www.bingtangxh.moe/woa32)，这个页面也有其他的资源和教程集合。

我最开始用的是 Surface RT，拿来装了 RT8.1 和 Fake8400 还有 Linux 系统。后来卖了。

后来我使用 Surface 2，安装 RT8.1 和 RT10 还有 Linux 系统。后来也卖了。

现在我手里的是 Lumia 2520，只能启动 RT8.1 系统。

因为我没试过在 Surface RT 系统上安装 RT10 系统，我自己的经验都是围绕“Surface 2 安装 RT10”产生的，而 Surface 2 的越狱要求是最严苛的那种。

有些教程可能只面向 Surface RT，“没让你”在 Surface 2 上这么照做，
所以那些教程里有些地方可能疏漏了步骤、不够“因病下药”，但他们自己“试了没问题”，而萌新小白就会遇到困难从而不得不求助或者放弃。

本文集中解答萌新经常提问的问题，但因为我自己的经验是 Surface 2 的，所以下面我的解决方法都是
“Surface 2 必须这样做，其他机型照着做也不会出问题，而且还一劳永逸”这么写的，所以和其他只面向 Surface RT 的教程可能不吻合，但是 Surface 2 这个最严苛的方法可以套用给任何其他机型，而且都是一劳永逸的，所以完全可以照着我说的做。

## 该值受安全引导策略保护，无法进行修改或删除。

这个教程是让你在 RT8.1 系统上启用测试模式，对吧？

虽然说如果你想安装 RT10 系统，确实会需要开启测试模式，但 RT10 系统开启测试模式应该在恢复环境或者 U 盘启动的命令提示符里开启。

如果你打算留在 RT8.1 系统，想要破解桌面应用限制，那么……不要再看任何让你启用测试模式或者运行 `testsigning on` 指令的教程了。那个过时了。

> RT10 系统本身没有桌面应用限制，但是启动 RT10 系统一般需要打开测试模式。
> RT8.1 系统不需要测试模式就能启动，但是需要破解桌面应用限制，有 2 种方法，开启测试模式（不够彻底），或者下面说的“三步走”（一劳永逸）。

首先，确认一下你的 Golden Keys（也叫 Secure Boot Debug Policy）有没有安装好。

有没有操作过一个黑底白字的界面，让你在 Decline 和 Accept and Install 里面选一个？

请改用 `Tegra_Jailbreak_USB_v1.6` 这一套越狱工具（我的教程第 4 节），Golden Keys 和 Yahallo 组合拳（`Install Golden Keys` → `Install Yahallo` → `Uninstall Golden Keys` 三步走），然后再启用 UMCI Audit Mode。

这样，你就可以运行桌面应用了。

虽然说这时候你就没必要再试着打开测试模式了，但是这时候你其实可以再多此一举去打开测试模式，不会报错“该值受安全引导策略保护”了。

如果还遇到问题，就接着回到这篇文章，照着报错提示查找解决方法。

一般高通处理器的 Lumia 2520 等设备一旦在选择 Accept and Install 之后立即报错 0xc000000d，那就是被永久封堵了。只能用 /TŅSTSIGNING 的方法开启测试模式凑合用了，也就是 Myriachan Jailbreak。

Surface 或联想的不确定会不会在装不上时报错 0xc000000d，但只要你发现在装了 Golden Keys 之后，电脑自动黑屏重启了，于是你试图开启测试模式，却发现还是报错“该值受安全引导策略保护”，那就说明没装上 Golden Keys。而 Surface 或联想的可以通过清空内置存储然后重装系统来逆转封堵。

用那种要你从 U 盘启动平板电脑，使用 diskpart 然后 clean 的教程（既然是 clean，清空内置存储，那么嘛……请！备份好你原先说不定放里面了的重要文件！），或者照着这个教程（有报错 0xc000000d 也看这个）：

[【Windows RT 设备折腾教程 第2节 将创建好的系统安装进平板】](https://www.bilibili.com/video/BV1cz2eBmEK2/?share_source=copy_web&vd_source=9936929ca54ad7d58b7c528f8cb20937)

从 U 盘启动，用“初始化电脑”，并选择“是，对驱动器重新分区”。

## Windows 启动管理器 Windows 无法验证此文件的数字签名。

## 恢复 你的电脑需要修复 Windows 无法验证此文件的数字签名。

一般是启动 RT10 系统出现这个报错。先看一下是不是测试模式没打开，你需要从 U 盘启动，修改 BCD 文件打开测试模式。打开测试模式之后应该没这个报错。

如果打不开测试模式，说明 Golden Keys 没有装上。没先装上 Golden Keys 就装 Yahallo 也会是这个报错。跟上面“该值受安全引导策略保护”是一样的解决流程，你可能需要清空内置存储并重装系统。

但是：

- 启动 RT10 系统一般需要打开测试模式
- 打开测试模式需要 Golden Keys 和 Yahallo 装了任意一个
- 装 Yahallo 需要先安装 Golden Keys
- 装 Yahallo 之后卸载 Golden Keys 不会导致 Yahallo 被连带卸载
- 你要明确手动卸载 Yahallo 才会导致 Yahallo 被卸载
- 启动 RT10 系统需要卸载 Golden Keys
- 在 Surface 2 上，启动 RT10 系统必须安装 Yahallo

……真能把人绕死在里面。

其实这有点混乱，一般来说都是一刀切（我的教程第 4 节），用 `Tegra_Jailbreak_USB_v1.6`，然后`Install Golden Keys` → `Install Yahallo` → `Uninstall Golden Keys` 三步走（这样可以保持住 Yahallo），
接着如果是 RT8.1 就进入 RT8.1 系统并打开 UMCI Audit Mode；如果是 RT10 就从 U 盘启动，然后打开测试模式，所有机型都适用这一套。

但是有些机型其实可以不严格遵循所有步骤，而 Surface 2 则必须严格遵循流程，所以其他地方有些时候为了严谨，讲的有些混乱。

如果实在懒得搞清楚，那就一律按照这个“三步走再开启一个模式”的方法一刀切就行。

## ProductPolicyEditor 无法打开，报错“此应用无法在你的电脑上运行”

> ProductPolicyEditor 虽然是 exe 程序，但是它是 AnyCPU 的，不是 x86 的，可以在 Windows RT 上运行。

是不是[《在2024年为Windows8.x系列成功侧载第三方metro应用 复活你的Surface RT!》](https://www.bilibili.com/video/BV1XS421w7uX/)这个教程让你这么做的？

看看视频下面有没有置顶评论之类的东西？

> 忘了讲，arm32的设备要先越狱

值得注意的是，你搜到排名靠前的这个是早期方法，现在有更成熟的。

但无论如何，请先照着 UP 主 Li_zip 在置顶评论里说的，先破解桌面应用限制（“越狱”），再来破解商店应用限制。

同样，请使用 `Tegra_Jailbreak_USB_v1.6` 这一套越狱工具（我的教程第 4 节），Golden Keys 和 Yahallo 组合拳（`Install Golden Keys` → `Install Yahallo` → `Uninstall Golden Keys` 三步走），然后再启用 UMCI Audit Mode（这就是破解桌面应用限制）。

这样，你才能打开 ProductPolicyEditor，这个玩意是一个桌面应用。

但是呢，但是呢，还是不建议用 ProductPolicyEditor 这一套方法，有副作用，已经过时。

请查找其他方法，比如：

- 替换 tokens 和 basebrd.dll 的方法（比较麻烦，但不需要任何先决条件）
- 使用 MetroUnlocker.exe 安装侧载密钥（最方便省事，但仍需先破解桌面应用限制），就是上面视频教程里提到的那个“停售”了的侧载密钥。

## 安装 Windows RT 10 系统之后，平板电脑开机闪一下品牌 logo 直接黑屏关机。

说明系统在启动引导阶段有问题，现在你只能从 U 盘开机了。

虽然一般只有 Surface 2 才容易这样，但还是建议所有的 Surface /联想机型都按照 Surface 2 的步骤操作，越狱破解步骤最彻底。

当然选择对应镜像包的时候还是要你机型对应的包，不能一股脑选择 Surface 2 的。

说回来，这个故障的具体原因就跟人发烧一样，或轻或重的原因都有可能，需要逐步排查。一般可能是：

- 装了 RT10 系统，但是没开测试模式（RT10 系统一般来说都需要测试模式，RT8.1 可以不开），需要从 U 盘启动，改 BCD 启用测试模式。（如果你看的是 xnadevelop 发的视频教程，他做的教程有些地方是错的，照做就会无法开机，需要手动编辑 BCD）
- 你现在装的是 RT10 系统，还安装了 Golden Keys（RT10 系统必须把 Golden Keys 去掉，才能启动，请使用 `Tegra_Jailbreak_USB_v1.6` 的 `Uninstall Golden Keys` 功能）
- 不管你装啥系统，要是系统根本就没装好，那就会这样。（也可能你的 EFI 分区是 NTFS 文件系统，也会无法开机）（如果是 Lumia 2520，这种情况会卡死在 NOKIA logo，不会闪一下黑屏）
- Surface 2 比较严苛，必须用 `Tegra_Jailbreak_USB_v1.6`，然后`Install Golden Keys` → `Install Yahallo` → `Uninstall Golden Keys` 三步走，才能启动 RT10 系统。
- [【史上最详细的SURFACE RT安装WINDOWS10视频教程】](https://www.bilibili.com/video/BV1iT4y1u7W4/?share_source=copy_web&vd_source=9936929ca54ad7d58b7c528f8cb20937) 
- [【如何把您的Surface RT 从8.1刷机到RT10】](https://www.bilibili.com/video/BV17T411x73A/?share_source=copy_web&vd_source=9936929ca54ad7d58b7c528f8cb20937)
- 上面这 2 个教程播放量很高，但是很多人都表示照着这 2 个教程刷废了。
- 我都不知道为啥他的教程刷出来居然能正常开机，他那个教程在 Surface 2 上绝对会刷砖，如果是他所演示的 Surface RT 的话我不清楚，真不清楚，真得具体情况具体分析。
- 当然不可否认，他的教程作为发布最早的教程，粗糙很多都可以理解，录制、编辑视频的精力成本也应理解，但真的太多人照着他的方法搞坏了。
- 照着他的刷砖了的，建议都是参考我的教程第 4 节，用 `Tegra_Jailbreak_USB_v1.6` 三步走，然后再进入 U 盘上的恢复环境，打开测试模式。

## 正在准备自动修复

这个本质上和上面“闪一下品牌 logo 直接黑屏关机”是一样的，只不过没那么严重。

可以试着自己修复引导之类的，或者就是问群友。问群友的时候说清楚你都做过什么，别说什么“一觉起来变成这样了”。

[【Windows RT 设备折腾教程 第1节 创建一个恢复镜像】](https://www.bilibili.com/video/BV1UiCdB7EEt/?share_source=copy_web&vd_source=9936929ca54ad7d58b7c528f8cb20937)
先看这个教程做一个用来恢复系统的 U 盘。

它那个“自动修复”很垃圾，当作没有就行。稍微严重一点的问题都修复不了。

## 无法启动此程序，因为计算机中丢失 MSVCP140.DLL 。尝试重新安装该程序以解决此问题。

## 无法启动此程序，因为计算机中丢失 VCRUNTIME140.DLL 。尝试重新安装该程序以解决此问题。

## 无法启动此程序，因为计算机中丢失 UCRTBASE.DLL 。尝试重新安装该程序以解决此问题。

## Rainmeter.dll load error 126

缺少这些 DLL。一般来说，你可以试着安装 Visual C++ Redistributable。也就是我网盘里的 `vc_redist_arm_2015`。最好是把其他版本（2013 2012）都装上。

注意，如果缺少的是 libc++.dll 这种的，那你需要另找 DLL 文件了，没有单独的安装包。我网盘里是有这些 DLL 文件的。

## 安装 Visual C++ 2015 Redistributable 报错 0x80240017 - 未指定的错误

一般只有 RT8.1 系统才会出现这个问题。

可以试一下手动安装恢复电源按钮所需的 KB2919442 ，再安装 KB2919355（顺序不能错），再来安装 Visual C++ 2015 Redistributable。

如果安装不上 KB2919355，那就只能手动补全所需的 DLL 文件了（我网盘里面有，下载下来可以直接扔进 system32 文件夹里面），或者重装一个补丁齐全的镜像：
比如朱古力做的镜像，或者林檎打包好的 Windows Media Builder 生成出来的镜像。

## Windows 无法验证此文件的数字签名。某软件或硬件最近有所更改，可能安装了签名错误或损毁的文件，或安装的软件是来路不明的恶意软件。

RT10 不会报这个错，出现这个报错说明你没有完全破解桌面应用限制。

有可能你根本就没破解而试图直接运行桌面应用，也可能你只打开了测试模式，而你想打开的桌面应用没有经过测试签名。

右键看一下 exe 文件的属性，有没有“数字签名”这一栏？

如果没有，那就是没有进行测试签名。你可以用 SignTool （打开是两个按钮 Sign File 什么的那个）将这个 exe 进行测试签名。
右边那个“Sign Folder”（也可能只显示 Sign）则是签一整个文件夹。

那个 SignTool 的 1.0.0.0 版本不好用，建议使用 1.1.1.0 或更新的版本。

> SignTool 是 AnyCPU 的，可以在 Windows RT 上运行。

不管怎么说，无论你是压根没破解还是只打开了测试模式，都还是建议用 `Tegra_Jailbreak_USB_v1.6`，然后`Install Golden Keys` → `Install Yahallo` → `Uninstall Golden Keys` 三步走，再打开 UMCI Audit Mode，这样可以一劳永逸。

## 此应用无法在你的电脑上运行。若要找到适用于这台电脑的应用，请打开 Windows 应用商店。

如果你是打开 ProductPolicyEditor 遇到此报错，请看本文章另一个专指 ProductPolicyEditor 的章节。

这个报错原因有好几种，一般是：

- 你下的软件就不是 ARM 的，是 x86/x64/ARM64 的，不能在 Windows RT 上运行。
- 你下的软件是只能在 Win10 上运行的，在 Win8.1 上不能用。 RT8.1 和 RT10 同理。
- 你没有破解桌面应用限制。

关于破解桌面应用限制，还是建议用 `Tegra_Jailbreak_USB_v1.6`，然后`Install Golden Keys` → `Install Yahallo` → `Uninstall Golden Keys` 三步走，再打开 UMCI Audit Mode。

## Windows RT 系统没有 Windows Media Player 吗？

确实被微软砍掉了。

RT8.1 的话，可以在恢复环境（或 U 盘启动）的命令提示符里面打补丁装上 Media Player。这个就问问群友吧。

## 怎么刷正常系统

刷不了。

要不然你足够有钱，可以重新设计电路排布、UEFI 固件等等，给它换一个其他架构的 SoC 芯片。

## 我装的系统有“开始”菜单，怎么在开始菜单和开始屏幕之间切换？

右键任务栏，点击属性，如果有“‘开始’菜单”这个选项，那就可以设置了。

但如果是“跳转列表”，说明你这个 RT8.1 系统没有“开始”菜单。

## 在黑底白字界面，用 Touch Cover 键盘盖没反应

Surface RT 在这个界面确实不能用键盘盖，只能用外接键盘。如有必要，你需要 USB 集线器。

Surface 2 在这个界面一般可以用键盘盖操作。

值得注意的是：Windows Boot Manager 界面一般按“开始”键不能起到 Enter 键作用，但是 Secure Boot Debug Policy 界面按“开始”键可以起到 Enter 键作用。

## PowerShell 变成了 ConstrainedLanguage，不能运行 MAS

破解安全启动并开启 UMCI Audit Mode 之后，PowerShell 应该会变成 FullLanguage。

RT10 倒是可以导入一个给 Windows 10 S 用的产品策略文件进行破解，RT8.1 目前没办法，只能破解安全启动并开启 UMCI Audit Mode。

但如果你使用的是不能破解安全启动、又暂时用不了 RT10 系统的 Lumia 2520，那就没办法了。

# Windows RT 常见问题（Appx 侧载相关）

## 已处理证书链，但在不受信任的根证书中终止。

## 证书链在不受信任的根证书中进行处理，但也在其中终止

说明你这个 appx 软件包的签名没有添加信任。得先添加信任，才能安装软件。你可以认为每一个 Appx 软件在安装之前，都要先把它添加信任。

手动添加的方式较为繁琐，你可以跟着 [【Windows RT 设备折腾教程 第5节 破解系统的侧载和安装软件】 【精准空降到 10:29】](https://www.bilibili.com/video/BV1zWB6BkEmb/?share_source=copy_web&vd_source=9936929ca54ad7d58b7c528f8cb20937&t=629)这里讲的方法进行手动添加信任。

现在有了 Angra 做出来的 AppInstaller，你可以用这个东西安装 Appx 软件包，它能够自动添加信任，无需繁琐的手动添加。

一般来说软件包在发布时会附上 cer 证书文件，但其实不要这个 cer 文件也可以添加信任。

具体参考上面教程最后那一段，怎么从 Appx 软件包里面“抠出来”公钥进行添加信任，或者用 AppInstaller 为您自动添加信任。

> 在 Windows RT 上，你还是需要先破解桌面应用侧载限制，才能使用 AppInstaller。
> 曾几何时，AppInstaller 没有 Windows RT 的版本，但是现在已经有了，可以用了。

## Windows 无法安装程序包，因为此程序包依赖于一个找不到的框架。

## Windows 无法安装程序包，因为找不到此程序包所依赖的另一个程序包。

试着看一下报错里面是不是说到了其他软件包，比如：

- Microsoft.WinJS.1.0
- Microsoft.WinJS.2.0
- Microsoft.VCLibs.110.00

如果报错一闪而过，那就用手机拍视频，然后静止回放，看报错内容提到什么软件包名了没。

那么，去其他地方找找有没有这些运行库，然后先安装这些运行库，再来安装你想要安装的 Appx 软件。

但是说一下，依赖包一般是微软官方签名，且“不具有可交互界面”，所以依赖包可以直接安装，不需要添加信任，也不需要事先重新签名。

## 无法打开这个应用，请去 Windows 应用商店查看……

这个原因有很多，先说最有可能的情况。

无论如何，先把刚装上这个打不开的卸载掉。

无论如何，先把刚装上这个打不开的卸载掉。

无论如何，先把刚装上这个打不开的卸载掉。

你应该事先已经破解了商店应用侧载限制才对。要是没有的话，那无论什么签名的软件，即使能装上，装上也打不开。

还是请先卸载，然后破解商店应用侧载限制，再来安装软件。

如果你确定你已经破解了侧载限制，但装上还是这个报错，那么接下来看你的包是不是微软商店签名，是的话就不行。

右键你刚才安装的 Appx 软件包，打开属性。

点击上面的“数字签名”，看一下“嵌入式签名”，应该会有一个签名。

“点一下”那个签名，然后“详细信息”或者“查看证书”按钮应该就可以点击了。

点击“详细信息”或者“查看证书”，然后瞪大你的眼睛，看一下，是不是“名称”是类似于这样的：

19198101-1145-CDEF-DABC-114514364931

然后看下面的“副署”，“副署”的名称是不是“Microsoft Time-Stamp Service”？

如果是，那你这个软件包就需要用 Angra 做的 Resign Tool 重新签名，变成一个“其他签名”，才能安装。

因为你现在这个是当年程序员往微软商店提交的时候，微软商店默认给的签名。

这种签名的软件，Windows 会尝试检测你这个是不是商店里下的，如果是“歪门邪道”安装的，那就看似能安装，实际上安装了打不开。

那么你就得先把这个装上打不开的先卸载掉，然后让它变成“其他签名”，再把这个“其他签名”添加信任，再安装“其他签名”的软件，才能打开这个软件。

而破解侧载限制则是允许“歪门邪道”安装的“其他签名”的软件可以打开。

如果是 Win10 系统，也可以试着打开“旁加载模式”。这样的话，应该不用重新签名，直接装上就能用。

> Resign Tool 目前不能在 Windows RT 系统上运行。需要 x86/x64/ARM64 电脑。签好之后再复制到你的 RT 平板上去。

## 软件包必须具有受信任的签名。

你现在这个软件包不知道为啥，当时那个人没有签名就发出来了，Windows 不能保证这个软件在发布之后没有被篡改或者投毒。

你需要用 Angra 的 Resign Tool 重新签名这个软件包。

> Resign Tool 目前不能在 Windows RT 系统上运行。需要 x86/x64/ARM64 电脑。签好之后再复制到你的 RT 平板上去。

## 根据当前系统时钟或签名文件中的时间戳验证时要求的证书不在有效期内。

## 从位置......中打开程序包失败。

“从位置......中打开程序包失败。”的报错有多种可能，但很可能就是因为签名用的证书已过期，跟“不在有效期内”一样。

你将需要右键属性→数字签名→“点一下”那个签名的具体条项，然后“详细信息”或者“查看证书”按钮应该就可以点击了，点击打开详细信息。

是不是显示“该证书已过期，或者尚未生效。”？

那么你将需要用 Resign Tool 重新签名这个软件包，这样这个软件包的签名就会变成“近几年”，然后再进行安装。

或者，将系统日期修改到有效日期范围之内，再安装这个软件包，再把系统日期改成正确的现在日期。

> 如果是那种最近新做出来的程序包、又好像确实有一年多没更新版本了，那往往程序员发布的版本是 Visual Studio 直接打包出来的软件包，使用了 Visual Studio 要求的开发者测试证书，有效期只有一年。
> 
> 这个测试证书到期之后，需要程序员自己更换新的测试证书，并打包再发布一个新版本。
>
> Resign Tool 目前不能在 Windows RT 系统上运行。需要 x86/x64/ARM64 电脑。签好之后再复制到你的 RT 平板上去。

## 为了保证安全，已用密码保护私钥。为私钥键入密码。

这个是要求你输入密码，但没说密码不能是空密码，你可以先试一下不输入密码，直接点击“下一步”。

如果空密码输进去不对？那一般来说给你发 pfx 文件的人会告诉你 pfx 的私钥密码的吧？

如果人家没告诉你密码，然后空密码还不对？

那就假装不知道 pfx 文件，再找找，有没有 cer 文件？

只是添加信任的话，咱们只需要公钥就行了。私钥是人家签名的时候用的，原则上跟验证码一样，不能让别人知道，要不然别人就可以冒充他的身份签发文件了。

cer 文件里面只有公钥，按理说人家发个 cer 文件就行了，所以人家只会给你发 Appx 软件包和 cer 证书文件。

要是找不到有 cer 文件，那就按照[【Windows RT 设备折腾教程 第5节 破解系统的侧载和安装软件】 【精准空降到 14:43】](https://www.bilibili.com/video/BV1zWB6BkEmb/?share_source=copy_web&vd_source=9936929ca54ad7d58b7c528f8cb20937&t=883)的方法，从 Appx 软件包里面“抠出来”公钥进行添加信任。

或者直接用 Angra 做的 AppInstaller 进行安装，自动从 Appx 软件包里抠出公钥添加信任。

## 播放视频时，显示“你的应用程序需要更新。要继续使用此应用程序，请在 Windows 应用商店中获得最新的版本”。

是有自己下载安装包然后手动更新的方法的，但你还需要找软件包。我网盘里倒是有。

但是我们建议直接改用 Power Media Player 看视频，更好用。它以前叫 PowerDVD。

## Power Media Player 怎么激活专业版？

激活码 PDRFXRKC。 不能粘贴，只能手敲。

## 无法获取价格，请稍后再试。

商店已关停，所有游戏内购均已无法购买。水果忍者（切西瓜）的话，倒是可以替换存档文件修改街机模式和禅模式的试玩次数。[【Windows RT 设备折腾教程 第5节 破解系统的侧载和安装软件】 ](https://www.bilibili.com/video/BV1zWB6BkEmb)后半段讲了怎么替换。

## 你需要权限才能执行此操作，你需要 TrustedInstaller 提供的权限才能对此文件进行更改

注意，这里是“你需要权限”，不是“你需要提供管理员权限”。如果是“你需要提供管理员权限”，那么一般你可以点击“继续”按钮。

将文件的所有者改为你自己（或者 Users 群组），然后再为自己（或者 Users 群组）赋予允许完全控制的权限。

> 注意！千万不要对 WindowsApps 文件夹这么做！
> 想要修改 WindowsApps 的权限的话，一定要格外小心，不敢这么简单粗暴！还是问问群友比较好！
> 一旦一些特殊权限条项被不小心弄没了，那你这个 Win8 系统就相当于是废了！
> 除了电脑设置和照相机、照片之外，所有的商店应用都将打开闪退！

## Microsoft Office 无法找到此应用程序的许可证，尝试修复失败或者已被取消。Microsoft Office 现在将立即退出。

你可能关闭了 sppsvc。

这也是[《在2024年为Windows8.x系列成功侧载第三方metro应用 复活你的Surface RT!》](https://www.bilibili.com/video/BV1XS421w7uX/)这个教程的副作用。

建议重新打开 sppsvc，然后用[【Windows RT 设备折腾教程 第5节 破解系统的侧载和安装软件】 ](https://www.bilibili.com/video/BV1zWB6BkEmb)的方法重新破解侧载。

你之前在 sppsvc 关闭期间安装的 Appx 软件可能会全都不能打开，只能卸载再重新安装。

# Windows RT 常见问题（Lumia 2520）

强烈建议拆除并扔掉已经鼓包的 Lumia 2520 电池，以防起火。

## 能装 RT10 系统吗？

目前只能启动为 0.9GHz，所以会非常卡，不建议使用。

不过倒有一点利好的消息：即使是 Golden Keys 已被封堵的 Lumia 2520 ，也还是可以启动 RT10 系统的，无需开启测试模式。

可以到转圈阶段，只是驱动 qcpep 还是什么的有问题，会导致蓝屏。

## Yahallo 给 Lumia 2520 是不是用不了？

就是用不了。只能开启测试模式凑合。

## 安装 Golden Keys 立即报错 0xc000000d

没办法了，已经被永久封堵了。理论上 9008 模式或许可以逆转封堵，但是还没有发现怎么进入 9008 模式。只能用 /TŅSTSIGNING 的方法开启测试模式凑合用了。

## Power Keyboard 在 Windows Boot Manager 界面能用不？

这一点 Lumia 2520 十分难得，不仅 Power Keyboard 可以在 Windows Boot Manager 界面按键操作，而且你甚至可以将 U 盘插在 Power Keyboard 上，然后开机的同时按下音量上键，平板会从 Power Keyboard 连接的 U 盘上启动。不只是 Lumia 2520 自身的 USB 口才能用于启动，

## 输入 /TŅSTSIGNING 指令报错指定的设置命令无效。参数错误。

请注意必须使用管理员身份的 PowerShell ，不能使用命令提示符。

/TŅSTSIGNING 的那个 'Ņ' 是 U+0145，和 N 完全不同。

完整的指令是这样的：

> bcdedit /set {current} loadoptions ' /TŅSTSIGNING'

注意必须是单引号，并且第一个单引号和斜杠之间需要有一个空格。

## 即使设置了 /TŅSTSIGNING 启动参数，还是没有打开测试模式。

请重装 RT8.1 系统。

## MicroHDMI 线插上没用。

换一根线。

Lumia 2520 就是会挑线，有的 HDMI 线在别的设备上插上能用，在 Lumia 2520 上就是不能用。

## 装上 Power Keyboard 之后，平板电脑马上就黑屏。

这个 Power Keyboard 可以说是废了，考虑扔掉它吧。它永远让平板电脑误以为当前处于盒盖状态，虽然你可以调整控制面板里面的电源选项，让盒盖的时候不要进入睡眠状态，但是你会发现最关键的 USB 口还是不能用。

## Lumia 2520 本身没有 USB 口吗？

有一个，你需要买一个 microUSB 的 OTG 转接线。

## 有的 USB 集线器/扩展坞插上之后不能使用。

我这就是这样的，再买一个那种“正规”或者说“可靠”一点的扩展坞吧。

## Lumia 2520 开机发现绿灯反复闪烁，难以开机。

这一般是因为你拆除了电池，且使用了非原装充电器。建议将就着用吧，或者买一个原装充电器。

但是不建议买原装充电器，有漏电品控问题。

## 拆除屏幕后，Lumia 2520 会在长时间运行时自动关机。

可能是 SoC 那里太烫了。本来靠屏幕散热的，你拆了屏幕就不好散热了。建议买一个给 NVME 固态硬盘用的那种散热片，贴上去。

# Windows 8 常见问题

其实 Windows 8 相比 Windows RT 问题少了很多，主要还是 Appx 侧载相关的。请参照本文针对 Windows RT 的相关章节。

## 你录制的教程第 5 节是给 RT8.1 用的，正常 Win8.1 可以照做吗？

[【Windows RT 设备折腾教程 第5节 破解系统的侧载和安装软件】 ](https://www.bilibili.com/video/BV1zWB6BkEmb)

区别就一个：你看到 RT 下下来是一个叫 tokens 的文件夹，视频里将 tokens 文件夹整个替换了。

而 x86/x64 的 Win8.1 你看到给的是一个叫 EmbeddedIndustryE 的文件夹。

对于 x86 和 x64，把 C:\Windows\System32\spp\tokens\skus 打开，修改权限允许自己完全控制，然后把里面原先的东西都删掉

（比如说 Professional ，或者 CoreCountrySpecific 之类的，都删掉）

再把 EmbeddedIndustryE 放进 skus 这一层里面

最后你操作完了，就是会有 C:\Windows\System32\spp\tokens\skus\EmbeddedIndustryE 这个文件夹

然后就可以以管理员身份运行那个 a.bat 了。完事。

对于 ARM（RT）的话，skus 里面原先一般就是 CoreARM

但是咱们需要把 C:\Windows\System32\spp\tokens\ 一整个允许自己完全控制，然后一整个全都删掉

不只是里面那个 skus，是 tokens 这一层都要换

然后把给的 tokens 一整个放进去，再以管理员身份运行 a.bat，就跟视频里一样。

## 输入法第一次本该出现选字框时却不出现选字框，之后正常

谁知道微软是不是为了逼你升 Win10 故意的，只能装个别的输入法了。 RT8.1 就只能忍着了。

## 此服务当前不可用。请稍后再试。

Windows 8.1 大抵是再也登不上微软帐号了，我们都登不上，都是这个报错。

## 此 OneDrive 应用不能用于同步个人 OneDrive，因为计算机运行的是 Windows 8.1。请使用内置的应用同步个人 OneDrive。

没办法，Win8.1 “内置”的 OneDrive 已经停服了，你现在这个单独安装的 OneDrive 只能登录工作账户。再加上现在一整个微软账号也登不上了。

## 若要同步你的 OneDrive 文件，你需要转到“电脑设置”更新 Windows。

Win8.1 的 OneDrive 已经不能用了，从 2022 年 5 月份就这样了。说是 Windows 需要更新，更新了也没用。再加上现在一整个微软账号也登不上了。

# Windows Phone 常见问题

## WP8.1 的 Files 应用现在可以在哪下？

挺不好找的，不过我网盘里有。

## 安装 xap 软件报错“找不到指定的模块。”

很可能你需要安装完整的 Visual Studio 2015 Community Update 3。

安装时需要勾选“Windows 和 Web 开发”→“Windows 8.1 和 Windows Phone 8.0/8.1 工具”→“工具和 Windows SDK”这一项。

然后不要用刷机迷，要用开始菜单里的“Windows Phone Application Deployment 8.1”进行安装。

刷机迷带的是精简版 WPSDK，容易出问题，它带的有些组件比官方版新，导致自行安装官方完整版也不一定能解决问题。

如果“Windows Phone Application Deployment 8.1”也报错“找不到指定的模块。”，那应该是没办法了，我当时最后是重装系统了。
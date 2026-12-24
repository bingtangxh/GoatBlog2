---
title: Windows 8、RT、Phone 常见问题
categories: [常见问题]
author: bingtangxh
date: 2026-12-23 22:17:00
updated: 2026-12-23 22:17:00
description: 编写与发布较早的教程可能反而在技术社区或社交平台当中占据了更靠前的搜索优先度，导致一些早已解决的问题却反复有人提问。
---

# Windows RT 常见问题（Surface 或联想）

## 该值受安全引导策略保护，无法进行修改或删除。

不要再看任何让你启用测试模式或者运行 `testsigning on` 指令的教程了。那个过时了。

首先，确认一下你的 Golden Keys（也叫 Secure Boot Debug Policy）有没有安装好。

有没有操作过一个黑底白字的界面，让你在 Decline 和 Accept and Install 里面选一个？

请改用 `Tegra_Jailbreak_USB_v1.6` 这一套越狱工具（我的教程第 4 节），Golden Keys 和 Yahallo 组合拳（`Install Golden Keys` → `Install Yahallo` → `Uninstall Golden Keys` 三步走），然后再启用 UMCI Audit Mode。

这样，你就可以运行桌面应用了。

虽然说这时候你就没必要再试着打开测试模式了，但是这时候你其实可以再多此一举去打开测试模式，不会报错“该值受安全引导策略保护”了。

如果还遇到问题，就接着回到这篇文章，照着报错提示查找解决方法。

如果你发现，你明明选择了 Accept and Install，电脑也黑屏重启了（没有立即报错 0xc000000d），但还是报错“该值受安全引导策略保护”，那你将需要清空内置存储并重装系统。

用那种要你 diskpart 然后 clean 的教程，或者照着这个教程（有报错 0xc000000d 也看这个）：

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

> Resign Tool 目前不能在 Windows RT 系统上运行。需要 x86/x64/ARM64 电脑。

## 软件包必须具有受信任的签名。

你现在这个软件包不知道为啥，当时那个人没有签名就发出来了，Windows 不能保证这个软件在发布之后没有被篡改或者投毒。

你需要用 Angra 的 Resign Tool 重新签名这个软件包。

> Resign Tool 目前不能在 Windows RT 系统上运行。需要 x86/x64/ARM64 电脑。

## 为了保证安全，已用密码保护私钥。为私钥键入密码。

这个是要求你输入密码，但没说密码不能是空密码，你可以先试一下不输入密码，直接点击“下一步”。

如果空密码输进去不对？那一般来说给你发 pfx 文件的人会告诉你 pfx 的私钥密码的吧？

如果人家没告诉你密码，然后空密码还不对？

那就假装不知道 pfx 文件，再找找，有没有 cer 文件？

只是添加信任的话，咱们只需要公钥就行了。私钥是人家签名的时候用的，原则上跟验证码一样，不能让别人知道，要不然别人就可以冒充他的身份签发文件了。

cer 文件里面只有公钥，按理说人家发个 cer 文件就行了，所以人家只会给你发 Appx 软件包和 cer 证书文件。

要是找不到有 cer 文件，那就按照[【Windows RT 设备折腾教程 第5节 破解系统的侧载和安装软件】 【精准空降到 14:43】](https://www.bilibili.com/video/BV1zWB6BkEmb/?share_source=copy_web&vd_source=9936929ca54ad7d58b7c528f8cb20937&t=883)的方法，从 Appx 软件包里面“抠出来”公钥进行添加信任。

或者直接用 Angra 做的 AppInstaller 进行安装，自动从 Appx 软件包里抠出公钥添加信任。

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

这个本质上和上面“闪一下品牌 logo 直接黑屏关机”是一样的，只不过没那么严重。但还是建议重装系统，挺不好排查的。

它那个“自动修复”稍微严重一点的问题都修复不了。垃圾。

## 无法启动此程序，因为计算机中丢失 MSVCP140.DLL 。尝试重新安装该程序以解决此问题。

## 无法启动此程序，因为计算机中丢失 VCRUNTIME140.DLL 。尝试重新安装该程序以解决此问题。

## 无法启动此程序，因为计算机中丢失 UCRTBASE.DLL 。尝试重新安装该程序以解决此问题。

## Rainmeter.dll load error 126

缺少这些 DLL。一般来说，你可以试着安装 Visual C++ Redistributable。也就是我网盘里的 `vc_redist_arm_2015`。最好是把其他版本（2013 2012）都装上。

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

## Windows RT 系统没有 Windows Media Player 吗？

确实被微软砍掉了。

RT8.1 的话，可以在恢复环境（或 U 盘启动）的命令提示符里面打补丁装上 Media Player。这个就问问群友吧。

## 怎么刷正常系统

刷不了。

要不然你足够有钱，可以重新设计电路排布、UEFI 固件等等，给它换一个其他架构的 SoC 芯片。

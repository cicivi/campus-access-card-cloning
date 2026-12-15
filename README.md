# 校园门禁卡复刻实践：IC/NFC 卡、Mifare 扇区与读写卡

> [!CAUTION]
> **✍️ 郑重声明：本文完全由真人手敲写作，未使用任何 AI 生成，所有资料/图片的搜集、整理工作均为亲力亲为。**

> **📌 本文原载于 LINUX DO 论坛：[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> 《记一次破解校园门禁的经验和所学》](https://linux.do/t/topic/216481)。出于灾备存档需要，现备份于本仓库。本人系原文作者 @<!-- -->JUMP，欢迎转载与二次创作，请注明作者及原文出处。**

<p><img src="images/linuxdo-stats-widget.svg" width="636" height="40" alt="LINUX DO 论坛数据（截止至 2026.12）：浏览 5,442，点赞 469，评论 154，142 人参与"></p>

先介绍下背景，楼主是一名普通双非院校的大学生，有幸分宿舍分到全校档次较高的那几栋 🥳，有独立卫浴、上床下桌以及智能门锁。门锁是刷一卡通录入的，进出都需要刷卡，较为不便，于是便萌生了用手机模拟NFC的想法。

楼主所用手机为小米11，也更新到了澎湃OS，但反复尝试录入一卡通后，发现门锁并不会响应，百思不得其解 🧐。于是花了一点功夫详细学习了一些关于门禁卡的知识，最终解决了这个问题 😎，也顺便在此总结经验分享给佬友。

## 常见卡类型

目前我们接触到的门禁卡、电梯卡、水卡等等，基本上可以分为两大类，ID卡与IC卡。

<p><img src="images/01-nfc-tag-scan.jpg" alt="" height="290"> <img src="images/02-contactless-entry-demo.jpg" alt="" height="290"></p>

## ID卡与IC卡的区别

ID卡全称「Identification Card」，即「身份识别卡」，容量有限，故只能存储卡号，理论上也不可重复擦写，且安全性很差，现在淘宝就可以买到可以更改卡号的白卡。目前已经不是主流方案，下文也不做介绍。因为卡自身无存储的原因，卡片持有者的权限、功能完全依赖于联网系统，优势在于卡和读卡器便宜。此外ID卡多使用低频通讯（125Khz）。

IC卡全称「Integrated Circuit Card」，即「集成电路卡」，带存储器，数据可以分区，可以加密。IC卡所记录内容可反复擦写，甚至带微处理器CPU，即所谓的CPU卡。由于卡自身可以记录卡号、用户资料、权限、消费余额等信息，故可脱离联网系统。多使用高频（13.56MHz）。

## 如何分辨ID卡与IC卡

<p><img src="images/03-card-type-identification-part1.jpg" alt="" height="460"> <img src="images/04-card-type-identification-part2.jpg" alt="" height="460"></p>

## IC卡主要类型

1️⃣ M0卡（Mifare UltraLight 卡）：高频低成本卡，出厂固化 UID，可存储修改数据（例：地铁卡，公交卡），等同于M1卡的精简版，容量和功能都大打折扣。

2️⃣ M1卡（MIFARE Classic 卡）：别称有Mifare Standard，Mifare S50，Mifare S70，MF1等，也是最普遍、出货量最大的一种（例：学生卡，饭卡，门禁卡）。

🚀 🚀 🚀 判断是M0卡还是M1卡，可以通过SAK值。

<p><img src="images/05-sak-value-reference.png" alt="" width="520"></p>

3️⃣ CPU卡：顾名思义，内置微处理器和随机数发生器，搭载COS片上操作系统，广泛用于金融领域，比如常见的银行卡。同时随着M1卡漏洞层出不穷，CPU卡也会逐步取代成为未来。对于咱们来说不算得好消息，因为破解CPU卡犹如天方夜谭，顶多通过复制UID到手环或者白卡里面，使用部分门禁功能。

4️⃣ CPU模拟卡：CPU模拟卡由CPU部分7K以及M1部分1K组成。

> CPU模拟卡目前只能破解其中M1部分，CPU区域数据目前依旧是没有破解的可能，其M1部分破解出来以后，如果扇区内有数据，可以尝试将数据写入到UID卡中，然后测试UID卡是否可以使用电梯，根据目前的情况来说90%的CPU模拟卡数据复制到UID中无法使用电梯，仅仅能打开门禁。

> 这种情况就说明，这张CPU模拟卡一定有CPU的交互，可能有M1部分的交互。早期部分小区破解了CPU模拟卡以后，可以复制到UID进行使用，其原因是因为物业没有启用CPU部分，将CPU模拟卡当M1卡使用，另一种是早期电梯不会同时检测CPU交互和M1交互，检测到M1部分有交互电梯就可以运行。

🚀 🚀 🚀 以上四种为正规卡，下面出现的都是用于破解复制的非正规卡。

1️⃣ UID卡（Mifare UID Chinese magic card）：国人发明，国外称「中国魔术卡」，0扇区可以随意修改，达到模拟原卡的能力，但现在许多读卡系统可以通过检测是否回应后门指令，来屏蔽它，即「UID防火墙系统」。

2️⃣ CUID卡：是UID卡的升级版，区别在于UID卡是通过指令修改0扇区，CUID使用的是常规密码验证的方法写0扇区，不响应后门指令(magic指令)，故不会被检测出。

3️⃣ FUID卡：同样是对UID卡的升级，但是相较于CUID只能写一次，FUID卡写完自动固化UID所在分区，就等同M1卡，但是一旦写错卡就彻底报废。

4️⃣ UFUID卡：FUID的再升级版，可以手动固化（锁卡），此外同时具有上述一切优点。

5️⃣ GUID卡:专门应对滚动数据的复制卡。

😋 😋 此外淘宝还售卖一些冷门的类型卡，比方KUID卡、SUID卡、NUIC卡等等，虽然介绍很牛逼，但是几乎没看过有教程提到。

🍌 🍌 其实这些卡还可以分为接触式与非接触式（感应式），区别在于是否露出金属触点，如下图：

<p><img src="images/06-contact-vs-contactless-card.jpg" alt="" width="620"></p>

🍎 🍎 对于非接触卡，内部环卡一周有金属线圈，如果卡断了，就无法读卡了。但像银行卡，兼具芯片与线圈，粘起来还是可以用ATM来取钱的，只是无法刷卡付款。

<p><img src="images/07-contactless-card-antenna-layout.jpg" alt="" height="275"> <img src="images/08-chip-card-damage-demo.jpg" alt="" height="275"></p>

## IC卡破解的原理

标准 Mifare 1 卡的 EEPROM 被划分为 16 个扇区（Sectors），其中每个扇区由 4 个数据块（Blocks）组成，每个数据拥有 16 个字节（Bytes）：

<p><img src="images/09-1k-card-memory-layout.jpg" alt="" width="600"></p>

这里只介绍与我们复制门禁相关的0扇区，其中存放着卡号与厂商信息，卡号异或值可以通过前8位卡号计算得到：

<p><img src="images/10-sector0-data-format-xor.png" alt="" width="690"></p>

所有扇区的第3块都存放两个密钥，keyA和keyB，默认值为12个F或0，转换为二进制为48个1或者0。中间为控制码，默认值为 FF078069 ，即只读取验证A密码，常见还有 08778F69，即A密码可见可读，B密码不可见可写。对于M1卡的读写都需要A密码或B密码。于M1卡的结构及读取权限特点，M1卡又可以分为**非加密**、**半加密**、**全加密**三种类型。不过这已经不重要了，M1卡的加密逻辑早已被公开，所以所有的M1加密卡都可以被破解。

**破解门禁主要就是复制0扇区的内容，下面开始正式动手。**

## 一、查卡类型

这里可以下载APP：***Mifare Classic Tool***，亦可用下文所提专业设备。如图，SAK值为28，属于CPU模拟卡，也是楼主所在学校一卡通的类型。这种卡有两个数据存储区，CPU区和M1区。SAK08则是普通M1卡；SAK20是纯CPU卡，无解。

<p><img src="images/11-tag-info-scan.jpg" alt="" width="210"></p>

## 二、解卡内容

准备的硬件有 Type-C 数据线、电脑、手机、PCR532 或者 PM3（Proxmark3）等读卡器设备，这些在 PDD 或者某宝搜索关键词就可以购得，花样繁多，选个便宜的即可，当然有需求也可以上变色龙、熊猫PN2这些高级货。

<p><img src="images/12-reader-shopping-listing.jpg" alt="" height="425"> <img src="images/13-reader-device-comparison.jpg" alt="" height="425"></p>

这里楼主以 PCR532 配套软件（[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> 下载地址](https://www.rfidfans.com/thread/9)）为例，将读卡器连接到笔记本后，打开软件➡️选择端口➡️安装驱动➡️开始解卡。

<p><img src="images/14-desktop-software-interface.png" alt="" width="690"></p>

（ 🔥 🔥 🔥 端口不清楚的可以在「设备管理器」中查看：）

<p><img src="images/15-com-port-device-manager.png" alt="" width="460"></p>

读得数据后将CUID卡贴或者水滴卡放置于NFC感应区，「一键写卡」就行了，没有任何难度。

<p><img src="images/16-card-writing-setup.jpg" alt="" width="210"></p>

## 在手机端的操作（借用酷友的图）：

> 首先安装并且打开PCR532软件，然后手机连接PCR532设备，连接顺序是手机插OTG转接头，然后通过数据线连接到PCR532设备，第一次连接会提示认证设备，认证后，软件会发现设备，点击选择设备连接，连接成功来到功能界面。

<p><img src="images/17-phone-otg-connection.jpg" alt="" width="340"></p>

> 点击“一键读写”功能后，会弹出这个窗口“OTG转串口”，点击弹出的窗口，这里提示设备“初始化成功”就表示连接成功，设备可以正常使用。

<p><img src="images/18-dump-filename-prompt.jpg" alt="" width="340"></p>

> 点击之后，它会询问“是否编辑数据”，因为我是直接复制门禁卡，所以不需要编辑，点击“否”，接下来把cuid卡换上去，点击“一键写卡”功能。

<p><img src="images/19-dump-complete-screen.jpg" alt="" width="340"></p>

> 最后提示“64 of 64”，“-----结束-----”就代表写卡完成，卡片已经复制好了。

## 三、写卡数据

读到这里，大家可能会问，楼主的宿舍门锁只检查0扇区，为什么不直接用手机自带NFC呢？确实，室友的华为、VIVO机型都可以直接复制，但小米不行。原因在于0区块后16位的厂商码，一般门禁系统不校验这里，但是楼主学校恰恰加了这么一道坎。 😤 😤 😤

<p><img src="images/20-sector0-data-notes.jpg" alt="" width="690"></p>

通过Google查阅，也有前人遇到相同问题，以下来自 V2EX 的解释:

<p><img src="images/21-forum-discussion-screenshot.png" alt="" width="690"></p>

也看到有说最新的小米14已经支持写入厂商代码，做到完美复制，但是楼主木有。。。

> 于是楼主做了一些变通，使用CUID卡贴附在手机背面，也算取巧了。。。 🥴

<p><img src="images/22-card-sticker-listing.jpg" alt="" width="290"></p>

> 🤑 🤑 🤑 CUID卡贴一张成本也就在 ¥1.5 ~ 2.0 之间，支持定制图案，效果也不错。建议尽量选直径大一些的，线圈越大识别灵敏度越高。

## 四、进阶玩法

1️⃣ 用小米手环模拟CUID卡中的数据，也就是将CUID白卡作为一个「中转/空壳」，避免手环自身出于 “安全” 原因 只提供模拟非加密门禁卡的功能（就是全卡都是默认密码FFFFFFFF） ，实现手环刷门禁。

<p><img src="images/23-band-with-card-demo.jpg" alt="" width="540"></p>

2️⃣ 利用NFC戒指实现刷门禁、刷电梯，类似原理，如图：

<p><img src="images/24-nfc-ring-demo.jpg" alt="" width="540"></p>

## 五、扩展阅读

1️⃣ iPhone 手机实现 NFC 刷门禁：

> 最后，iPhone 也可以尝试到物业写卡。不过由于物业的态度各不相同（有的物业工作人员不是不愿意给你加，而是他本来就不会），不太推荐这种方式。操作成功后就能像刷交通卡一样，用手机刷门禁解锁以及按电梯。 具体操作方式是，钱包里创建一张交通卡，然后带着这张卡去物业，让物业把这张卡读写进门禁管理系统（没错，是把你的卡添加到系统而不是让系统给你写卡）。 iPhone 交通卡添加到物业的管理系统这一步，其实就是把你的卡信息添加进去，只读取、不修改。

2️⃣ 门禁卡延期、破解电梯卡滚动码、改楼层号等：

[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> 梯控、IC卡滚动码防复制原理和破解](https://nfctool.cn/4465/elementor-4465)

[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> 滚动码的破解方法](https://www.cnblogs.com/strengthen/p/16083954.html)

> **指路该领域的某专业论坛，[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> 52梯控论坛](https://52tikong.com/) 👏 👏 👏**

## 结束语

哈哈哈哈哈哈哈，终于码完了 😴，很开心 😎。其实本文里真正动手操作的步骤没多少，只是楼主想借此机会学一些新东西，毕竟生命的意义就在于折腾不止呀 😇。在此向文中引用的部分的作者致谢，是站在你们的肩膀上我才能写出这篇心得，同时受限于硬件条件，本文也引用了不少其他教程中的图片，也同时向作者们表达谢意 🤗。附上一部分参考文章链接，如有纰漏还请见谅，也请佬友对本文不吝赐教、指正错误 💕。

参考链接：

[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> RFID第一期——各种IC卡和ID卡详解](https://www.bilibili.com/read/cv25025721/)<br>
[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> 门禁卡有什么可折腾的 - 到手机、卡包、手环](https://sspai.com/post/70462)<br>
[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> IC卡、ID卡、CPU卡、RFID和NFC的区别](https://blog.nnwk.net/article/1)<br>
[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> NFC、 RFID还有 IC、 ID卡这些都是什么（科普向）中](https://www.coolapk.com/feed/17706833)<br>
[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> CPU模拟卡简单介绍](http://pm3.echo.cool/index.php/2019/03/23/cpu%E6%A8%A1%E6%8B%9F%E5%8D%A1%E7%AE%80%E5%8D%95%E4%BB%8B%E7%BB%8D/)<br>
[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> \[原创\]记一次分析CPU卡的经过](https://bbs.kanxue.com/thread-254789.htm)<br>
[<img src="images/external-link.svg" width="14" height="14" alt="" align="absmiddle"> 如何只用手机将饭卡/水卡等卡片模拟进手环/手机呢](https://www.coolapk.com/feed/17688612)

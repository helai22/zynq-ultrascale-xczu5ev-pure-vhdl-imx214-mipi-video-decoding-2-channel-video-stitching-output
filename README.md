![语言](https://img.shields.io/badge/语言-VHDL_(IEEE1364_2001)-9A90FD.svg) ![部署](https://img.shields.io/badge/部署-vivado-FF1010.svg)

| [中文](#cn)  |  [English](#en)

<span id="cn">Zynq UltraScale+ XCZU5EV 纯VHDL解码 IMX214 MIPI 视频，2路视频拼接输出，提供vivado工程源码和技术支持</span>
===========================

# 1、前言

FPGA图像采集领域目前协议最复杂、技术难度最高的应该就是MIPI协议了，MIPI解码难度之高，令无数英雄竞折腰，以至于Xilinx官方不得不推出专用的IP核供开发者使用，不然太高端的操作直接吓退一大批FPGA开发者，就没人玩儿了。

本设计基于Xilinx的Zynq UltraScale+ XCZU5EV 开发板，采集2路IMX214 摄像头的4Line MIPI视频，IMX214 摄像头引脚接Zynq UltraScale+ XCZU5EV 的LVDS BANK，经过MC20901芯片将IMX214 的MIPI信号转换为LVDS信号输出给FPGA，然后CSI2 RX模块输出Bayer视频，再经过Bayer转RGB模块输出RGB视频，再经伽马矫正模块增强图像质量，然后调用2个Xilinx官方的Video Scaler 做图像缩放，将输入的1920x1080视频缩小到960x1080；

然后调用2个Xilinx官方的VDMA将图像送入PS端的DDR3中做三帧缓存后读出；

最后通过板载的DP接口将视频输出显示器；

本文详细描述了FPGA 纯VHDL解码 IMX214 MIPI 视频，2路视频拼接输出的设计方案，工程代码编译通过后上板调试验证，可直接项目移植，适用于在校学生做毕业设计、研究生项目开发，也适用于在职工程师做项目开发，可应用于医疗、军工等行业的数字成像和图像传输领域；

提供完整的、跑通的工程源码和技术支持；

工程源码和技术支持的获取方式放在了文章末尾，请耐心看到最后；

关于MIPI协议，请自行搜索，csdn就有很多大佬讲得很详细，我就不多写这块了；

## 免责声明

本工程及其源码即有自己写的一部分，也有网络公开渠道获取的一部分(包括CSDN、Xilinx官网、Altera官网以及其他开源免费获取渠道等等)，若大佬们觉得有所冒犯，请私信批评教育；

部分模块源码转载自上述网络，版权归原作者所有，如有侵权请联系我们删除；

基于此，本工程及其源码仅限于读者或粉丝个人学习和研究，禁止用于商业用途，若由于读者或粉丝自身原因用于商业用途所导致的法律问题，与本博客及博主无关，请谨慎使用。

# 2、我这里已有的 MIPI 编解码方案

我这里目前已有丰富的基于FPGA的MIPI编解码方案，主要是MIPI解码的，既有纯vhdl实现的MIPI解码，也有调用Xilinx官方IP实现的MIPI解码，既有2line的MIPI解码，也有4line的MIPI解码，既有4K分辨率的MIPI解码，也有小到720P分辨率的MIPI解码，既有基于Xilinx平台FPGA的MIPI解码也有基于Altera平台FPGA的MIPI解码，还有基于Lattice平台FPGA的MIPI解码，后续还将继续推出更过国产FPGA的MIPI解码方案，毕竟目前国产化方案才是未来主流，后续也将推出更多MIPI编码的DSI方案，努力将FPGA的MIPI编解码方案做成白菜价。

基于此，我专门建了一个MIPI编解码的专栏，并将MIPI编解码的博客都放到了专栏里整理，对FPGA编解码MIPI有项目需求或学习兴趣的兄弟可以去我的专栏看看，专栏地址如下： 点击直接前往专栏

# 3、本 MIPI CSI2 模块性能及其优越性

一个字：牛逼，表现如下： 1：纯VHDL代码实现，学习性和阅读性达到天花板；

2：移植性还可以，只要兼容Xilinx解串源语的FPGA均可移植；

3：算法达到天花板，标准的CSI2接收协议实现解码；

4：实用性达到天花板，采用IMX214 摄像头作为输入(主要是便宜)，不同于市面上验证性和实验性的工程，本设计直接面向实用工程，贴近真实项目，做类似项目的兄弟可直接拿去用，一个月工资直接拿到手。

5：支持高达1920X1080分辨率的MIPI视频解码；

6：时序收敛很到位，考虑到MIPI协议的复杂性和时序的高要求，所以没有采用时序收敛不强的verilog，而是VHDL，虽然阅读性可能会低一些，但用户只需要知道用户接口即可，并不需要去看内部的复杂代码；

7：使用方便，虽然是VHDL代码实现，但均已封装为自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

8：同时采集2路非同源时钟的MIPI相机，解码后做2路视频拼接显示，高度符合现实高端项目；

9：Zynq UltraScale+ XCZU5EV 作为主控，很高端；

# 4、详细设计方案

## 设计原理框图

设计原理框图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/9a8a413380e6ef1665bdee5be83d8bfa.png)

## IMX214 摄像头及其配置

我使用到的IMX214 摄像头输出为4 Line MIPI格式，输出分辨率为1080p@60Hz；

输出 RAW10数据；

Zynq UltraScale+ XCZU5EV 通过调用IIC配置IMX214 ，这个操作在SDK软件里完成；

## D-PHY 模块

D-PHY采用硬件方案实现，用MC20901芯片(主要是便宜，性能一般)将IMX214 的MIPI信号转换为LVDS信号输出给FPGA，原理框图如下：

![](https://i-blog.csdnimg.cn/blog_migrate/0a97ae2b38cd2283a22077beedc5d870.png)

## CSI-2-RX 模块

关于MIPI CSI-2-RX，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

我们采用纯VHDL代码实现MIPI CSI-2-RX功能，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

本MIPI CSI-2-RX只能支持4 line的MIPI视频，数据格式支持RAW10；

本工程中的CSI-2-RX自定义IP调用如下： MIPI CSI-2-RX纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/blog_migrate/0f88ad85a60d5564fb0836e5d6731330.png)

![](https://i-blog.csdnimg.cn/blog_migrate/6a923a359c822adfc14a7b3bc5d601b3.png)

## Bayer转RGB模块

关于MIPI Bayer转RGB，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

我们采用纯VHDL代码实现MIPI Bayer转RGB功能，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

本工程中的Bayer转RGB自定义IP调用如下： MIPI Bayer转RGB纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/blog_migrate/2353f94ce5c7358d4206279bc318cb5e.png)

![](https://i-blog.csdnimg.cn/blog_migrate/9ae8d282a07b63391e20b1717357cf62.png)

## 伽马矫正模块

关于MIPI 伽马矫正，网上介绍原理和概念的文章一大堆，在此不再重复，这里重点介绍用FPGA实现；

我们采用纯VHDL代码实现MIPI 伽马矫正功能，为了照顾大家不习惯阅读VHDL代码的习惯，我们已经将改部分代码封装成为了自定义IP，用户无需关心代码实现的复杂逻辑，仅需调用IP，通过UI界面配置即可使用，当然，如果你想看里面的源码依然可以直接打开观看；

本工程中的伽马矫正自定义IP调用如下： MIPI 伽马矫正纯VHDL源码如下：

![](https://i-blog.csdnimg.cn/blog_migrate/31fb7496f417fd77dd75ac3edcbd0829.png)

![](https://i-blog.csdnimg.cn/blog_migrate/bdd7196316dc853ee2b019bed099d490.png)

## VDMA图像缓存

调用2路VDMA，配置为写模式，只需要将视频写入DDR4，这样设计的目的是做2路视频拼接，2路VDMA写入图像的DDR地址不同，可以保证图像在内存中地址不冲突，读出图像时仅需在SDK里调用DP显示的API库函数即可，这既是常规的设计思路，也是减轻HP接口AXI4总线负载的要求；

配置为只写模式的VDMA如下：

![](https://i-blog.csdnimg.cn/blog_migrate/baf50cf0274ba0a079a1f11c443d76fb.png)

## Video Scaler 图像缓存

调用2个Xilinx官方的Video Scaler 做图像缩放，将输入的1920x1080视频缩小到960x1080；

这样做的目的是将2路视频拼接到输出分辨率为1920x1080的显示器上去；

Video Scaler的缩放操作在SDK中完成，IP如下：

![](https://i-blog.csdnimg.cn/blog_migrate/6ddb2e70163c8a8daf9517f3109dcd4a.png)

## DP 输出

Zynq UltraScale+ XCZU5EV 开发板板载了一路DP输出接口，在SDK里直接DP显示的API库函数即可，不过需要注意的是，在建立SDK工程时，DP驱动名称主要手动更改，如图：

![](https://i-blog.csdnimg.cn/blog_migrate/31a402291d87ac3a594f7bf069ec0867.png)

# 5、vivado工程详解

## PL端FPGA硬件设计

开发板FPGA型号：Xilinx–Zynq UltraScale±-xazu5ev-sfvc784-1-i；

开发环境：Vivado2020.2；

输入：2路IMX214 MIPI 4 Line RAW10；

输出：HDMI 2分频拼接显示，1080P；

应用：FPGA 纯VHDL解码 IMX214 MIPI 视频，2路视频拼接输出；

工程Block Design如下： 工程代码架构如下： 综合编译完成后的FPGA资源消耗和功耗预估如下：

![](https://i-blog.csdnimg.cn/blog_migrate/44b3d2efebe79bf96da97f10d7f01be3.png)

![](https://i-blog.csdnimg.cn/blog_migrate/3d5c5d26ea1d05f214551b8bdec3467b.png)

![](https://i-blog.csdnimg.cn/blog_migrate/50420956c24682d01ec40bd159713ff9.png)

## PS端Vitis SDK软件设计

SDK C语言软件代码架构如下：

![](https://i-blog.csdnimg.cn/blog_migrate/ea4d616eb774adb923b1a3ef3a3002f9.png)

# 6、工程移植说明

## vivado版本不一致处理

1：如果你的vivado版本与本工程vivado版本一致，则直接打开工程；

2：如果你的vivado版本低于本工程vivado版本，则需要打开工程后，点击文件–>另存为；

但此方法并不保险，最保险的方法是将你的vivado版本升级到本工程vivado的版本或者更高版本；

3：如果你的vivado版本高于本工程vivado版本，解决如下： 打开工程后会发现IP都被锁住了，如下： 此时需要升级IP，操作如下：

![](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA型号不一致处理

如果你的FPGA型号与我的不一致，则需要更改FPGA型号，操作如下： 更改FPGA型号后还需要升级IP，升级IP的方法前面已经讲述了；

![](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## 其他注意事项

1：由于每个板子的DDR不一定完全一样，所以MIG IP需要根据你自己的原理图进行配置，甚至可以直接删掉我这里原工程的MIG并重新添加IP，重新配置；

2：根据你自己的原理图修改引脚约束，在xdc文件中修改即可；

3：纯FPGA移植到Zynq需要在工程中添加zynq软核；

# 7、上板调试验证

输出如下：

![](https://i-blog.csdnimg.cn/blog_migrate/c644e78c501e322fd08cad0e0ae84b6f.png)

# 8、福利：工程代码的获取

福利：工程代码的获取 代码太大，无法邮箱发送，以某度网盘链接方式发送， 资料获取方式：私，或者文章末尾的V名片。

网盘资料如下：

![](https://i-blog.csdnimg.cn/blog_migrate/05ce07881362bf928fae374c1ab5c61c.png)

![](https://i-blog.csdnimg.cn/blog_migrate/f67f402792a88af15cc49c5964716059.png)

工程代码可直接到阿里巴巴旗下的淘宝购买；

购买链接如下：

[点击前往购买](https://item.taobao.com/item.htm?ft=t&id=907011819480)

# 相关链接
我已有的所有FPGA工程源码总目录----方便你快速找到自己喜欢的项目：

https://blog.csdn.net/qq_41667729/article/details/136248861

我的淘宝（阿里巴巴集团）店铺：

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

<span id="en">Zynq UltraScale+ XCZU5EV Pure VHDL IMX214 MIPI Video Decoding, 2-Channel Video Stitching Output, with Vivado Project Source Code and Technical Support</span>
===========================

# 1. Background

In the FPGA image acquisition field, the most complex protocol and the highest technical difficulty should be the MIPI protocol. MIPI decoding is so difficult that Xilinx had to launch dedicated IP cores for developers, otherwise the too-high-end operation would directly scare away a large number of FPGA developers and no one would play anymore.

This design is based on the Xilinx Zynq UltraScale+ XCZU5EV development board. It collects 2 channels of 4-Line MIPI video from IMX214 cameras. The IMX214 camera pins are connected to the LVDS BANK of the Zynq UltraScale+ XCZU5EV, and the MIPI signal is converted to LVDS signal by the MC20901 chip and output to the FPGA;

Then 2 Xilinx official VDMA channels are called to send the images to the PS-side DDR3 for 3-frame buffering and read them out;

Finally, the video is output to the monitor through the onboard DP interface;

This article describes in detail the design scheme of FPGA pure VHDL decoding of IMX214 MIPI video with 2-channel video stitching output. The project code is compiled and verified on board, and can be directly ported to projects. It is suitable for college students to do graduation design and graduate project development, as well as for in-service engineers to do project development, and can be applied to digital imaging and image transmission in medical, military and other industries;

Complete, working project source code and technical support are provided;

The way to obtain the project source code and technical support is placed at the end of the article, please read patiently to the end;

For the MIPI protocol, please search by yourself. There are many experts on CSDN who explain it in detail, so I will not write more about it here;

## Disclaimer

This project and its source code contain both parts written by myself and parts obtained from public channels (including CSDN, Xilinx official website, Altera official website and other open-source free channels, etc.). If you feel offended, please send a private message for criticism and education;

Some module source codes are reprinted from the above networks, and the copyright belongs to the original author. If there is any infringement, please contact us to delete;

Based on this, this project and its source code are limited to personal learning and research by readers or fans, and commercial use is prohibited. If legal problems arise from commercial use due to the reader or fan's own reasons, they have nothing to do with this blog and the blogger. Please use with caution.

# 2. MIPI Encode/Decode Solutions I Already Have

I currently have rich FPGA-based MIPI encode/decode solutions, mainly MIPI decoding, including both pure VHDL MIPI decoding and MIPI decoding using Xilinx official IPs, both 2-lane MIPI decoding and 4-lane MIPI decoding, and both 4K resolution MIPI decoding and small resolutions;

So I built a dedicated MIPI encode/decode column and put all MIPI encode/decode blogs into it. Friends who have project needs or learning interest in FPGA MIPI encode/decode can visit my column. The column address is as follows: Click to go to the column

# 3. Performance and Advantages of This MIPI CSI2 Module

One word: awesome, as follows: 1: Implemented in pure VHDL code, with the highest level of learnability and readability;

2: Good portability, as long as the FPGA is compatible with Xilinx deserialization primitives, it can be ported;

3: The algorithm reaches the highest level, implementing decoding with the standard CSI2 receive protocol;

4: The practicality reaches the highest level, using the IMX214 camera as input (mainly because it is cheap). Unlike verification and experimental projects on the market, this design is directly oriented to practical engineering and close to real projects. Friends doing similar projects can use it directly;

5: Supports MIPI video decoding up to 1920x1080 resolution;

6: Timing closure is in place. Considering the complexity of the MIPI protocol and the high timing requirements, Verilog with poor timing closure is not used, but VHDL. Although readability may be lower, users only need to know the user interface and do not need to read the complex internal code;

7: Easy to use. Although implemented in VHDL code, all have been packaged as custom IPs. Users do not need to care about the complex logic of the code implementation; just call the IP and configure it through the UI interface. Of course, if you want to see the source code inside, you can still open it directly;

8: Simultaneously collects 2 channels of MIPI cameras with non-synchronized clocks, and performs 2-channel video stitching display after decoding, highly in line with real high-end projects;

9: Zynq UltraScale+ XCZU5EV as the main controller is very high-end;

# 4. Detailed Design Scheme

## Design Block Diagram

The design block diagram is as follows:

![Design block diagram](./figures/fig02_block_diagram_EN.png)

## IMX214 Camera and Its Configuration

The IMX214 camera I use outputs 4-Line MIPI format with an output resolution of 1080p@60Hz;

Output RAW10 data;

The Zynq UltraScale+ XCZU5EV configures the IMX214 through IIC, and this operation is completed in the SDK software;

## D-PHY Module

The D-PHY is implemented by a hardware solution. The MC20901 chip (mainly cheap, average performance) converts the MIPI signal of the IMX214 into an LVDS signal and outputs it to the FPGA. The block diagram is as follows:

![D-PHY block diagram](https://i-blog.csdnimg.cn/blog_migrate/0a97ae2b38cd2283a22077beedc5d870.png)

## CSI-2-RX Module

Regarding MIPI CSI-2-RX, there are a lot of articles on the Internet introducing the principles and concepts, so I will not repeat them here. Here I focus on the FPGA implementation;

We use pure VHDL code to implement the MIPI CSI-2-RX function. To accommodate those who are not used to reading VHDL code, we have packaged this part of the code into a custom IP. Users do not need to care about the complex logic of the code implementation; just call the IP and configure it through the UI interface. Of course, if you want to see the source code inside, you can still open it directly;

This MIPI CSI-2-RX only supports 4-lane MIPI video, and the data format supports RAW10;

The CSI-2-RX custom IP call in this project is as follows: The MIPI CSI-2-RX pure VHDL source code is as follows:

![CSI-2-RX custom IP call](https://i-blog.csdnimg.cn/blog_migrate/0f88ad85a60d5564fb0836e5d6731330.png)

![CSI-2-RX pure VHDL source code](https://i-blog.csdnimg.cn/blog_migrate/6a923a359c822adfc14a7b3bc5d601b3.png)

## Bayer to RGB Module

Regarding MIPI Bayer to RGB, there are a lot of articles on the Internet introducing the principles and concepts, so I will not repeat them here. Here I focus on the FPGA implementation;

We use pure VHDL code to implement the MIPI Bayer to RGB function. To accommodate those who are not used to reading VHDL code, we have packaged this part of the code into a custom IP. Users do not need to care about the complex logic of the code implementation; just call the IP and configure it through the UI interface. Of course, if you want to see the source code inside, you can still open it directly;

The Bayer to RGB custom IP call in this project is as follows: The MIPI Bayer to RGB pure VHDL source code is as follows:

![Bayer to RGB custom IP call](https://i-blog.csdnimg.cn/blog_migrate/2353f94ce5c7358d4206279bc318cb5e.png)

![Bayer to RGB pure VHDL source code](https://i-blog.csdnimg.cn/blog_migrate/9ae8d282a07b63391e20b1717357cf62.png)

## Gamma Correction Module

Regarding MIPI gamma correction, there are a lot of articles on the Internet introducing the principles and concepts, so I will not repeat them here. Here I focus on the FPGA implementation;

We use pure VHDL code to implement the MIPI gamma correction function. To accommodate those who are not used to reading VHDL code, we have packaged this part of the code into a custom IP. Users do not need to care about the complex logic of the code implementation; just call the IP and configure it through the UI interface. Of course, if you want to see the source code inside, you can still open it directly;

The gamma correction custom IP call in this project is as follows: The MIPI gamma correction pure VHDL source code is as follows:

![Gamma correction custom IP call](https://i-blog.csdnimg.cn/blog_migrate/31fb7496f417fd77dd75ac3edcbd0829.png)

![Gamma correction pure VHDL source code](https://i-blog.csdnimg.cn/blog_migrate/bdd7196316dc853ee2b019bed099d490.png)

## VDMA Image Buffering

Call 2 VDMA channels, configured in write mode, only need to write the video to DDR4. The purpose of this design is to do 2-channel video stitching. The DDR addresses where the 2 VDMA channels write images are different, which can ensure that the image addresses in memory do not conflict. When reading images, you only need to call the DP display API library function in the SDK. This is both a conventional design idea and a way to reduce HP interface AXI;

The VDMA configured in write-only mode is as follows:

![VDMA write-only mode](https://i-blog.csdnimg.cn/blog_migrate/baf50cf0274ba0a079a1f11c443d76fb.png)

## Video Scaler Image Buffering

Call 2 Xilinx official Video Scalers for image scaling, scaling the input 1920x1080 video down to 960x1080;

The purpose of this is to stitch 2 channels of video onto a monitor with an output resolution of 1920x1080;

The Video Scaler scaling operation is completed in the SDK. The IP is as follows:

![Video Scaler](https://i-blog.csdnimg.cn/blog_migrate/6ddb2e70163c8a8daf9517f3109dcd4a.png)

## DP Output

The Zynq UltraScale+ XCZU5EV development board has one onboard DP output interface. In the SDK, just call the DP display API library function directly. However, note that when creating the SDK project, the DP driver name needs to be changed manually, as shown in the figure:

![DP driver name](https://i-blog.csdnimg.cn/blog_migrate/31a402291d87ac3a594f7bf069ec0867.png)
# 5. Vivado Project Details

## PL Side FPGA Hardware Design

Development board FPGA model: Xilinx - Zynq UltraScale+ xazu5ev-sfvc784-1-i;

Development environment: Vivado2020.2;

Input: 2 channels of IMX214 MIPI 4 Line RAW10;

Output: HDMI 2-split stitching display, 1080P;

Application: FPGA pure VHDL decoding of IMX214 MIPI video, 2-channel video stitching output;

The project Block Design is as follows: The project code architecture is as follows: The FPGA resource consumption and power consumption estimation after synthesis and compilation is as follows:

![Block Design](https://i-blog.csdnimg.cn/blog_migrate/44b3d2efebe79bf96da97f10d7f01be3.png)

![Code architecture](https://i-blog.csdnimg.cn/blog_migrate/3d5c5d26ea1d05f214551b8bdec3467b.png)

![Resource consumption and power](https://i-blog.csdnimg.cn/blog_migrate/50420956c24682d01ec40bd159713ff9.png)

## PS Side Vitis SDK Software Design

The SDK C language software code architecture is as follows:

![SDK software code](https://i-blog.csdnimg.cn/blog_migrate/ea4d616eb774adb923b1a3ef3a3002f9.png)

# 6. Project Porting Instructions

## Vivado Version Mismatch Handling

1: If your vivado version is the same as the project vivado version, open the project directly;

2: If your vivado version is lower than the project vivado version, open the project and click File -> Save As;

But this method is not reliable. The most reliable method is to upgrade your vivado version to the project vivado version or higher;

3: If your vivado version is higher than the project vivado version, the solution is as follows: After opening the project, you will find that the IPs are all locked, as follows: At this time, the IP needs to be upgraded, as follows:

![IP locked](https://i-blog.csdnimg.cn/blog_migrate/bc48ac9fcff3ccf75afc3b8c93903943.png)

![IP upgrade step 1](https://i-blog.csdnimg.cn/blog_migrate/5339765854d33895fd1ef5f32b7c7316.png)

![IP upgrade step 2](https://i-blog.csdnimg.cn/blog_migrate/2ac63999d842a4c6fb1d7380d6ca5e97.png)

![IP upgrade step 3](https://i-blog.csdnimg.cn/blog_migrate/89ba314f110850af150597ba2bc53bc5.png)

![IP upgrade step 4](https://i-blog.csdnimg.cn/blog_migrate/927dd0bd87ca3d4e31ff5dfd91915c65.png)

## FPGA Model Mismatch Handling

If your FPGA model is different from mine, you need to change the FPGA model, as follows: After changing the FPGA model, you also need to upgrade the IP. The IP upgrade method has been described above;

![FPGA model change 1](https://i-blog.csdnimg.cn/blog_migrate/bfd4a4312f7a07d96dbdf352ca7cdf56.png)

![FPGA model change 2](https://i-blog.csdnimg.cn/blog_migrate/62e7842d8f47097e251eab0531279f6c.png)

![FPGA model change 3](https://i-blog.csdnimg.cn/blog_migrate/1a056eeffb8fd0c0e59755520973eb2c.png)

## Other Notes

1: Since the DDR of each board is not necessarily the same, the MIG IP needs to be configured according to your own schematic. You can even delete the MIG of my original project and re-add the IP and reconfigure it;

2: Modify the pin constraints according to your own schematic; just modify the xdc file;

3: To port from pure FPGA to Zynq, you need to add a Zynq soft core to the project;

# 7. On-Board Debug and Verification

The output is as follows:

![Output](https://i-blog.csdnimg.cn/blog_migrate/c644e78c501e322fd08cad0e0ae84b6f.png)

# 8. Project Source Acquisition

The source package is too large for e-mail delivery and is distributed via a Baidu Netdisk link;

Package contents:

![Baidu Netdisk package contents](https://i-blog.csdnimg.cn/blog_migrate/05ce07881362bf928fae374c1ab5c61c.png)

![Additional services](https://i-blog.csdnimg.cn/blog_migrate/f67f402792a88af15cc49c5964716059.png)

The project source can be purchased directly on Taobao (Alibaba Group);

Purchase link:

[Go to the purchase page](https://item.taobao.com/item.htm?ft=t&id=907011819480)

# Related Links

Master index of all my FPGA project sources -- find the project you want quickly:

https://blog.csdn.net/qq_41667729/article/details/136248861

My Taobao (Alibaba Group) storefront:

https://shop383361986.taobao.com/category.htm?spm=pc_detail.30350276.shop_block.dshopinfo.23f27dd68UlkDT&topIds=705256298361

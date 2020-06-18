[toc]
# 项目申请书

## 项目名称
**openEuler 社区|为 openEuler 树莓派 4B 镜像提供 UEFI 启动支持**
## openEuler 及树莓派的基本知识
<font color =red >openEuler是一个开源、免费的Linux发行版平台，将通过开放的社区形式与全球的开发者共同构建一个开放、多元和架构包容的软件生态体系。</font>

<font color= blue>树莓派是一款基于ARM的微型电脑主板，以SD/MicroSD卡为内存硬盘，卡片主板周围有1/2/4个USB接口和一个10/100 以太网接口，可连接键盘、鼠标和网线，同时拥有视频模拟信号的电视输出接口和HDMI高清视频输出接口，以上部件全部整合在一张仅比信用卡稍大的主板上，具备所有PC的基本功能只需接通电视机和键盘，就能执行如电子表格、文字处理、玩游戏、播放高清视频等诸多功能。</font>

对openEuler不是非常的熟悉，在写任务申请书的时候，将官方提供的[树莓派镜像](https://gitee.com/openeuler/raspberrypi),刷进了自己的**树莓派3b**，并运行了官方文档提供的大部分案例。总体感觉还是非常不错的。
## 项目开发的分析
该项目的重难点，即**UEFI启动的开发**，完成该部分后。后面的东西都比较容易实现。openeuler官方给的参考链接

[Raspberry Pi 4 UEFI Firmware Images](https://github.com/pftf/RPi4)

[树莓派官网](https://www.raspberrypi.org/)

### UEFI 启动的树莓派镜像 
#### UEFI 启动的相关知识
推荐阅读以下链接加深理解：
[什么是UEFI启动？](https://baijiahao.baidu.com/s?id=1596082869749554401&wfr=spider&for=pc)
[树莓派4B上电后启动流程（UEFI启动）](https://blog.csdn.net/qq_35786583/article/details/106717318)
[树莓派入门（四） -从U盘启动树莓派](https://blog.csdn.net/zhshh123/article/details/85065035?utm_medium=distribute.pc_relevant.none-task-blog-OPENSEARCH-1.nonecase&depth_1-utm_source=distribute.pc_relevant.none-task-blog-OPENSEARCH-1.nonecase)

<font size = 4 color =red>写着写着有点犯迷糊了，不太明白这个UEFI启动究竟是什么了？是上电自启的一种方式？还是u盘启动？</font>

**该部分待看完所有的参考文献后，仔细了解**
#### 树莓派UEFI启动，官方文档阅读
由于树莓派4的参考资料较少
可以参考[树莓派3的UEFI启动官方文档](https://github.com/tianocore/edk2-platforms/tree/master/Platform/RaspberryPi/RPi3)

![状态](https://github.com/daniao2017/doc/blob/master/%E6%AC%A7%E6%8B%89%E7%A4%BE%E5%8C%BA/docs/asserts/%E7%8A%B6%E6%80%81.png)


**3b的其他Linux 版本引导介绍**
[官网链接](https://github.com/tianocore/edk2-platforms/blob/master/Platform/RaspberryPi/RPi3/Systems.md)

![Linux发行版本](https://github.com/daniao2017/doc/blob/master/%E6%AC%A7%E6%8B%89%E7%A4%BE%E5%8C%BA/docs/asserts/Linux%E5%8F%91%E8%A1%8C%E7%89%88%E6%9C%AC.png)

<font color =red> 通过对官方文档对UEFI的阅读，个人觉得先移植树莓派3b的UEFI也是具有可行性的。一个是因为openEuler的树莓派镜像是向下支持3b的。二是因为3b的参考资料较多，方案较成熟。</font>
树莓派3b引导与4b 引导的不同：

![4b引导](https://github.com/daniao2017/doc/blob/master/%E6%AC%A7%E6%8B%89%E7%A4%BE%E5%8C%BA/docs/asserts/4b%E5%BC%95%E5%AF%BC.png)


<font color =blue> 个人理解4b好像只是将引导程序集合到了Boot Manager中，通过图像化的方式展现出来</font >

<font color =red size = 5> Notes</font >
由于本人没有树莓派4b，不太明白新版本的启动后的特征。只是感觉，现在openEuler的树莓派镜像没有图形化界面，**怎么选择是那种引导启动**？(命令行交互？还是默认UEFI？)
<font color =red > 还有现在的镜像究竟是什么方式启动？</font >
**该部分待看查看相应源码及文档(?)，后仔细了解**

#### openEuler的树莓派镜像，源码阅读

- 明白的是现行系统是如何引导的？
- 内核的工作方式？
- 与其他Linux操作系统的不同？
  
以上内容对萌新来说难度过大，听说openeuler放出了[pi的sig视频](https://www.bilibili.com/video/BV1QK411V7gr)。
~~决定观看系列视频来代替代码加深理解~~，

**看完后还是不是很理解**

##### 树莓派的源码编译阅读与理解



仔细一想，感觉好难啊。得从内核上入手[openEuler的树莓派内核](https://gitee.com/openeuler/raspberrypi-kernel)。将UEFI先打入[树莓派内核 4.19.y](https://github.com/raspberrypi/linux/tree/rpi-4.19.y),在参考[官方代码](https://gitee.com/openeuler/raspberrypi-kernel)，加入openEuler 20.3 LTS 的[ 4.19.90-2003.4.0 版本](https://gitee.com/openeuler/kernel/tree/4.19.90-2003.4.0/)
### 镜像制作脚本和文档
#### 构建自己的镜像
该部分待项目通过后，仔细了解，相应链接可以参考官方文档
[openEuler镜像的构建](https://gitee.com/openeuler/raspberrypi/blob/master/documents/openEuler%E9%95%9C%E5%83%8F%E7%9A%84%E6%9E%84%E5%BB%BA.md)
[交叉编译内核](https://gitee.com/openeuler/raspberrypi/blob/master/documents/%E4%BA%A4%E5%8F%89%E7%BC%96%E8%AF%91%E5%86%85%E6%A0%B8.md)

**预计会使用交叉编译的方式，完成项目镜像的交付**
因为对应的bash脚本，通俗意义上来理解，就是相应命令行的输入及相应环境的判断。该部分在完成UEFI 启动后较容易实现。


### 引入 UEFI 启动的相关文档

使用md格式，完成相应启动文档的编写。编写文档数量，由开发难度决定！！！
大体上可分为三个部分
> UEFI本身的相关解释 -> 记录完成中间过程（归档） -> 对外公布相应文档及教程
## 项目排期与预测
### 项目排期

在GitHub上建立[开发文档](https://github.com/daniao2017/doc/tree/master/%E6%AC%A7%E6%8B%89%E7%A4%BE%E5%8C%BA)的库，列出项目需求，思考，完成步骤

![github](https://github.com/daniao2017/doc/blob/master/%E6%AC%A7%E6%8B%89%E7%A4%BE%E5%8C%BA/docs/asserts/github.png)

在GitHub上建立project，进行项目规划
![规划](https://github.com/daniao2017/doc/blob/master/%E6%AC%A7%E6%8B%89%E7%A4%BE%E5%8C%BA/docs/asserts/%E8%A7%84%E5%88%92.png)

### 细化过程
具体为月/周进展，可在project里面建立。说下具体过程
####  7-8月
学习内核开发，熟悉openEuler/树莓派，内核引导机制
- 第一周
  熟悉开发环境，了解项目的整体架构，学习Linux开发，
- 第二周
  进行树莓派内核学习的测试
- 第三周
  进行openEuler的移植学习
- 第四周
  对树莓派3b进行UEFI引导的移植与测试
 
####  8-9月
进行相应的UEFI引导的移植
- 第一周
  仔细阅读相应的源码，找到相应的接口
- 第二周
对树莓派4b进行UEFI引导的移植尝试
- 第三周
  debug
- 第四周
 功能测试

#### 9-10月
备留时间整理资料/代码，完成合并。




## 总结
决心参加这个项目的初衷是，在社区的邮件列表里。看到某位大神说项目会发树莓派4b，讲道理那一刻是非常心动的。因为自己手里的这块树莓派3b跟自己也快有两年了。一直都是在跑ROS机器人操作系统。

个人对Linux的内核方面的内容了解不是很多，只是在平常的使用(双系统/服务器/树莓派)中经常使用的Linux语句。

这篇项目申请书，也是以自问自答的方式写的。写完之后**对我要作什么**？，**我能作什么**？有了更清楚的认识。预计完成该项目后，对openEuler社区及Linux内核移植会有全新的认识。

逻辑更清晰的项目规划(内容较少)，推荐可以看GitHub上的[开发文档](https://github.com/daniao2017/doc/tree/master/%E6%AC%A7%E6%8B%89%E7%A4%BE%E5%8C%BA)

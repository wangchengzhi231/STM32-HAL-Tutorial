# STM32 HAL库

---

## 目录

- [准备篇](#准备篇)
  - [1.1 前序软件](#11-前序软件)
  - [1.2 引脚分布](#12-引脚分布)
  - [1.3 IO复用与重映射](#13-io复用与重映射)
- [GPIO篇](#gpio篇)
  - [2.3 IO引脚驱动LED（闪灯实验）](#23-io引脚驱动led闪灯实验)
  - [2.4 使用bootlaoder清除程序](#24-使用bootlaoder清除程序)
  - [2.5 GPIO的4种输入模式](#25-gpio的4种输入模式)
  - [2.6 按钮实验](#26-按钮实验)
- [UART篇](#uart篇)
  - [3.1 UART基础知识](#31-uart基础知识)
  - [3.2 简单数据发送实验](#32-简单数据发送实验)
  - [3.3 简单数据发送实验](#33-简单数据发送实验)
- [I2C篇](#i2c篇)
  - [4.1 I2C基础知识](#41-i2c基础知识)
  - [4.2 简单数据收发实验](#42-简单数据收发实验)
- [时钟系统篇](#时钟系统篇)
  - [5.1 时钟系统基础知识](#51-时钟系统基础知识)
  - [5.2 时钟配置实验](#52-时钟配置实验)
- [SPI篇](#spi篇)
  - [6.1 总线结构](#61-总线结构)
  - [6.2 五个参数](#62-五个参数)
  - [6.3 按钮实验-flash](#63-按钮实验-flash)
  - [6.4 外部flash实验](#64-外部flash实验)
  - [6.5 flash数据存储](#65-flash数据存储)
- [中断篇](#中断篇)
  - [7.1 中断的概念](#71-中断的概念)
  - [7.2 优先级](#72-优先级)
  - [7.3 NVIC模块](#73-nvic模块)
  - [7.4 串口中断响应实验](#74-串口中断响应实验)
- [定时器篇](#定时器篇)
  - [8.1 时基单元](#81-时基单元)
  - [8.2 时基单元（补充）](#82-时基单元补充)
  - [8.3 自制延迟函数实验](#83-自制延迟函数实验)
  - [8.4 输出比较](#84-输出比较)
  - [8.5 呼吸灯实验](#85-呼吸灯实验)
  - [8.6 输入捕获](#86-输入捕获)
  - [8.7 超声波测距实验](#87-超声波测距实验)
  - [8.8 从模式控制器](#88-从模式控制器)
  - [8.9 占空比测量实验](#89-占空比测量实验)
  - [8.10 编码器实验](#810-编码器实验)
- [ADC篇](#adc篇)
  - [9.1 逐次逼近型ADC](#91-逐次逼近型adc)
  - [9.2 ADC模块的基本原理](#92-adc模块的基本原理)
  - [9.3 采样时间和转换时间](#93-采样时间和转换时间)
  - [9.4 单通道转换实验](#94-单通道转换实验)
  - [9.5 定时器触发实验](#95-定时器触发实验)

---


# 准备篇

## 1.1 前序软件

- 本教程使用的编程软件为较为主流的 **Keil v5 + STM32CubeMX**，你也可以使用 **Vscode + STM32CubeIDE for Vscode 插件** 等方式

  ![image](assets/image-20260826204203-2wwriqk.png)

  - 需要用到的工具软件：**串口调试助手 + STM32CubeProgrammer**

    ![image](assets/image-20260826204227-ub2x6re.png)
- 使用的单片机最小系统板为 **STM32F103C8T6**
- 详细 **软件与环境安装** 请参考**[铁头山羊教程](https://www.bilibili.com/video/BV1w7421f7ZJ)**，作者的基础主要是跟着他学的

  - 点击查看可参考使用的套件：[开发套件包](https://item.taobao.com/item.htm?id=729950432587&amp;mi_id=0000LEe9AhFXfR5NZ3BqJqf9HtXLvGuWIsCuAVrPlWbTYqQ&amp;spm=a21xtw.29178619.0.0&amp;xxc=shop)

  - 本教程同时也参考了**[keysking的STM32教程](https://space.bilibili.com/6100925/upload/video)**，在上述教程的基础上，并基于实验中遇到的问题，附加了一些**补丁**
---

## 1.2 引脚分布

> **如下面模拟图所示：**
>
> 彩色的引脚称为特殊功能的引脚
>
> 蓝灰色的称为普通的IO引脚

---

‍

![image](assets/image-20260807213742-d40559c.png)

![image](assets/image-20260807002002-xa64z5j.png)

![image](assets/image-20260807002631-fs3pd3h.png)

![image](assets/image-20260807002653-rs5nsn3.png)

---

## 1.3 IO复用与重映射

### 一、通用功能

#### 控制灯的闪烁（以PA9为例）：

![image](assets/image-20260807003429-6nk41el.png)

---

### 二、复用功能

> 同一个IO引脚具备多个不同的功能

![image](assets/image-20260807004425-dwcu91p.png)

- 以 **USART1** 为例，**USART1** 是芯片内部的一个串口，它通过 **PA9** 发送波形，传递数据。在这种情况下，**PA9** 被**USART1** 托管，此时便不能通过 **PA9** 直接控制高低电平，这便是复用功能的体现

### 三、复用功能重映射

> **将冲突的复用功能移动到备用引脚上**

![image](assets/image-20260807011007-0qmkrnw.png)

- 以**PA9**为例，它既可以作为**定时器1的通道2**来使用，也可以当作**USART1的发送引脚**来使用
- 其中有一些引脚是重复的

![image](assets/image-20260807011417-x7d2xpf.png)

- 如果想要同时使用**定时器1**和**串口1**，怎么做?

  - 芯片上为大多数模块留下了一些备用引脚

![image](assets/image-20260807011636-9xncp86.png)

- 如图，将**USART1**重映射到**PB6和PB7**即可

---

# GPIO篇

### 2.1 GPIO的四种输出模式

> **GPIO，即 General Purpose Input/Output**
>
> 通用目的的输入 / 输出

![image](assets/image-20260807213316-g9a6mno.png)

- 我们不妨在芯片上随机选择一个引脚
- 它的**基本结构是这样的**
- ![image](assets/image-20260807213436-zywpw6r.png)

- **STM32的IO引脚有八种不同的工作模式，本节先介绍前四种**

  1. **信号从内向外：输出**

     - 通用输出推挽
     - 通用输出开漏
     - 复用输出推挽
     - 复用输出开漏
  2. **信号从外向内：输入**

     - 输入上拉
     - 输入下拉
     - 输入浮空
     - 模拟模式

#### 一、四种不同的输出模式

![image](assets/image-20260807215138-tnuxdw1.png)

##### 1、推挽和开漏

![image](assets/image-20260807215217-41mjr5x.png)

- 这里有一对 **MOS管**：

  ![image](assets/image-20260807215256-bkc7f47.png)
- 可以等效为一个开关
- 在**推挽模式（交替导通）** 下：

  - 如果对IO写0；**P-MOS** 关断，**N-MOS** 导通，输出低电压
  - 如果写1，**P-MOS** 导通，**N-MOS** 关断，对外输出高电压

  ![image](assets/image-20260807215538-da1rqre.png)
- 在**开漏模式（上管横断）** 下：

  - 如果向IO写0；**N-MOS** 导通，输出低电压
  - 如果写1；**N-MOS** 关断，IO引脚悬空，i恒等于0，这种状态被称作高阻抗

  ![image](assets/image-20260807220008-ize35te.png)

- **总结：**

  ![image](assets/image-20260807220037-1xz4eh8.png)

##### 2、通用和复用

- 直接通过 **IO** 引脚控制电压的方式叫做**通用输出**

  ![image](assets/image-20260807220235-shiaf17.png)
- 被串口模块托管输出电压的方式叫做**复用输出**

  ![image](assets/image-20260807220408-tzta2q3.png)

### 2.2 IO最大输出速度

> IO 的输出速度是否有极限？

- 电压的切换需要时间

  ![image](assets/image-20260807220711-emmjk6e.png)

- 加快切换的速度，保持时间缩短，而上升与下降时间限制了保持时间

  ![image](assets/image-20260807220824-42h3dhs.png)

- **STM32** 有三种最大输出速度可选：

  分别为低速，中速和高速

  - ![image](assets/image-20260807223706-hijk85p.png)
- **如何选取最大输出速度？**

  - 原则：选取满足要求的最小值
  - 示例如下：

    ![image](assets/image-20260807224432-j2xhk2f.png)

## 2.3 IO引脚驱动LED（闪灯实验）

> 单片机驱动 **LED** 有两种驱动方法（接法）

### 一、推挽接法

![image](assets/image-20260807234632-m6ip4w0.png)

### 二、开漏接法

![image](assets/image-20260807234709-itngfzu.png)

### 三、实验原理

- 实验通过**板载 LED**（**PC13** 引脚控制）实现**开漏接法**
- 通过**外接 LED** 实现**推挽接法**（使用 **PA9** 控制）
- ![image](assets/image-20260807234950-d5r1c2w.png)
- ![image](assets/image-20260807235010-2ab0qip.png)

- **连接好的电路是这样的**

- ![image](assets/image-20260807235028-d7d33wr.png)

---

### 四、创建项目

- 在 **CubeMX** 上创建 **new project**
- **Debug**调整为 **“Serial Wire”**

  ![image](assets/image-20260808110656-c0x5zg6.png)
- 将**PC13，PA9**选为**GPIO_Output**

  ![image](assets/image-20260808110752-na12wzt.png)

- 左侧栏目选择 **GPIO**

  ![image](assets/image-20260808110840-tk4jfqv.png)

---

- 可以看到，下方有一些需要设置的参数，简介如下：

  ![image](assets/image-20260808110930-hdx8veg.png)

  ![image](assets/image-20260808111019-0vx8otn.png)

  ![image](assets/image-20260808111037-dwdyl3p.png)

- 剩下的两个选项暂不使用
- **PA9，PA13**需要设置的参数如下

  ![image](assets/image-20260808111244-ryydjna.png)
- 点击 **Project Manager** 选项卡

  - 通过 **project location** 选项选择文件存放位置
  - **Tool chain** 选择 **MDK-ARM**
  - 点击右上方的 **generate code**，随后点击 **open project**

- 等到 **keil** 打开后：

  ![image](assets/image-20260808111656-3sqz5zm.png)

  - 可以发现我们要编写的代码在 **main.c** 文件中，有一部分 **CubeMX** 已经帮我们写好了

---

### 五、编写代码

1. **我们想要达成的目的：**

   ![image](assets/image-20260808112353-h7wtpd0.png)

2. **需调用的函数：**

   ![image](assets/image-20260808112606-b2jxlx6.png)

   **然后找到注释为**​**​`BEGIN WHILE 和 END WHILE`​**​**之间的区域，输入如下代码**

3. ```cpp
     /* USER CODE BEGIN WHILE */
     while (1)
     {
   		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
   		HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_SET);
   		
   		HAL_Delay(500);
   		
   		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
   		HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_RESET);
   		
   		HAL_Delay(500);
       /* USER CODE END WHILE */
   ```

4. ![image](assets/image-20260808113002-2a2ps8g.png)

5. ![image](assets/image-20260808113149-ie5hwsy.png)

6. **可以看到LED发生闪烁**

   ![image](assets/image-20260808113247-63sh1jf.png)

---

## 2.4 使用`bootlaoder`清除程序

> 使用 CubeMX 创建项目的第一步，就是给芯片分配调试接口，具体如下：

![image](assets/image-20260808205601-18j31pm.png)

- 如果我们忘记了这个步骤，那么这个调试接口将会被锁死，面对这个情况，我们有一个特殊的解决方案：

- **下载 STM32CubeProgrammer**

- 百度网盘地址:  
  [https://pan.baidu.com/s/1lcaLHGYsRSwJrD1QaN-frg?pwd=6666](https://pan.baidu.com/s/1lcaLHGYsRSwJrD1QaN-frg?pwd=6666)

- 随后如下连接电路

  ![image](assets/image-20260808210328-11apwa2.png)
- **注意，单片机不要连在面包板上，上面的跳帽要这么连接**

  ![image](assets/image-20260822002508-qkvakfh.png)
- 接着**双击运行 Cubeprogrammer**

  - 右边选择 **UART**

  ![image](assets/image-20260808210418-d5u6xgg.png)
- 在右侧选择新出现的 **Port**：比如我的就是 **COM4**
- 然后点击右上角的 **connect**
- 连接成功之后，点击：

  ![image](assets/image-20260808210855-84ybkrl.png)
- ![image](assets/image-20260822003236-otw6nlw.png)

- 随后点击右侧的**​`Full chip erase`​**

  点击确定，再点击右上角的 **disconnect** 断开连接
- 下一步，把单片机恢复到最小系统板

  黄色跳帽恢复到原来的位置

  重新接上 **st-link，st-link**调试器连接电脑后，即可恢复

---

## 2.5 GPIO的4种输入模式

### 一、简单介绍

- 四种输入分别为；

  - **输入上拉**
  - **输入下拉**
  - **输入浮空**
  - **模拟模式：（用来介入模拟信号，暂时用不到）**
- 而上面的三种模式和这两个电阻有关

  ![image](assets/image-20260808212222-f5398ul.png)

- 其中，上面的电阻为上拉电阻
- 下面的电阻为下拉电阻
- ![image](assets/image-20260808212534-66jj8df.png)

1. 闭合上拉电阻开关->使能上拉电阻->输入上拉模式
2. 闭合下拉电阻开关->使能下拉电阻->输入下拉模式

3. 都不闭合->两个电阻都不使能->输入浮空模式

### 二、输入原理

- ![image](assets/image-20260808224425-3vpwt0z.png)
- **加入上拉电阻**时，IO引脚上出现稳定的高电压，不再是随机值，即当引脚悬空时，提供默认的高电压
- 同理，**加入下拉电阻**，那么当引脚悬空时，提供默认的低电压

---

## 2.6 按钮实验

### 一、核心目的

- 使用一枚按钮去控制最小系统板上面的板载LED，按住时点亮，松开则熄灭（不考虑消抖）

- ![image](assets/image-20260808230146-5fz8n5s.png)

### 二、实验原理

- **STM32** 使用 **PC13** 控制**板载LED**，且 **PA9** 为按钮输入的引脚

![image](assets/image-20260808230342-bbm7na9.png)

![image](assets/image-20260808233602-ba8mcrg.png)

1. **CubeMX设置**

   - ![image](assets/image-20260809000449-tfu9y52.png)
   - ![image](assets/image-20260809000435-gaw9hdx.png)

2. **编程接口**

   ![image](assets/image-20260808233626-3uipn60.png)

3. **编程接口替换代码**

   ![image](assets/image-20260808233704-7574mkr.png)

### 三、电路连接

![image](assets/image-20260808230431-k40dggt.png)

### 四、代码实现

```cpp
/* USER CODE BEGIN WHILE */
  while (1)
  {
		if(HAL_GPIO_ReadPin(GPIOA,GPIO_PIN_9) == GPIO_PIN_SET)
		{
			HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
		}else{
			HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
		}
    /* USER CODE END WHILE */
```

---

# UART篇

## 3.1 UART基础知识

> 单片机想要和其他设备建立通信，就必须建立各种各样的通信接口，串口就是我们要学习的第一种通信接口

- 串口由两根线组成

  - ![image](assets/image-20260809213405-fyb2335.png)
  - TX：数据发送引脚，负责向外发送数据
  - RX：数据接收引脚，负责从对策接收数据
- 但是，数据的收发需要一定的格式

### 一、串口由数据帧格式传递数据

1. 串口的数据帧格式

   - 主要使用形式为第一个和第四个

   ![image](assets/image-20260809213903-wr67012.png)

2. 校验位的使用方法

   - 以9位有校验为例

     ![image](assets/image-20260809214525-5qdgqmo.png)

     - 以奇校验为例，因为其要求数据位中包含奇数个1，那么如果传输出错，接收方会得到偶数个1，此时接收方就能识别出错误。

3. **传输1位**需要多少时间——**用波特率衡量**

   - ![image](assets/image-20260809220021-8fx5zw8.png)

### 二、UART与USART

- ![image](assets/image-20260809220828-fmqjw48.png)

|nb**特性**|**UART
 (Universal Asynchronous Receiver / Transmitter)** <br />|**USART 
(Universal Synchronous / Asynchronous Receiver / Transmitter)** <br />|
| ----| ----------------------------------| ------------------------------------------------------|
|**中文名称**|通用异步收/发器|通用同步/异步收/发器|
|**工作模式**|只支持异步工作模式|支持同步和异步工作模式|
|**连接示意图说明**|异步工作模式<br />(Tx与Rx交叉连接)<br />|同步工作模式<br />(Tx与Tx、Rx与Rx连接，并包含CK时钟线)<br />|

## 3.2 简单数据发送实验

![image](assets/image-20260810215338-toj8doi.png)

> 通过USB转TTL可以把串口转为USB接口

### 一、准备阶段

- 安装串口调试助手：

  [https://pan.baidu.com/s/1lcaLHGYsRSwJrD1QaN-frg?pwd=6666](https://pan.baidu.com/s/1lcaLHGYsRSwJrD1QaN-frg?pwd=6666)
- 下载 3.2节 **UartAssist**

  这个 **exe** 软件直接**双击即可运行**

### 二、CubeMX操作

1. ![image](assets/image-20260810215440-5xa3bx4.png)
2. 左侧 **connectivity**，点击 **USART1**

   ![image](assets/image-20260810215709-ln449d8.png)
3. 串口 **mode** 代表串口的模式

   我们需要为它**选择工作模式**

   - 在这里我们**简单介绍一下：**

     ![image](assets/image-20260810215816-j1eqrpl.png)
   - 选择**异步模式：Asynchronus**
4. **CubeMX** 已经为我们自动选择了对应的引脚

   ![image](assets/image-20260810215929-l8tfh14.png)

5. 点击左侧**Systemcore - GPIO - USART**

   - 可以发现**PA9，PA10**已经自动配置到合适的模式

6. 连接电路如下：

   - ![image](assets/image-20260810220357-hlebhg1.png)

- ![image](assets/image-20260810220415-g1zael9.png)
- ![image](assets/image-20260810220437-cr6lp9i.png)

7. 可以发现**CubeMX - Connectivity - USART1**

   下方出现了一些参数，做出如下解释：

   - ![image](assets/image-20260810220819-k279dfj.png)
   - ![image](assets/image-20260810220838-v2xwopj.png)
   - ![image](assets/image-20260810220846-n4l3p7n.png)
   - ![image](assets/image-20260810220902-2pcr4f4.png)
8. 本次实验采用的参数为：

   ![image](assets/image-20260810220947-8pib42d.png)

9. ![image](assets/image-20260810221040-c8sdm7o.png)

   接着点击 G**enerate code** 打开 **project** 即可

### 三、串口设置与代码

- 打开串口设置助手，如下设置：

  ![image](assets/image-20260810221227-xb1ayj7.png)
- 在打开的**​`project`​**​中找到**​`UART_HandleTypeDef huart1`​**

   **这是什么？**

  ![image](assets/image-20260810221429-0my6ujl.png)

1. #### **编程接口：**​`HAL_UART_Transmit`

   ```cpp
   HAL_StatusTypeDef HAL_UART_Transmit(UART_HandleTypeDef *huart,
   												uint8_t *pData,
   												uint16_t Size,
   												uint32_t Timeout)
   ```

   - 作用：通过串口向外发送数据
   - 参数**huart**：填写串口句柄的指针
   - 参数**pData**：填写要发送的数据的指针

     - ##### 单片机编程的数据类型：

       |类型|描述|范围|类型|描述|范围|
       | :--------| :---------------| :---------------| :---------| :---------------| :----------|
       |int8_t|带符号8位整数|-128~127|uint8_t|无符号8位整数|0~255|
       |int16_t|带符号16位整数|-32768~32767|uint16_t|无符号16位整数|0~65535|
       |int32_t|带符号32位整数|-21亿~21亿|uint32_t|无符号32位整数|0~43亿|
       |int64_t|带符号64位整数|-92亿亿~92亿亿|uint64_t|无符号64位整数|0~184亿亿|
   - 参数**Size**：填写要发送数据的数量，以字节为单位
   - 参数**Timeou**t：超时时间，单位 **ms**

   ![image](assets/image-20260810230442-dfjwcgb.png)

   ![image](assets/image-20260810230456-6u5gmex.png)

2. ### 测试：

   - 我们给出的测试数据如下：

     ```cpp
      	/* 8位无符号整型，赋值为十六进制 0x5A */
         unsigned char byteNumber = 0x5A;

         /* 8位无符号整型数组，包含元素 1~5 */
         unsigned char byteArray[5] = {1, 2, 3, 4, 5};

         /* 字符变量，赋值为 'a' */
         char ch = 'a';

         /* 字符指针，指向字符串 "Hello world" */
         char *str = "Hello world";

     ```
   - ```cpp
     	// 发送单个字节 0x5a
     	HAL_UART_Transmit(&huart1, &byteNumber, 1, HAL_MAX_DELAY);
     	// 发送字节数组 {1,2,3,4,5}
     	HAL_UART_Transmit(&huart1, byteArray, 5, HAL_MAX_DELAY);
     	// 发送单个字符 'a' (需要强制类型转换)
     	HAL_UART_Transmit(&huart1, (uint8_t *)&ch, 1, HAL_MAX_DELAY);
     	// 发送字符串 "Hello world" (需要强制类型转换)
     	HAL_UART_Transmit(&huart1, (uint8_t *)str, strlen(str), HAL_MAX_DELAY);
     ```

3. ### **Keil编写：**

   ![image](assets/image-20260810231950-lri3v0g.png)

   ![image](assets/image-20260810232014-si9dr2z.png)

   ![image](assets/image-20260810232122-c5ahzjo.png)

   - 随后，在要发送数据的位置右键，点击**​`run to cursor line`​**,

     让代码运行到这个位置
   - ![image](assets/image-20260810232437-prs5opl.png)

     ![image](assets/image-20260810232517-y78j4li.png)
   - 打开串口调试助手，选择以16进制的形式去接收数据
   - 在keil点击两次单步执行![image](assets/image-20260810233124-dqbodql.png)
   - 接着在串口调试助手更改，将接受设置改为**ASCII**
   - 再在keil点击两次单步执行
4. ### 实验成功完成：

   ![image](assets/image-20260810233303-7m8o2lj.png)

---

## 3.3 简单数据发送实验

> 在我们的最小系统板中有一个**板载LED**（**PC13**引脚，开漏接法），本次实验我们需要使用串口来控制**LED**的亮灭

- ![image](assets/image-20260810220357-hlebhg1.png)
- 和 **3.2** 一样，如下连接电路

  调试器和模块连接方式也和上面一样

- 在 **CubeMX** 中建立新的 **project**

  点击左侧的 S**ystem core - sys - Debug** ,选择 **Serial wire**
- 点击 **connectivity - USART1 - Mode**

  选择 **Asynchronous**（异步模式）
- **parameter** 参数设置如下：

  ![image](assets/image-20260812130833-0u3myv8.png)

- 在串口调试助手中做出如下调整

  ![image](assets/image-20260812131010-ybeynu1.png)
- 在 **CubeMX** 中，点击 **PC13** 引脚，设置为 **GPIO_Output**
- 接着在左边 **SystemCore - GPIO - PC13....configuration** 调整参数模式

  ![image](assets/image-20260812132422-waz0jxz.png)

- 点击 **Project Manager**

  ![image](assets/image-20260812132534-gxb9a32.png)

  ![image](assets/image-20260812132546-nzku4a2.png)
- 点击 **Generate code**

### 一、编程接口

```cpp
HAL_StatusTypedef HAL_UART_Receive(UART_HandleTypedef *huart,
											  uint8_t *pData,
											 uint16_t Size,
										     uint32_t Timeout)
```

- ![image](assets/image-20260812134029-fv4hepe.png)
- 作用：通过串口接收一定数量的数据
- 参数**huart**：填写串口句柄的指针
- 参数**pData**：指向接收缓冲区的指针
- 参数**Size**：要接收数据的数量，以字节为单位
- 参数**Timeou**t：超过时间，单位ms

- 返回值：返回数据发送的结果（成功还是失败）

  - **HAL_OK** - 成功
  - **HAL_ERROR** - 接收出错
  - **HAL_BUSY** - 串口忙
  - **HAL_TIMEOUT** - 接收超时

### 二、编程接口如何工作？

1. 接收一个字节

   ```cpp
   uint8_t dataRcvd //存储接收到的数据
   HAL_UART_Receive(&huart1,&dataRcvd,1,HAL_MAX_DELAY);
   //串口1指针，接收缓冲区（uint8_t *）,填写数据的数量，超时时间
   ```

2. 接收10个字节

   ```cpp
   uint8_t dataRcvd[10];
   HAL_UART_Receive(&huart1，dataRcvd，10，HAL_MAX_DELAY);
   ```

### 三、“0” - 熄灭LED，“1” - 点亮LED

```cpp
uint8_t dataRcvd;
HAL_UART_Receive(&huart1,&dataRcvd,1,HAL_MAX_DELAY);
if(dataRcvd == '0')
{
	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
}
else if(dataRcvd == '1')
{
	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
}
```

### 四、Keil执行与结果检验

```cpp
  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
		uint8_t dataRcvd;
		
		HAL_UART_Receive(&huart1,&dataRcvd,1,HAL_MAX_DELAY);
		
		if(dataRcvd == '0')
		{
			HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
		}
		else if(dataRcvd == '1')
		{
			HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
		}
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
```

- ![image](assets/image-20260812144734-5dvywqf.png)
- 编译，然后下载![image](assets/image-20260812144753-oe7eyjf.png)
- 按单片机的复位按钮后，在串口助手发送1

  ![image](assets/image-20260812145803-9h8zaq6.png)

  ![image](assets/image-20260812145823-vsem51n.png)**点亮**
- 发送 0 ，LED熄灭

---

# I2C篇

## 4.1 I2C基础知识

> 一个串口可以连接一个外部设备，单片机有三个串口，分别是USART1,USART2,USART3,因此通过串口，我们最多可以连接三个外部设备，但是想要连接更多设备该怎么办呢？
>
> ![image](assets/image-20260812152353-pg141bh.png)
>
> 这个时候，我们就需要用到总线，而I2C就是一种总线结构。

### 一、I2C总线

- 单片机一般作为I2C总线的主机

- 其他设备作为从机I2C由两条线组成

  - SCL(**Serial Clock**，串行时钟线)，负责传输时钟信号
  - SDA(**Serial Data**，串行数据线)，负责传输数据

- 我们需要将主机和从机分别连接在SCL和SDA线上
- 同时I2C总线还需要两颗上拉电阻，阻值一般取4.7K，一颗接到SCL上，一颗接到SDA上，分别对时钟线和数据线进行上拉
- ![image](assets/image-20260812155816-1xufgo3.png)

---

### 二、选择开漏输出和上拉电阻的原因

- 为了实现逻辑线与

1. **与运算：**

   ![image](assets/image-20260812163520-bq4hm6e.png)

---

### 三、主机和从机间如何实现通信

1. 我们把通信过程分为四个阶段

   > 蓝线代表主机，绿线代表从机
   >

   - 起始位：在**SCL**高电压时，向**SDA**发送下降沿

     - 在数据传输开始之前，总线上空闲，由于上拉电阻的存在，SCL和SDA上都是高电压，此时只需要将SDA线拉低，就可以发送一个起始位

       ![image](assets/image-20260812171659-9kenlru.png)

   - 寻址：主机向总线发送从机的地址

     <span data-type="text" style="color: var(--b3-font-color8);">从机地址</span>有<span data-type="text" style="color: var(--b3-font-color11);">7位</span>和<span data-type="text" style="color: var(--b3-font-color7);">10位</span>，10位复杂，只学习7位

     - 假设这些从机的地址是0x78，0x7a，0x22，…，0xf0

       - 以0x78为例，0x78转化为二进制，

         最后一位丢掉后为**0111100**，最后一位**​`R/W#`​** 代表数据传输的方向

         > R/W# = 0,写
         >
         > R/W# = 1,读
         >

         - R - Read，读
         - W - Write，写
         - \# - 低电压有效
     - ![image](assets/image-20260812203252-g5xpzq9.png)
     - 发送完从机的地址之后，主机释放SDA线

       ![image](assets/image-20260812213757-zst7t11.png)
     - 从机应答为**ACK - Acknowledge** - 应答

       或是**NAK - Not Acknowledge** - 不应答

       - 寻址阶段NAK的原因

         1. 地址填错，从机不存在
         2. 寻址从机正忙，来得及回复ACK
         3. 从机故障

   - 数据传输

     - I2C以字节为单位传输数据，每次可以传输多个字节
     - ![image](assets/image-20260812220507-wsk9eao.png)
   - 停止位：在SCL高电压时，向SDA发送上升沿

     ![image](assets/image-20260812220642-5taimvg.png)

     - 举例：向从机0x78写0x5a，0x33，读一个字节

       ![image](assets/image-20260812221105-po3m9qh.png)

       ![image](assets/image-20260812221123-gkyvfz9.png)
   - ---

2. 补充知识点：  
   I2C通过控制高低压变化来进行信号传输

   在STM32中，仅支持标准模式和快速模式

   ![image](assets/image-20260812221651-eije7yz.png)

   - 在快速模式下，可以设置时钟信号的占空比

     ![image](assets/image-20260812221735-cacogux.png)

     - **一般情况下，我们选择 2 / 1 的占空比**

---

## 4.2 简单数据收发实验

> 本次实验的目的就是做到**把屏幕点亮**

### 一、材料介绍

![image](assets/image-20260812223007-5x1qc1e.png)

![image](assets/image-20260813130443-7yi0tif.png)

![13ddc0e73861908dc9d46c924fa6b15](assets/13ddc0e73861908dc9d46c924fa6b15-20260813123449-527irg2.jpg)

---

### 二、代码

1. 打开 **CubeMX**

   - 点击 **System Core - sys - Debug**，调整为 **Serial Wire**
   - 我们要使用**板载LED**作为指示灯

     - 所以我们要首先配置**PC13引脚**
     - 在**CubeMX**右边的引脚分配图里面找到**PC13引脚**
     - 左键点击 设置为 **GPIO_output**
   - **System Core - GPIO - Configuration**

     - 设置初始电压为 **High**
     - 模式设置为 **Output open-drain**
   - 左侧点击 **Connectivity - I2C1**

     **I2C**选项内：![image](assets/image-20260813124719-0pote3q.png)

     我们一般用不到 **SMBus**，所以这里选择 **I2C**
   - 接着，下方会出现一些参数：

     ![image](assets/image-20260813125259-fgh1qqq.png)

     - STM32有两种做法：

       ![image](assets/image-20260813125333-oc58z73.png)
     - 本次实验中，STM32作为主机，我们只需设置主机参数即可

       - ![image](assets/image-20260813125627-hf3d65l.png)
   - 可以发现，CubeMX已经帮助我们自动设置了I2C的引脚

     ![image](assets/image-20260813125833-xghnil2.png)
   - **PB7** 对应 **SDA，PB6** 对应 **SCL**
   - 点击 **project manager** 起个名，并设置为 **MDK-ARM**

     然后 **Generate code** 即可
2. 查询屏幕件的地址

   - 需要用到这个手册

     [SSD1306.PDF](assets/SSD1306-20260813145739-q8qrz3o.pdf)

   - ![image](assets/image-20260813131006-bnslp8b.png)
   - 通过资料手册，可以发现对应的 **b1** 为 **0**

     - 进一步阅读手册之后，我们发现只需要输入这些代码即可

       ```cpp
       uint8_t commands = {
       	0x00,//命令流
       	0x8d,0x14,//使能电荷泵
       	0xaf,//打开屏幕的开关
       	0xa5,//让屏幕全亮
       }
       ```
3. **编程接口**

   - ```cpp
     //向从机写数据
     HAL_StatusTypeDef HAL_I2C_Master_Transmit(I2C_HandleTypeDef *hi2c,
     													uint16_t DevAddress,
     													 uint8_t *pData,
     													uint16_t Size,
     													uint32_t Timeout)
     ```

     - 参数**hi2c**：填写**i2c**的句柄指针
     - 参数**DevAddress**：填写从机地址
     - 参数**pData**：填写要发送的数据
     - 参数**Size**：填写要发送数据的数量，以字节为单位
     - 参数**Timeout**：超时时间，单位时ms
     - 返回值：用来返回结果：成功还是失败

       - **HAL_OK** - 成功
       - **HAL_ERROR** - 发送出错
       - **HAL_BUSY** - i2c接口忙
   - 从从机读数据

     ```cpp
     HAL_StatusTypedef HAL_I2C_Master_Receive(I2C_HandleTypeDef *hi2c,
     													uint16_t DevAddress,
     													 uint8_t *pData,
     													uint16_t Size,
      													uint32_t Timeout)
     ```

### 三、写入程序

![image](assets/image-20260813140505-50dgfrf.png)

- 打开keil，输入

- ![image](assets/image-20260813140538-xfh4aur.png)

- 同时，我们还想将板载LED作为指示灯使用

  通过知识手册可以知道，我们可以通过I2C总线读取字节，获知屏幕是否点亮：**这个状态字由八个比特位表示，其中第六个字节代表开关**

  ![image](assets/image-20260813140631-pkeg3yw.png)

- ```cpp
  uint8_t dataRcvd;
  HAL_I2C_Master_Receive(&hi2c1,
  						0x78,
  						&dataRcvd,
  						1,
  						HAL_MAX_DELAY);
  if((dataRcvd & (1<<6)) == 0){
  	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
  }else{
  	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
  }
  ```

### 四、完整代码

```cpp
  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_I2C1_Init();
  /* USER CODE BEGIN 2 */
	uint8_t commands[] = {0x00,0x8d,0x14,0xaf,0xa5};
	
	HAL_I2C_Master_Transmit(&hi2c1,0x78,commands,sizeof(commands)/sizeof(commands[0]),HAL_MAX_DELAY);
	
	uint8_t dataRcvd;
	HAL_I2C_Master_Receive(&hi2c1,0x78,&dataRcvd,1,HAL_MAX_DELAY);
	
	if((dataRcvd & (0x01 << 6)) == 0)
	{
		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
	}
	else
	{
		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
	}
	
  /* USER CODE END 2 */
```

- ![image](assets/image-20260813141509-oeyyay8.png)

- **运行结果如下：**

- ![image](assets/image-20260813141524-a0bl27v.png)

---

# 时钟系统篇

> 关于时钟，我们需要用到这两个芯片手册

- [DS5319 stm32f10x中等密度mcu数据手册.pdf](assets/DS5319%20stm32f10x中等密度mcu数据手册-20260813145153-p737vsy.pdf)

  [RM0008 STM32F10xxx参考手册（中文）.pdf](assets/RM0008%20STM32F10xxx参考手册（中文）-20260813145153-5pwlkub.pdf)

---

## 5.1 时钟系统基础知识

### 一、单片机的内部结构

> 我们在学习时钟系统之前，有必要先了解一下单片机的内部结构

#### 不妨先拿电脑举例：

- ![image](assets/image-20260813150916-w79ca20.png)

1. 首先要一块主板

   然后是CPU，硬盘，内存条，把他们装到主板上
2. PCIe插槽可以用来拓展

   对应的是一张PCIe转USB板卡与其连接，拓展出USB2.0和3.0
3. 进而可以使用USB hub拓展出更多的USB接口

   最后便可以用这些接口来连接一些外部设备

#### 单片机其实类似：

- ![image](assets/image-20260813150953-tfh0gr9.png)

---

#### 三条总线：

![image](assets/image-20260813151240-27m9gp1.png)

---

### 二、数字电路

> 数字电路可以分为两类，分别是组合逻辑电路（不含记忆元件）
>
> 以及时序逻辑电路（含有记忆元件）——不仅和当前，还和过去的输入有关

![image](assets/image-20260813151441-syca37p.png)

- 时序逻辑电路需要有时钟一样的电信号节拍才能工作

#### 单片机的每一个模块都包含记忆性原件：

- ![image](assets/image-20260813151633-40gixay.png)
- 因此它们都属于时序电路，需要提供时钟信号
- 由于他们所需要的时钟信号的频率不同，如何产生或者分配便成为了一个问题

#### 答案是——两棵树：

![image](assets/image-20260813171752-um3krj1.png)

- 树叶表示单片机内各种各样的模块
- 时钟信号从树根产生，经过树干的加工和计算，提供给树叶

  ![image](assets/image-20260813172020-bwrksv2.png)

- 左边的大树给绝大部分模块提供时钟
- 右边这棵小树只为RTC模块和WDG模块提供时钟
- 因此我们主要学习的部分是这棵大树
- 两个数根，意味着有两种时钟来源
- 对于左边这棵大树来说

  - 频率一般都是几兆到几十兆hz，速度比较快，我们暂时起名叫做高速
  - 相对右边这棵树，仅仅只有几十**khz**
  - ![image](assets/image-20260813172326-8pn4boy.png)
  - ‍

- |**类型**|**速度**|**位置**|**内部时钟**|**外部时钟**|**英文缩写含义**|
  | ------| ------| ------| --------------------| --------------------| -----------------------------------------------------------------------------------------|
  |大树|高速|内部|高速内部时钟 (HSI)|高速外部时钟 (HSE)|HS - High Speed - 高速<br />LS - Low Speed - 低速<br />I - Internal - 内部<br />E - External - 外部|
  |小树|低速|外部|低速内部时钟 (LSI)|低速外部时钟 (LSE)|HS - High Speed - 高速<br />LS - Low Speed - 低速<br />I - Internal - 内部<br />E - External - 外部|

- ![image](assets/image-20260813172744-s1wuwfq.png)

- ![image](assets/image-20260813173603-d1lxdhr.png)

- 这棵树有两个大树叉，左叉对应了挂载在 **APB1总线** 上的模块，右叉对应了 **APB2** 的模块
- ![image](assets/image-20260813174834-ghdpoxs.png)

- 每一个树枝对应了一个分频器，其作用是对输入的时钟信号做除法

- ![image](assets/image-20260813175102-6tfxggi.png)
- 至此，我们已经了解了时钟线的全貌

---

## 5.2 时钟配置实验

> 我们通过一个小实验来看一下时钟树该如何配置

### 一、CubeMX配置

- ![image](assets/image-20260813235948-oshrwql.png)
- 如图所示，在上一节课上所学的树结构在**CubeMX**是这样呈现的
- 在单片机内，**AHB**总线连接着**CortexM3**内核，即单片机的CPU

  所以HCLK就决定了代码执行的速度

  ![image](assets/image-20260814000416-h1ub2xv.png)

- 我们可以通过 **板载LED** 闪动的快慢来间接观察代码的执行速度

- ![image](assets/image-20260814000843-byjd8l3.png)

- 箭头所指就是**CortexM3**

  - 在默认状态下，我们使用**HSI（8Mhz）** 频率作为**SYSCLK**的频率

    ![image](assets/image-20260814001337-5925wgu.png)
  - 从而，**CortexM3**的频率和**HCLK**相等，也是8兆赫兹（800万次/秒）

    ——最快每秒钟可以执行800万条命令
- 我们不妨这样：

  ```cpp
  uint32_t i;
  // 点亮板载LED
  HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
  // 执行100万次for循环（耗时约1s）
  for(i=0;i<1000000;i++);
  // 熄灭板载LED
  HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
  // 执行100万次for循环（耗时约1s）
  ```

  这样**LED**就可以以两秒为周期进行闪烁

- 现在点击 **Pinout & Configuration** 选项卡，回到配置界面

  - 右侧 **Pinout** 界面点击选择 **PC13**，选择 **GPIO_Output**
  - 点击 **GPIO - PC13** 引脚

    - 输出电压为 **High**
    - **mode** 设置为 **开漏模式**
- 给工程起名字：叫做 **ClockConfig**

  调整为 **MDK-ARM**
- **Generate Code**之后，在while1内做出如下设置：

  ```cpp
    while (1)
    {
  		uint32_t i;
  		
  		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
  		
  		for(i=0;i<1000000;i++){}
  		
  		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
      	
  		for(i=0;i<1000000;i++){}
  	/* USER CODE END WHILE */

      /* USER CODE BEGIN 3 */
    }
    /* USER CODE END 3 */


  ```

- 同时，点击**keil**的魔术棒，在**C/C++** 栏目中找到**Optimization**选项，然后选择 **-O0**

  ![image](assets/image-20260815152213-wgd2uyl.png)
- 烧录后，**LED**开始闪烁

### 二、加快速度

- 在CubeMX中调整设置，让每一个模块都达到运行的最大值

  ![image](assets/image-20260815152350-paysxq4.png)

- ![image](assets/image-20260815152552-9xewml4.png)

- ![image](assets/image-20260815152610-mquq4cx.png)

- ![image](assets/image-20260815152709-8fck6s0.png)

- ![image](assets/image-20260815152748-6271ktx.png)

- ![image](assets/image-20260815152851-owkl6xf.png)

- ![image](assets/image-20260815152932-ruv2kd8.png)

- 修改后，重新烧录，**LED** 闪烁速度加快
- 试验结束

---

# SPI篇

> **串行外设接口：SPI —— Serial Peripheral Interface**
>
> 适用于高速、双向数据传输场景
>
> 由于一些模块需要传输的数据量会比较大，所以需要SPI总线

- **本篇你需要准备的手册：**

  **flash** 模块说明：[W25Q64BV.PDF](assets/W25Q64BV-20260818201251-ts9ev3u.pdf)

## 6.1 总线结构

> 比如`flash`​模块，项目开发中，我们需要将项目的数据存储而不会丢失，这个时候**flash**就充当了移动硬盘的作用，
>
> 由于既要向模块传入数据，又要读取数据，所以通信的方向是双向的，而且传输的速度比较快，所以flash就特别适合通过SPI总线与单片机进行通信

### 一、SPI总线由四条线组成：

- **MOSI : Master(主机) Output(输出) Slave(从机) Input(输入)**

  ![image](assets/image-20260816204818-kw7dbpi.png)
- **MISO:Master Input Slave Output**

  ![image](assets/image-20260816205511-6erer5n.png)
- **SCK:Serial Clock**

  时钟频率越高，数据传输速度越快

  ![image](assets/image-20260816205604-vr1ap51.png)
- **NSS:Negative Slave Select 低电压有效的从机选择线**

  ![image](assets/image-20260816210309-82mqm1e.png)

  - 有多少个从机，就连多少个NSS线

---

### 二、通信流程

- ![image](assets/image-20260816211108-rn3mvm7.png)

1. 主机通过 **MOSI** 向从机发送数据
2. 从机通过 **MISO** 向主机发送数据
3. 主机的 **SCK** 与从机的 **SCK** 相连接，发送时钟信号
4. 主机的每一个 **NSS** 引脚和从机相连接

### 三、通信样例

- 主机向从机发送占用1字节的100

- 由于SPI通信方向双向，主机也会从从机收到1字节的数据

- 目标从机是从机1，因此向从机1输出低电压，其余从机输出高电压
- ![image](assets/image-20260816212020-fq1sj1j.png)

- 主机产生时钟信号（方波）并发送
- 通过**MOSI**，每个时钟周期发送一个位

- ![image](assets/image-20260816212542-6yvtdcf.png)

- 通信结束

---

## 6.2 五个参数

> - 波特率
> - 比特位传输顺序  **(MSB First / LSB First)**
> - 数据位长度(8位 / 16位)
> - 时钟的极性
> - 时钟的相位

### 一、波特率

> 波特率 = 每秒钟传输高低电压的数量
>
> 波特率越大，数据传输的速度就越快

- **SPI**总线没有规定波特率的范围，一般取**几兆到几十兆bps**
- 在实际的项目中，如何选择合适的波特率？

  - 选择允许的最大值
  - 考虑设备所能承受的极限 (80MHz)

    - flash 时钟波特率最高为80MHz，选取时便不能超过这个值
  - 考虑电路板所能承受的极限 （10MHz）

- 综上，选择 **10Mbps**

### 二、比特位传输顺序

- 比如对于一个无符号8位整数

  - 每个比特位有不同的权重
  - ![image](assets/image-20260817090835-lf6e2z7.png)
  - bit0 的权重最低，称为**LSB：Least Significant Bit 最低有效位**
  - bit7 的权重最高，称为**MSB：Most Significant Bit 最高有效位**
  - MSB First：先传最高有效位
  - LSB First ：先传最低有效位

    - 举个例子：

    ![image](assets/image-20260817091550-bujt5ta.png)

    - 如果传输16位的整数（教程推荐**8bit**方式）：

      ![image](assets/image-20260817092007-50fnh3n.png)

---

### 三、时钟的极性

- ![image](assets/image-20260817092239-v6btwrc.png)

- ![image](assets/image-20260817092309-f2nv2y7.png)

---

### 四、时钟的相位

- ![image](assets/image-20260817092405-n5fhlez.png)

- 对应时钟的机型有两种，采集方式也分为两种：

  ![image](assets/image-20260817092455-22amjso.png)
- 由此引申出4种时钟模式：

  ![image](assets/image-20260817092634-av41rzt.png)

---

## 6.3 按钮实验-flash

> 我们要实现这么一个事情，每按一次按钮，LED亮灭变化切换一次

### 一、连接原理

![image](assets/image-20260818112624-ba7h0e8.png)

- **捕捉按钮按下动作**

  ![image](assets/image-20260818113520-fgkk1mt.png)

- **捕捉按钮开启动作**

  ![image](assets/image-20260818113550-yjy6lke.png)

---

### 二、编写代码结构

```cpp
uint8_t pre = 1;
uint8_t cur = 1;
while(1){
	pre = cur; // 更新pre的值
	// 更新cur的值
	if(HAL_GPIO_ReadPin(PA0)==GPIO_PIN_SET)
		cur = 1;
	else cur = 0;
	if(pre != cur){ // 捕获到了变化
		if(cur == 0){} //按钮按下瞬间
		else{}//按钮抬起瞬间
	}
}
```

- 在最后一个 **if-else** 里面，我们要设计一个控制按钮亮灭的代码，为了和后续章节衔接，我们这样设计：

  ```cpp
  uint8_t ledState = 0;//负责保存LED的当前状态，0 - 熄灭，1 - 点亮

  // 切换LED的亮灭状态
  if(ledState == 0){  // LED灭
  	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
  	ledState = 1; // 更新ledstate
  }
  else{
  	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
  	lesState = 0;
  }
  ```

---

### 三、CubeMX操作

1. 打开 **CubeMX**，创建 **New project**

   左侧 **Sys - Debug** ：选择 **Serial Wire**
2. 在右边找到**PC13**引脚，左键选择**GPIO_output**

   ![image](assets/image-20260818141956-8tvaikd.png)

3. 点击**PA0**，选择**GPIO_Input**

4. 在 **GPIO** 设置区域中，如下更改

   ![image](assets/image-20260818151738-mu328rq.png)

5. 和以往实验一样，点击 **project manager** 选择 **MDK-ARM**，生成 **project** 即可

---

### 四、keil操作

```cpp
  /* USER CODE BEGIN WHILE */
	
	uint8_t pre = 1,cur = 1;
	uint8_t ledState = 0;
	
  while (1)
  {
		pre = cur;
		
		if (HAL_GPIO_ReadPin(GPIOA,GPIO_PIN_0) == GPIO_PIN_SET)
		{
			cur = 1;
		}
		else
		{
			cur = 0;
		}
		
		if(pre != cur)
		{
			if(cur == 0){}//button push
				else{ //button release
					if (ledState == 1)
					{
						HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
						ledState = 0;
					}
					else
					{
						HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
						ledState = 1;
					}
				} 
		}
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}
```

---

### 五、消抖处理

- 按钮按下后，实际可能出现这种情况：

  ![image](assets/image-20260818161715-d0qunjs.png)

- 这样可能导致LED多次闪烁
- 因此，我们需要在代码中引入**Delay**

```cpp
  /* USER CODE BEGIN WHILE */
	
	uint8_t pre = 1,cur = 1;
	uint8_t ledState = 0;
	
  while (1)
  {
		pre = cur;
		
		if (HAL_GPIO_ReadPin(GPIOA,GPIO_PIN_0) == GPIO_PIN_SET)
		{
			cur = 1;
		}
		else
		{
			cur = 0;
		}
		
		if(pre != cur)
		{
			HAL_Delay(10) //修改处理
			if(cur == 0){}//button push
				else{ //button release
					if (ledState == 1)
					{
						HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
						ledState = 0;
					}
					else
					{
						HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
						ledState = 1;
					}
				} 
		}
    /* USER CODE END WHILE */
```

---

- 最后，编译运行即可

---

## 6.4 外部flash实验

> **6.4**与**6.5** 是 **6.3** 的**下一步实验**，通过这个实验，了解SPI总线在电路中的作用。需要知道的是，**flash模块**在电路中提供了将**LED**亮灭记忆化存储的功能。
>
> **将电路如下连接：**
>
> ![image](assets/image-20260819113150-a2vfy44.png)
>
> **本节我们先对SPI的设置进行初始化，同时对相关参数做一个了解**

### 一、理论部分

1. **flash**模块在本实验中作为**从机**

   ![image](assets/image-20260818180327-d95mqs1.png)

### 二、CubeMX操作

1. #### 打开 **6.3** 创建的 **project**

   - 点击 **Sys - Debug**：选择**Serial Wire**
   - 点击 **Connectivity**

     - 在两个SPI接口中选择**SPI 1**

       - 点击**SPI 1 - Mode：**​**<u>选择Full-Duplex Master</u>**

         - 由于 **Slave** 为**从机模式**，比较复杂，此处不讲解
       - ![image](assets/image-20260818181407-6c8qin1.png)
     - 在 **SPI 1** 中，还有一个参数需要设置：**Hardware NSS**

       - **<u>Disable - 不使用硬件NSS（选择该选项）</u>**
       - **Hardware NSS Input Signal** - 使用硬件NSS，且作为输入
       - **Hardware NSS Output Signal** - 使用硬件NSS，且作为输出
     - **硬件NSS用于多主机通信，基本用不到**
     - 可以发现 **CubeMX** 自动分配好了引脚

       ![image](assets/image-20260819111242-36lxb9u.png)
   - 在右侧选择 **PA4 引脚**，设置为 **GPIO_Output**

     - 点击左侧的 **GPIO**，点击 **PA4**，在下方参数选择**Push Pull（通用输出推挽）** ，**Output level** 选择 **High，** 最大输出速度选择 **High**
   - 点击栏目左侧的 **Connectivity，** 可以看到下面的**Parameter Settings:**

     ![image](assets/image-20260819113441-lwvfuz3.png)

     1. ##### 基本参数：

        - **Frame Format 数据帧格式**：选择 **Motorola**

          ||数据线|帧同步|特点|
          | -----------| ---------------------| --------| -----------------|
          |Motorola|MOSI MISO|无|标准SPI总线|
          |TI|MOSI MISO|有|带帧同步信号|
          |Microwire|SI SO|无|简化的SPI总线|
          |Dual SPI|I/O0 I/O1|无|2倍带宽高速传输|
          |Quad SPI|I/O0 I/O1 I/O2 I/O3|无|4倍带宽高速传输|
        - **Data Size 数据位长度**：**选择8 Bits**

          |数据位宽|描述|
          | ----------| ---------------------------------|
          |8 Bits|8个比特位一组，每次传输一个字节|
          |16 Bits|16个比特位一组，每次传输16比特|
        - **First Bit 数据位的传输顺序**：**MSB First**

          |传输顺序|描述|
          | -----------| -------------|
          |MSB First|代表先传MSB|
          |LSB First|代表先传LSB|

          通过翻查 flash 模块的手册，我们在里面能够找到很多波形图，以这张图为例：

          ![image](assets/image-20260819114413-ar1o779.png)
        - 由图可知，数据传输为8BITS形式，MSB先传
     2. ##### 时钟参数：

        - **Prescaler（分频系数）** ：我们可以通过改变分频系数来调整波特率，如下图所示，默认情况下PCLK2的频率是8hz

          $$
          波特率 = PCLKx / 分频系数
          $$

          为了使系统较为稳定，我们选择 **8** 分频系数

          ![image](assets/image-20260819114713-8rkyv5w.png)

          ![image](assets/image-20260819114739-h78x3c8.png)
        - **Clock Polarity(CPOL) 时钟极性：选择高**

          ![image](assets/image-20260819123758-61btg82.png)

          - 对应五个参数章节的 **模式1** 和 **模式3**

          ![image](assets/image-20260819115344-d9yqe04.png)
        - **Clock Phase(CPHA) 时钟相位：选择第二边沿 2 Edge**

          ![image](assets/image-20260819115448-np6obdr.png)
     3. ##### 高级参数：用不到，无需设置

        ![image](assets/image-20260819124003-ox7emy2.png)
2. 接着选择MDKARM，生成code即可

---

## 6.5 flash数据存储

> 重点介绍 **SPI** 数据读写，完成实验内容
>
> 建议结合 **flash** 手册学习

### 一、三个编程接口

1. <span data-type="text" style="color: var(--b3-font-color8);">发送</span>数据

   ```cpp
   HAL_StatusTypeDef HAL_SPI_Transmit(SPI_HandleTypeDef *hspi,
   												uint8_t *pData,
   											   uint16_t Size,
   											   uint32_t Timeout)
   ```

   - **参数hspi**：填写SPI句柄的指针
   - **参数pData**：填写要发送的数据
   - **参数Size**：填写要发送的数据的数量，以字节为单位
   - **参数Timeout**：超时时间，单位是ms

   **举一个比较实际的例子：**

   - ![image](assets/image-20260819162022-wsbh6jl.png)

2. <span data-type="text" style="color: var(--b3-font-color8);">接收</span>数据

   ```cpp
   HAL_StatusTypeDef HAL_SPI_Receive(SPI_HandleTypeDef *hspi,
   												uint8_t *pData,
   											   uint16_t Size,
   											   uint32_t Timeout)
   ```

   - 参数**hspi**：填写SPI句柄的指针
   - 参数**pData**：填写接收缓冲区
   - 参数**Size**：填写要发送的数据的数量，以字节为单位

   - 参数**Timeout**：超时时间，单位是ms

   **举一个比较实际的例子：**

   - ![image](assets/image-20260819163120-u9qkpby.png)
3. <span data-type="text" style="color: var(--b3-font-color8);">发送</span>数据的同时<span data-type="text" style="color: var(--b3-font-color8);">接收</span>数据  **(I2C无法做到，SPI可以)**

   ```cpp
   HAL_StatusTypeDef HAL_SPI_TransmitReceive(SPI_HandleTypeDef *hspi,
   													uint8_t *pTxData，
   													uint8_t *pRxData,
   												   uint16_t Size,
   												   uint32_t Timeout)
   ```

   - 参数hspi：填写SPI句柄的指针
   - 参数pTxData：填写要发送的数据
   - 参数pRxData：填写接收数据缓冲区
   - 参数Size：发送数据的数量 = 接收数据的数量，以字节为单位

   **举一个比较实际的例子：**

   - ![image](assets/image-20260819163929-m6lb8wv.png)

---

### 二、flash数据写入

> ![image](assets/image-20260819164135-978a2nq.png)

- 写入过程共六个过程，如下图：

  ![image](assets/image-20260819164223-whlfa87.png)

---

#### 声明函数（保存LED当前状态）

```cpp
static void SaveLEDState(uint8_t ledState);
static void SaveLEDState(uint8_t ledstate){
	// #1.写使能
	// #2.扇区擦除
	HAL_Delay(100);
	// #3.写使能
	// #4.页编程
	HAL_Delay(10);
}
```

#### Keil编写保存状态部分：

- 首先找到 **BEGIN PFP** 与 **END PFP**
- 中间写入函数声明：

  ```cpp
  /* USER CODE BEGIN PFP */
  static void SaveLEDState(uint8_t ledState);
  /* USER CODE END PFP */
  ```

- 找到 **BEGIN 0** 与 **END 0**
- 中间写入函数框架：

  ```cpp
  static void SaveLEDState(uint8_t ledState)
  {
  	// #1.写使能
  	// #2.扇区擦除
  	HAL_Delay(100);
  	// #3.写使能
  	// #4.页编程
  	HAL_Delay(10);
  }
  ```

1. **写使能第一部分（手册11.2.4）：**

   ![image](assets/image-20260819184351-42ejfcu.png)
2. **扇区擦除（11.2.17）：**

   ![image](assets/image-20260819184657-cene79e.png)
3. **写使能第二部分：**

   **与 1 相同**
4. **页编程（11.2.15）：**

   ![image](assets/image-20260819184900-gh2qowi.png)

- ##### 完整代码：
- ```cpp
  static void SaveLEDState(uint8_t ledState)
  {
  	// #1. 写使能
  	uint8_t writeEnableCmd[] = {0x06};
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, writeEnableCmd, 1, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	// #2. 扇区擦除
  	
  	uint8_t sectorErase[] = {0x20, 0x00, 0x00, 0x00};
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, sectorErase, 4, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	HAL_Delay(200);
  	// #3. 写使能
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, writeEnableCmd, 1, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	// #4. 页编程
  	uint8_t pageProgCmd[5];
  	pageProgCmd[0] = 0x02;
  	pageProgCmd[1] = 0x00;
  	pageProgCmd[2] = 0x00;
  	pageProgCmd[3] = 0x00;
  	pageProgCmd[4] = ledState;
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, pageProgCmd, 5, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	HAL_Delay(20);
  }
  ```

- 按钮抬起之后，我们要存储 **ledstate**，因此在 **main** 方法里面**要加入这么一段：**

  ```cpp
  SaveLEDState(ledState);
  ```

  ![image](assets/image-20260819185314-nxsg365.png)

---

### 三、flash数据读取

#### Keil编程：

- ##### Read data（11.2.8）

  ![image](assets/image-20260819190501-6bd0lw4.png)

- 此处用到Transmit的目的是让flash识别命令

- 对应地，将代码填入，汇总后为：

  ```cpp
  /* USER CODE BEGIN PFP */
  static void SaveLEDState(uint8_t ledState);
  static uint8_t LoadLEDState(void);
  /* USER CODE END PFP */

  /* Private user code ---------------------------------------------------------*/
  /* USER CODE BEGIN 0 */
  static uint8_t LoadLEDState(void)
  {
      uint8_t ReadCmd[] = {0x03, 0x00, 0x00, 0x00, 0xff};
      uint8_t readData[5];
      
      HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
      
      HAL_SPI_TransmitReceive(&hspi1, ReadCmd, readData, 5, HAL_MAX_DELAY);
      //HAL_SPI_Receive(&hspi1, &readData, 1, HAL_MAX_DELAY);
      
      HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
      
      return readData[4];
  }

  static void SaveLEDState(uint8_t ledState)
  {
  	// #1. 写使能
  	uint8_t writeEnableCmd[] = {0x06};
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, writeEnableCmd, 1, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	// #2. 扇区擦除
  	
  	uint8_t sectorErase[] = {0x20, 0x00, 0x00, 0x00};
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, sectorErase, 4, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	HAL_Delay(200);
  	// #3. 写使能
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, writeEnableCmd, 1, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	// #4. 页编程
  	uint8_t pageProgCmd[5];
  	pageProgCmd[0] = 0x02;
  	pageProgCmd[1] = 0x00;
  	pageProgCmd[2] = 0x00;
  	pageProgCmd[3] = 0x00;
  	pageProgCmd[4] = ledState;
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, pageProgCmd, 5, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	HAL_Delay(20);
  }
  ```

- 最后，我们需要在 **main** 方法中补充如下代码

  ```cpp
  //程序开始之前
  ledState = LoadLEDState(); // 从Flash加载LED的状态
  //如果ledState等于1，点亮LED
  if(ledState == 1){
  	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET)
  }else{
  	HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET)
  }
  ```

- 与教学视频不同的是，如果草率的把这一段代码放在 **main()**  最开始，即 **while循环** 之前，会出现断电重连后**不恢复LED**状态的情况。

  **问题根源：**  初始化时 **Flash** 可能还没准备好（比如刚上电，Flash内部还在初始化），读取返回了错误值（如 `0xFF`），于是LED被设置为灭。之后主循环再也不读Flash了，所以LED一直灭。

  因此，做出如下更改：

  ```cpp
  uint8_t pre = 1, cur = 1;
  uint8_t ledState = 0;
  	

    while (1)
    {
  		ledState = LoadLEDState();
  	
  		if(ledState == 1)
  		{
  			HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
  		}
  		else
  		{
  			HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
  		}
  		pre = cur;
  		
  		if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET)
  		{
  			cur = 1;
  		}
  		else
  		{
  			cur = 0;
  		}
  		
  		if(pre != cur)
  		{
  			HAL_Delay(10);
  			if(cur == 0){} // 按钮按下
  			else 
  			{
  				if(ledState == 1)
  				{
  					HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
  					ledState = 0;
  				}
  				else
  				{
  					HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
  					ledState = 1;
  				}
  				SaveLEDState(ledState);
  			} // 按钮抬起
  		}
      /* USER CODE END WHILE */

      /* USER CODE BEGIN 3 */
    }
    /* USER CODE END 3 */
  }
  ```

- **上述修改用轮询掩盖了初始化时序问题，虽然不是最优解，但确实解决了问题。**
- **本工程完整代码如下：**

  ```cpp
  /* USER CODE BEGIN Header */
  /**
    ******************************************************************************
    * @file           : main.c
    * @brief          : Main program body
    ******************************************************************************
    * @attention
    *
    * Copyright (c) 2024 STMicroelectronics.
    * All rights reserved.
    *
    * This software is licensed under terms that can be found in the LICENSE file
    * in the root directory of this software component.
    * If no LICENSE file comes with this software, it is provided AS-IS.
    *
    ******************************************************************************
    */
  /* USER CODE END Header */
  /* Includes ------------------------------------------------------------------*/
  #include "main.h"

  /* Private includes ----------------------------------------------------------*/
  /* USER CODE BEGIN Includes */

  /* USER CODE END Includes */

  /* Private typedef -----------------------------------------------------------*/
  /* USER CODE BEGIN PTD */

  /* USER CODE END PTD */

  /* Private define ------------------------------------------------------------*/
  /* USER CODE BEGIN PD */

  /* USER CODE END PD */

  /* Private macro -------------------------------------------------------------*/
  /* USER CODE BEGIN PM */

  /* USER CODE END PM */

  /* Private variables ---------------------------------------------------------*/
  SPI_HandleTypeDef hspi1;

  /* USER CODE BEGIN PV */

  /* USER CODE END PV */

  /* Private function prototypes -----------------------------------------------*/
  void SystemClock_Config(void);
  static void MX_GPIO_Init(void);
  static void MX_SPI1_Init(void);
  /* USER CODE BEGIN PFP */
  static void SaveLEDState(uint8_t ledState);
  static uint8_t LoadLEDState(void);
  /* USER CODE END PFP */

  /* Private user code ---------------------------------------------------------*/
  /* USER CODE BEGIN 0 */
  static uint8_t LoadLEDState(void)
  {
      uint8_t ReadCmd[] = {0x03, 0x00, 0x00, 0x00, 0xff};
      uint8_t readData[5];
      
      HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
      
      HAL_SPI_TransmitReceive(&hspi1, ReadCmd, readData, 5, HAL_MAX_DELAY);
      //HAL_SPI_Receive(&hspi1, &readData, 1, HAL_MAX_DELAY);
      
      HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
      
      return readData[4];
  }

  static void SaveLEDState(uint8_t ledState)
  {
  	// #1. 写使能
  	uint8_t writeEnableCmd[] = {0x06};
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, writeEnableCmd, 1, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	// #2. 扇区擦除
  	
  	uint8_t sectorErase[] = {0x20, 0x00, 0x00, 0x00};
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, sectorErase, 4, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	HAL_Delay(200);
  	// #3. 写使能
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, writeEnableCmd, 1, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	// #4. 页编程
  	uint8_t pageProgCmd[5];
  	pageProgCmd[0] = 0x02;
  	pageProgCmd[1] = 0x00;
  	pageProgCmd[2] = 0x00;
  	pageProgCmd[3] = 0x00;
  	pageProgCmd[4] = ledState;
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
  	
  	HAL_SPI_Transmit(&hspi1, pageProgCmd, 5, HAL_MAX_DELAY);
  	
  	HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_SET);
  	
  	HAL_Delay(20);
  }
  /* USER CODE END 0 */

  /**
    * @brief  The application entry point.
    * @retval int
    */
  int main(void)
  {

    /* USER CODE BEGIN 1 */

    /* USER CODE END 1 */

    /* MCU Configuration--------------------------------------------------------*/

    /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
    HAL_Init();

    /* USER CODE BEGIN Init */

    /* USER CODE END Init */

    /* Configure the system clock */
    SystemClock_Config();

    /* USER CODE BEGIN SysInit */

    /* USER CODE END SysInit */

    /* Initialize all configured peripherals */
    MX_GPIO_Init();
    MX_SPI1_Init();
    /* USER CODE BEGIN 2 */

    /* USER CODE END 2 */

    /* Infinite loop */
    /* USER CODE BEGIN WHILE */
  	
  	uint8_t pre = 1, cur = 1;
  	uint8_t ledState = 0;
  	

    while (1)
    {
  		ledState = LoadLEDState();
  	
  		if(ledState == 1)
  		{
  			HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
  		}
  		else
  		{
  			HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
  		}
  		pre = cur;
  		
  		if (HAL_GPIO_ReadPin(GPIOA, GPIO_PIN_0) == GPIO_PIN_SET)
  		{
  			cur = 1;
  		}
  		else
  		{
  			cur = 0;
  		}
  		
  		if(pre != cur)
  		{
  			HAL_Delay(10);
  			if(cur == 0){} // 按钮按下
  			else 
  			{
  				if(ledState == 1)
  				{
  					HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);
  					ledState = 0;
  				}
  				else
  				{
  					HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_RESET);
  					ledState = 1;
  				}
  				SaveLEDState(ledState);
  			} // 按钮抬起
  		}
      /* USER CODE END WHILE */

      /* USER CODE BEGIN 3 */
    }
    /* USER CODE END 3 */
  }

  /**
    * @brief System Clock Configuration
    * @retval None
    */
  void SystemClock_Config(void)
  {
    RCC_OscInitTypeDef RCC_OscInitStruct = {0};
    RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

    /** Initializes the RCC Oscillators according to the specified parameters
    * in the RCC_OscInitTypeDef structure.
    */
    RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
    RCC_OscInitStruct.HSIState = RCC_HSI_ON;
    RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
    RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
    if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
    {
      Error_Handler();
    }

    /** Initializes the CPU, AHB and APB buses clocks
    */
    RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                                |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
    RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
    RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
    RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
    RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

    if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
    {
      Error_Handler();
    }
  }

  /**
    * @brief SPI1 Initialization Function
    * @param None
    * @retval None
    */
  static void MX_SPI1_Init(void)
  {

    /* USER CODE BEGIN SPI1_Init 0 */

    /* USER CODE END SPI1_Init 0 */

    /* USER CODE BEGIN SPI1_Init 1 */

    /* USER CODE END SPI1_Init 1 */
    /* SPI1 parameter configuration*/
    hspi1.Instance = SPI1;
    hspi1.Init.Mode = SPI_MODE_MASTER;
    hspi1.Init.Direction = SPI_DIRECTION_2LINES;
    hspi1.Init.DataSize = SPI_DATASIZE_8BIT;
    hspi1.Init.CLKPolarity = SPI_POLARITY_HIGH;
    hspi1.Init.CLKPhase = SPI_PHASE_2EDGE;
    hspi1.Init.NSS = SPI_NSS_SOFT;
    hspi1.Init.BaudRatePrescaler = SPI_BAUDRATEPRESCALER_8;
    hspi1.Init.FirstBit = SPI_FIRSTBIT_MSB;
    hspi1.Init.TIMode = SPI_TIMODE_DISABLE;
    hspi1.Init.CRCCalculation = SPI_CRCCALCULATION_DISABLE;
    hspi1.Init.CRCPolynomial = 10;
    if (HAL_SPI_Init(&hspi1) != HAL_OK)
    {
      Error_Handler();
    }
    /* USER CODE BEGIN SPI1_Init 2 */

    /* USER CODE END SPI1_Init 2 */

  }

  /**
    * @brief GPIO Initialization Function
    * @param None
    * @retval None
    */
  static void MX_GPIO_Init(void)
  {
    GPIO_InitTypeDef GPIO_InitStruct = {0};
  /* USER CODE BEGIN MX_GPIO_Init_1 */
  /* USER CODE END MX_GPIO_Init_1 */

    /* GPIO Ports Clock Enable */
    __HAL_RCC_GPIOC_CLK_ENABLE();
    __HAL_RCC_GPIOA_CLK_ENABLE();

    /*Configure GPIO pin Output Level */
    HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);

    /*Configure GPIO pin Output Level */
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);

    /*Configure GPIO pin : PC13 */
    GPIO_InitStruct.Pin = GPIO_PIN_13;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_OD;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
    HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

    /*Configure GPIO pin : PA0 */
    GPIO_InitStruct.Pin = GPIO_PIN_0;
    GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
    GPIO_InitStruct.Pull = GPIO_PULLUP;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

    /*Configure GPIO pin : PA4 */
    GPIO_InitStruct.Pin = GPIO_PIN_4;
    GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
    GPIO_InitStruct.Pull = GPIO_NOPULL;
    GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
    HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

  /* USER CODE BEGIN MX_GPIO_Init_2 */
  /* USER CODE END MX_GPIO_Init_2 */
  }

  /* USER CODE BEGIN 4 */

  /* USER CODE END 4 */

  /**
    * @brief  This function is executed in case of error occurrence.
    * @retval None
    */
  void Error_Handler(void)
  {
    /* USER CODE BEGIN Error_Handler_Debug */
    /* User can add his own implementation to report the HAL error return state */
    __disable_irq();
    while (1)
    {
    }
    /* USER CODE END Error_Handler_Debug */
  }

  #ifdef  USE_FULL_ASSERT
  /**
    * @brief  Reports the name of the source file and the source line number
    *         where the assert_param error has occurred.
    * @param  file: pointer to the source file name
    * @param  line: assert_param error line source number
    * @retval None
    */
  void assert_failed(uint8_t *file, uint32_t line)
  {
    /* USER CODE BEGIN 6 */
    /* User can add his own implementation to report the file name and line number,
       ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
    /* USER CODE END 6 */
  }
  #endif /* USE_FULL_ASSERT */

  ```

- 烧录后，即可进行运行

---

# 中断篇

## 7.1 中断的概念

> 假设这样一个情景：你在读书的时候，突然来了一个电话，如果要等读完书再去接电话，那么就来不及了，因此要先放下书接一下电话，然后继续读书
>
> ![image](assets/image-20260819202035-s2k5u0p.png)
>
> 放在单片机也是这么一个道理，当出现一个突发事件（中断源）的时候，由于它的优先级很高，我们要先处理这个事件，解决程序便是一个中断响应函数

---

### 中断编程的优点：

- 突破了按部就班的做事方式，能够更快地响应突发事件

---

> 我们之前做过一个**闪灯程序**
>
> ```cpp
> void main(void)
> {
> 	while(1){
> 		HAL_GPIO_WritePin(...,...,Reset);
> 		HAL_Delay(200);
> 		HAL_GPIO_WritePin(...,...,SET);
> 		HAL_Delay(200);
> 	}
> }
> ```
>
> 也有做过**串口接收程序**
>
> ```cpp
> void main(void)
> {
> 	while(1){
> 		if(HAL_UART_Receive(...,1,0)==SUCCESS){
> 			// 对数据进行处理
> 		}
> 		else{}
> 	}
> }
> ```

### 如果我们把上面这两个程序合并会怎么样？

- ```cpp
  void main(void)
  {
  	while(1){
  		HAL_GPIO_WritePin(...,...,RESET);
  		HAL_Delay(200);
  		HAL_GPIO_WritePin(...,...,SET);
  		HAL_Delay(200);
  		HAL_UART_Receive(...,1,0);
  	}
  }
  ```

- #### 绝对不行：

  理想情况下，我们每发送一个字节，单片机就接收一个字节。

  当对侧通过 **Rx** 引脚向我们发送了五个字节的数据：**1 2 3 4 5**

  如果我们没有及时地把数据读取出来，那么缓冲区就会溢满，造成数据的丢失，串口什么时候收到数据，我们事先是不知道的，它是完全随机的，比如在闪灯的过程中。

  我们假设波特率为 **115200：**

  ![image](assets/image-20260819210314-wqctbim.png)

  而闪灯的周期却长达 **400ms** ，我们假设在闪灯的过程中串口收到数据，那么这个时候只能等到闪灯周期结束才能读出数据，那么这个时候就已经来不及了。

  ![image](assets/image-20260819210741-hg86tqf.png)

### 因此需要使用中断：

- ![image](assets/image-20260819211251-kj9sn5d.png)

- ```cpp
  void 中断响应函数(void){
  	// #1.读取数据
  	// #2.对数据进行处理
  }
  ```

- ```cpp
  void main(void){
  	while(1){
  		HAL_GPIO_WritePin(...,...,RESET);
  		HAL_Delay(200);
  		HAL_GPIO_WritePin(...,...,SET);
  		HAL_Delay(200);
  	}
  }
  ```

---

## 7.2 优先级

> 在常规程序的执行过程中如果发生了终端，单片机会帮助我们调用中断响应函数，但是如果在中断函数执行的过程中又发生了中断呢？
>
> ![image](assets/image-20260820200705-r144zk9.png)
>
> 通过中断优先级，表示中断的紧急程度

---

### 一、中断优先级分组

- 一共有16个中断优先级

  |二进制值|0000b|\~|1111b||
  | ------------| --------------------| -------| ----------------------| --|
  |十进制值|0||15||
  |优先级描述|最高优先级<br />最紧急||最低优先级<br />最不紧急||

  **中断优先级** 可以分为 **抢占优先级（pre-emption priority） 和 子优先级（sub priority）**

  - 抢占优先级 —— <span data-type="text" style="color: var(--b3-font-color6);">中断嵌套和中断排队</span>
  - 子优先级 —— <span data-type="text" style="color: var(--b3-font-color6);">中断排队</span>

  ![image](assets/image-20260820203848-uk7eqno.png)

‍

### 二、中断排队

- ![image](assets/image-20260820204145-6lm4c3e.png)
- **类似于火车排队**

  ![image](assets/image-20260820205428-int0zrz.png)

### 三、中断嵌套

- 发生中断嵌套的条件：新中断的<span data-type="text" style="color: var(--b3-font-color8);">抢占优先级</span>更<span data-type="text" style="color: var(--b3-font-color8);">高</span>
- ![image](assets/image-20260820205757-afpbk96.png)

- 中断内又一个嵌套中断

  ![image](assets/image-20260820205513-305ayvz.png)
- ![image](assets/image-20260820205537-5s962v3.png)

### 四、例子

- ![image](assets/image-20260820211824-0z069zj.png)

---

## 7.3 NVIC模块

> **NVIC** 即 **Nested Vectored Interrupt Controller**
>
> 代表嵌套向量中断控制器

- 在单片机的内部有很多模块，比如 **GPIO,RCC,I2C,SPI,ADC** 等等
- 这些模块里大部分都可以产生中断
- 主要遵循这样的逻辑：

  - 每一个箭头表示一个中断

  ![image](assets/image-20260820215345-c0g1d54.png)

  - 断开这个开关时，中断不会响应：

    ![image](assets/image-20260820215501-uwpoubn.png)
- 打开 **CubeMX**

  - 打开 **System Core - NVIC**
  - 选择 **Show** **​`all interrupts`​**

    可以看到，里面的中断是非常多的
- ![image](assets/image-20260820220242-50li059.png)

  - **打勾就代表使能了这个中断**
- ![image](assets/image-20260820220313-ft2059r.png)
- ![image](assets/image-20260820220339-wot5537.png)
- 在 **CubeMX** 中 可以进行抢占优先级和子优先级的位数
- **随后可以在每一行中断后方进行数值的设置**
- **仲裁电路**负责中断嵌套或者中断排队的选择
- 单片机内部的 **flash** 负责存储中断响应函数以及响应的中断向量，中断向量表用来定位相应的中断响应函数

- ![image](assets/image-20260820220918-1z1l58g.png)

---

## 7.4 串口中断响应实验

> 通过串口来控制LED的闪亮速度

### 一、连接原理

- ![image](assets/image-20260821112448-h346fgw.png)

- ![image](assets/image-20260821112458-8hkh5jb.png)

---

### 二、如何控制LED的闪烁速度？

```cpp
uint32_t blinkInterval = 1000; //闪灯间隔，通过改变控制

void main(){
	while(1){
		HAL_GPIO_WritePin(...,GPIO_PIN_RESET);
		HAL_Delay(blinkInterval);
		HAL_GPIO_WritePin(...,GPIO_PIN_SET);
		HAL_Delay(blinkInterval);
	}
}
```

---

### 三、CubeMX与Keil操作

- 创建新的 **project**

  选择 **System Core - SYS - Debug**

  - 选择 **Serial Wire**
- 将 **PC13** 引脚设置为 **GPIO_Output**

  - **GPIO mode** 设置为 **Output Open Drain** 模式
  - **最大输出速度** 设置为 **low（2Mhz）**
  - **GPIO output level** 设置为 **High**
- ![image](assets/image-20260821233711-fygqoqp.png)
- 打开 **main.c** 文件
- 设置全局变量

  ![image](assets/image-20260821234736-u2kth5i.png)

- 先安排闪灯循环

  - 写在 **while** 循环内部：

    ```cpp
     /* Infinite loop */
      /* USER CODE BEGIN WHILE */
      while (1)
      {
        HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
    		
    		HAL_Delay(blinkInterval);
    		
    		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
    		
    		HAL_Delay(blinkInterval);
    		/* USER CODE END WHILE */
    		
    		
        /* USER CODE BEGIN 3 */
      }
    ```

    - **随后，如下图进行设置，以取消代码优化**

      ![image](assets/image-20260822000358-wlw2eci.png)
    - 之后编译代码，点击按钮![image](assets/image-20260822000537-mutkx91.png)调试代码
    - 点击左上角的全速执行![image](assets/image-20260822000650-xmsu0by.png)
    - 可以观察到 **LED** 慢闪
    - 随后，点击上面的 **view** 菜单，再点击 **watch windows - window 1**

      - 填写 **blinkInterval**

      ![image](assets/image-20260822004004-n8vvuxw.png)
    - 可以发现，它的值是以十六进制的形式表示的，我们要把它转换为**10进制**的形式
    - 右键点击 **blinkInterval，取消勾选Hexadecimal display**
    - ![image](assets/image-20260822004148-dtblrc3.png)
    - **改成300后，闪灯的速度加快（改为50后则更快）**

      ![image](assets/image-20260822005537-sfq9ukb.png)

---

- 接下来，我们来看**如何通过串口接收命令**
- 在 **CubeMX** 如下设置

  ![image](assets/image-20260822010414-tnzm3j5.png)

- 点击 **NVIC Settings** 选项卡

  ![image](assets/image-20260822011110-uwt3dn8.png)
- **USART1 global interrupt** 代表 **串口1全局中断**
- ![image](assets/image-20260822011336-sbjwu13.png)
- 我们可以在窗口里面**使能这个中断**

  ![image](assets/image-20260822011446-oytfqn0.png)
- #### 编程接口

  ```cpp
  HAL_StatusTypeDef HAL_UART_Receive_IT(UART_HandleTypeDef *huart,
  												 uint8_t *pData,
  												uint16_t Size);
  ```

  - **IT - Interrupt** - 中断

  - 本接口表示使用中断方式接收一定数量的数据

  - 参数 **huart**：填写串口句柄的指针
  - 参数 **pData**：填写接收数据缓冲区
  - 参数 **Size**：填写要接收数据的数量
- #### 回调函数

  ##### 当所有Size个字节接收完成后调用

  ```cpp
  void HAL_UART_RxCpltCallback(UART_HandleTypedef *huart);
  ```

  - **Rx - Receive** - 接收
  - **Cplt - Complete** - 完成
  - **Callback -**  回调函数

  ##### 比如我们想通过中断方式接收五个字节的数组

  ```cpp
  uint8_t dataRcvd[5]; // 接收缓冲区

  void main(void){
  	HAl_UART_Receive_IT(&huart1,dataRcvd,5);
  	while(1){
  		//常规程序，比如闪灯
  	}
  }
  void HAL_UART_RxCpltCallback(...){ //回调函数
  	// 对数据进行处理
  	print(dataRcvd); //打印，伪代码
  }
  ```

  ![image](assets/image-20260822014325-0sc58ao.png)

  ##### 当获取五个字节的数据时，启用回调函数
- 至此，我们已经学会通过串口中断，单次接收固定数量的数据
- 但是，鉴于回调函数是一次性的，况且如何接收不定长的数据（源于调整闪灯次数的不确定性），我们还不清楚，我们需要对这个系统稍加更改。

---

#### 最终版的代码：

- ![image](assets/image-20260822015023-bpndtxc.png)

```cpp
/* Private variables ---------------------------------------------------------*/
UART_HandleTypeDef huart1;

/* USER CODE BEGIN PV */
static uint32_t blinkInterval = 1000;
static uint8_t dataRcvd;
/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_USART1_UART_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/

/* USER CODE BEGIN 0 */
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart){
	if(huart == &huart1){
		if(dataRcvd == '1')
		{
			blinkInterval = 1000;
		}else if(dataRcvd == '2'){
			blinkInterval = 300;
		}else if(dataRcvd == '3'){
			blinkInterval = 50;
		}
	}
	HAL_UART_Receive_IT(&huart1,&dataRcvd,1);
}
/* USER CODE END 0 */
```

---

#### 完整代码如下

```cpp
/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2026 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
UART_HandleTypeDef huart1;

/* USER CODE BEGIN PV */
static uint32_t blinkInterval = 1000;
static uint8_t dataRcvd;
/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_USART1_UART_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/

/* USER CODE BEGIN 0 */
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart){
	if(huart == &huart1){
		if(dataRcvd == '1')
		{
			blinkInterval = 1000;
		}else if(dataRcvd == '2'){
			blinkInterval = 300;
		}else if(dataRcvd == '3'){
			blinkInterval = 50;
		}
	}
	HAL_UART_Receive_IT(&huart1,&dataRcvd,1);
}
/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_USART1_UART_Init();
  /* USER CODE BEGIN 2 */

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
	HAL_UART_Receive_IT(&huart1,&dataRcvd,1);
	
  while (1)
  {
    HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
		
		HAL_Delay(blinkInterval);
		
		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
		
		HAL_Delay(blinkInterval);
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief USART1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_USART1_UART_Init(void)
{

  /* USER CODE BEGIN USART1_Init 0 */

  /* USER CODE END USART1_Init 0 */

  /* USER CODE BEGIN USART1_Init 1 */

  /* USER CODE END USART1_Init 1 */
  huart1.Instance = USART1;
  huart1.Init.BaudRate = 115200;
  huart1.Init.WordLength = UART_WORDLENGTH_8B;
  huart1.Init.StopBits = UART_STOPBITS_1;
  huart1.Init.Parity = UART_PARITY_NONE;
  huart1.Init.Mode = UART_MODE_TX_RX;
  huart1.Init.HwFlowCtl = UART_HWCONTROL_NONE;
  huart1.Init.OverSampling = UART_OVERSAMPLING_16;
  if (HAL_UART_Init(&huart1) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN USART1_Init 2 */

  /* USER CODE END USART1_Init 2 */

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};
/* USER CODE BEGIN MX_GPIO_Init_1 */
/* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOC_CLK_ENABLE();
  __HAL_RCC_GPIOA_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);

  /*Configure GPIO pin : PC13 */
  GPIO_InitStruct.Pin = GPIO_PIN_13;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_OD;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

/* USER CODE BEGIN MX_GPIO_Init_2 */
/* USER CODE END MX_GPIO_Init_2 */
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */

```

- 编译下载，打开串口调试助手，设置如下：
- ![image](assets/image-20260822021030-azv99dr.png)

---

# 定时器篇

> 所有在单片机内与时间有关的东西，我们都需要用到定时器。

- 定时器有以下几个模块：

  ![image](assets/image-20260822122100-l63ewxj.png)

  - 从模式控制器
  - 时基单元
  - 输入捕获
  - 输出比较
- **我们将在下面每章节介绍一个模块**

---

## 8.1 时基单元

> 定时器和时钟树有什么区别？
>
> ![image](assets/image-20260822112820-lymtblr.png)
>
> 假设定时器是一块手表，则手表内部的石英晶振就可以理解为时钟树
>
> ![image](assets/image-20260822121728-gtv9d2x.png)

---

### 组成：

![image](assets/image-20260822122210-2wpxqy2.png)

1. ##### 时钟来源

   ![image](assets/image-20260822122245-ujbvg4n.png)

   我们一般使用的是来自RCC的时钟树：

   ![image](assets/image-20260822122341-dofr889.png)
2. ##### 降频：

   时钟来源的频率一般会比较高，我们需要通过**预分频器(PSC)** 进行降频

   **如果把PSC数值设置为7：**

   **那么：**

   ![image](assets/image-20260822155353-vtyktj8.png)
3. ##### 计数器(CNT)：

   **cnt** 负责对脉冲进行计数

   其上方的自动重装寄存器 **ARR** 为定时周期

   $$
   CNT,ARR ∈ [0,65535]
   $$

   **计数方式**有三种：

   ![image](assets/image-20260822161444-7yye06b.png)

   - **上计数 counting - up**
   - **下计数 counting - down**
   - **中心对齐 center - align**
4. ##### 重复计数器 RCR:

   - ![image](assets/image-20260822161633-wvo9h63.png)

---

### 我们用手表作为例子来理解整个过程

##### 我们想要实现这样的目的：秒针每转五圈，发生响铃（update事件）

- 石英晶振作为时钟来源
- 传入到开关的频率为 32.768kHz
- 因此，PSC的值为32767，传入信号为1Hz，采取上计数，ARR设置为59
- 相应地，RCR设置为4
- ![image](assets/image-20260822162852-fqpp2y3.png)

---

## 8.2 时基单元（补充）

> 或许你已经发现了，这张图有很多没有讲明白的部分
>
> ![image](assets/image-20260822163305-kbgwtbs.png)
>
> 1. 为什么RCR使用的是虚线
> 2. 为什么三个寄存器后面**有阴影**
> 3. 为什么有三个斜向上的箭头
> 4. 为什么三个斜向箭头里面，两个使用的是实线，一个使用的是虚线
> 5. 为什么Update会有三个箭头反馈回来

- **STM32F1 系列一共有四种定时器**

  ![image](assets/image-20260822170940-pzcomat.png)
- ![image](assets/image-20260822171016-aab1rkl.png)
- 结合芯片手册，我们可以知道 **TIM1** 是高级定时器，剩下的三个定时器是通用定时器

### 问题一：

- 只有高级定时器才有 **RCR**

### 问题二~五：

- 寄存器的预加载机制：**一种缓冲机制**

  我们想向寄存器写值，这个值会先发送到影子寄存器里面，等到某事件发生时，影子寄存器会把值发送给活动寄存器，这个值才会生效
- ![image](assets/image-20260822171335-lmxtip6.png)

- ![image](assets/image-20260822171536-ncjbjco.png)
- #### 为什么使用这种模式？——因为安全

  - 如果我们向在定时器运行的过程中突然改变 **ARR**
  - 假设初始 **ARR=7，** 突然要改到 **3**，可能会出现**跑飞现象**

    ![image](assets/image-20260822171748-lbbcvvl.png)
  - 使用 **预加载模式** 后

    ![image](assets/image-20260822171818-53dfth4.png)
- 而 **PSC** 和 **RCR** 的实线斜向箭头代表它们的预加载是被强制使能的，关不掉
- **ARR** 则为虚线，可手动开关，通常需要手动使能。

---

## 8.3 自制延迟函数实验

> 经过上两节的学习，我们通过 **自制Delay函数**实验来验收一下成果

- 首先回顾一下 **LED** 闪灯的代码

```cpp
void main(){
	while(1){
		HAL_GPIO_WritePin(...,GPIO_PIN_RESET);
		HAL_Delay(100);
		HAL_GPIO_WritePin(...,GPIO_PIN_SET);
		HAL_Delay(100);
	}
}
```

- 我们使用了HAL的接口来提供延迟
- 但是，本次实验我们将会自己制作一个延迟函数

### 一、编程接口

```cpp
static void MyDelay(uint32_t Delay)
{
	uint32_t expireTime = MyGetTick() + Delay;
	while(MyGetTick() < expireTime){} // 等待延迟结束
}
```

- **expiretime - 延迟结束的时间**
- **mygettick - 当前时间**
- **Delay - 要延迟的时间**

```cpp
static uint32_t MyGetTick(void);
```

- 作用：获取单片机的当前时间
- 返回值：单片机的当前时间（ms）

---

### 二、CubeMX（1）

- **创建 New project**

  1. **Serial Wire**
  2. **起名 ：MyDelay**
  3. **选择 MDK-ARM - Generate code**

### 三、Keil（1）

- ##### 打开 main.c

  - 在 **PFP** 区域声明函数：

    ```cpp
    /* Private function prototypes -----------------------------------------------*/
    void SystemClock_Config(void);
    static void MX_GPIO_Init(void);
    /* USER CODE BEGIN PFP */
    static void MyDelay(uint32_t Delay);
    static uint32_t MyGetTick(void);
    /* USER CODE END PFP */
    ```
  - 在 **user code 0** 区域编写函数

    ```cpp
    /* Private user code ---------------------------------------------------------*/
    /* USER CODE BEGIN 0 */
    static void MyDelay(uint32_t Delay){
    	uint32_t expireTime = MyGetTick() + Delay;
    	while(expireTime > MyGetTick());
    }
    /* USER CODE END 0 */
    ```
  - 接下来，编写 **MyGetTick** 函数

    - **static** - 将变量改为仅能内部使用
    - **volatile** - 禁用编译器对变量的优化
    - **currentMiliSeconds** - 当前的毫秒

    ```cpp
    static volatile uint32_t currentMiliSeconds = 0;

    static uint32_t MyGetTick(void)
    {
    	return currentMiliSeconds;
    }
    ```
  - 我们把这段代码在 **keil** 中实现

    ```cpp
    /* Private variables ---------------------------------------------------------*/

    /* USER CODE BEGIN PV */
    static volatile uint32_t currentMiliSeconds = 0;//单片机的当前时间
    /* USER CODE END PV */

    ```

    ```cpp
    /* Private user code ---------------------------------------------------------*/
    /* USER CODE BEGIN 0 */
    static void MyDelay(uint32_t Delay){
    	uint32_t expireTime = MyGetTick() + Delay;
    	while(expireTime > MyGetTick());
    }
    static uint32_t MyGetTick(void){
    	return currentMiliSeconds;
    }

    /* USER CODE END 0 */
    ```

    - 完成后进行编译，然后回到 **CubeMX**

---

### 四、CubeMX（2）

> 对于 **CurrentMiliSeconds** ，我们希望它的变化遵循这么一个规律
>
> ![image](assets/image-20260823003443-xausj7u.png)

- 在 **CubeMX** 中，找到 **Timers - TIM1**

  发现右边区域有一些参数需要配置

  - ![image](assets/image-20260823005306-5p9tgss.png)
  - 仅需用到的配置**有两个**：

    - 第一个：**Clock Source -**  选择时基单元时钟的来源

      - ![image](assets/image-20260823005513-eyykum5.png)
    - 我们选择 **Clock Source - Internal Clock**

      - 下方的 **Parameter Settings** 有时基单元的设置
      - 按照下图进行设置，达到每 **ms** 一次 **update**

        ![image](assets/image-20260823012221-e1r0ix5.png)
      - **PSC** 设置为 **7**
      - **Counter Mode** 设置为 **Up**
      - **Counter period** 设置为 **999**
      - **Internal Clock Division**（设置$t_{DTS}$的分频系数） 设置为 **No Division**
      - **Repetition Counter（RCR）** 设置为 **0**

        $t_{DTS}$跟**输入滤波**和**死区时间**有关
      - **auto-reload preload（ARR）** 设置为 **Enable（安全起见）**

        ![image](assets/image-20260823014547-bod6mgm.png)
    - **第二个：设置update中断**

      如下图所示，我们可以利用 **update** 时间来引发 **update** 中断

      - 由于 **update** 被设置为 1ms 发生一次，那么 **update中断** 也将会 1ms 发生一次，回调函数内，可以使`currentMiliseconds++;`
      - ![image](assets/image-20260823015348-2iphxnv.png)

    - 在 **NVIC Settings** 中，使能这个中断

      ![image](assets/image-20260823015516-l1ok94u.png)
- 最后，**Generate Code** 即可

---

### 五、Keil（2）

1. 编程接口：以中断方式启动时基单元

   ```cpp
   HAL_StatusTypeDef HAL_TIM_Base_Start_IT(TIM_HandleTypeDef *htim);
   ```

   - **TIM_Base** - 时基单元
   - 唯一参数 **htim** - 填写定时器句柄的指针

   作用机理如下：

   ![image](assets/image-20260823020126-j4p6nwg.png)
2. 回调函数

   ```cpp
   void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim)
   {
   	if(htim == &htim1){ //定时器句柄判断
   		currentMiliSeconds++；//时间自增
   	}
   }
   ```

   ![image](assets/image-20260823020439-scodtqv.png)

3. **Keil 实现**

   - 在下面文件中找到对应的回调函数：
   - ![image](assets/image-20260823021506-kcywzsz.png)
   - 复制，然后在 **main.c** 文件中编写**回调函数**：

     ```cpp
     /* USER CODE BEGIN 0 */
     static void MyDelay(uint32_t Delay){
     	uint32_t expireTime = MyGetTick() + Delay;
     	while(expireTime > MyGetTick());
     }
     static uint32_t MyGetTick(void){
     	return currentMiliSeconds;
     }
     void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim){
     	if(htim == &htim1){
     		currentMiliSeconds++;
     	}
     }

     /* USER CODE END 0 */

     ```
4. **为了验证效果，我们要用这个延迟函数设置一个闪灯程序**

---

### 六、闪灯程序再实现

- 打开**CubeMX，PC13**引脚设置参考闪灯程序，与前面一致

  ![image](assets/image-20260823022048-grs2640.png)
- 重新 **Generate Code**

### 七、Keil（3）

- 接下来编写 **main** 方法
- 找到 **while 循环**
- ```cpp
    /* USER CODE END 2 */

    /* Infinite loop */
    /* USER CODE BEGIN WHILE */
  	HAL_TIM_Base_Start_IT(&htim1);
  	
    while (1)
    {
  		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
  		MyDelay(100);
  		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
  		MyDelay(100);
      /* USER CODE END WHILE */

      /* USER CODE BEGIN 3 */
    }
    /* USER CODE END 3 */
  }
  ```
- 下载运行代码，若 **LED** 正常闪烁则成功

---

### 八、完整代码

```cpp
/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2026 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
TIM_HandleTypeDef htim1;

/* USER CODE BEGIN PV */
static volatile uint32_t currentMiliSeconds = 0;
/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_TIM1_Init(void);
/* USER CODE BEGIN PFP */
static void MyDelay(uint32_t Delay);
static uint32_t MyGetTick(void);
/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */
static void MyDelay(uint32_t Delay){
	uint32_t expireTime = MyGetTick() + Delay;
	while(expireTime > MyGetTick());
}
static uint32_t MyGetTick(void){
	return currentMiliSeconds;
}
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim){
	if(htim == &htim1){
		currentMiliSeconds++;
	}
}

/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_TIM1_Init();
  /* USER CODE BEGIN 2 */

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
	HAL_TIM_Base_Start_IT(&htim1);
	
  while (1)
  {
		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
		MyDelay(100);
		HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
		MyDelay(100);
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief TIM1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_TIM1_Init(void)
{

  /* USER CODE BEGIN TIM1_Init 0 */

  /* USER CODE END TIM1_Init 0 */

  TIM_ClockConfigTypeDef sClockSourceConfig = {0};
  TIM_MasterConfigTypeDef sMasterConfig = {0};

  /* USER CODE BEGIN TIM1_Init 1 */

  /* USER CODE END TIM1_Init 1 */
  htim1.Instance = TIM1;
  htim1.Init.Prescaler = 7;
  htim1.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim1.Init.Period = 999;
  htim1.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
  htim1.Init.RepetitionCounter = 0;
  htim1.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
  if (HAL_TIM_Base_Init(&htim1) != HAL_OK)
  {
    Error_Handler();
  }
  sClockSourceConfig.ClockSource = TIM_CLOCKSOURCE_INTERNAL;
  if (HAL_TIM_ConfigClockSource(&htim1, &sClockSourceConfig) != HAL_OK)
  {
    Error_Handler();
  }
  sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
  sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
  if (HAL_TIMEx_MasterConfigSynchronization(&htim1, &sMasterConfig) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN TIM1_Init 2 */

  /* USER CODE END TIM1_Init 2 */

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};
/* USER CODE BEGIN MX_GPIO_Init_1 */
/* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOC_CLK_ENABLE();
  __HAL_RCC_GPIOA_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);

  /*Configure GPIO pin : PC13 */
  GPIO_InitStruct.Pin = GPIO_PIN_13;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_OD;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

/* USER CODE BEGIN MX_GPIO_Init_2 */
/* USER CODE END MX_GPIO_Init_2 */
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */

```

---

## 8.4 输出比较

- **输出精确定时的信号**

> ![image](assets/image-20260823123228-c99h243.png)
>
> - 定时器内部的下方有四个通道
> - 定时器产生的精确定时的信号会通过输出比较来输出数据
>
> ![image](assets/image-20260823123710-072ywgg.png)

- #### 举一个例子解释：使用定时器产生PWM信号

  - **PWM ：Pulse - Width Modulation** 脉冲宽度调制信号
  - ![image](assets/image-20260823135003-goor0b5.png)
  - 其特点为周期恒定，占空比可调，用占空比调节信号大小
  - 信号强度越强，占空比越大，强度越小，占空比越小
  - ![image](assets/image-20260823135021-qt3uyhw.png)
- #### 输出比较的工作原理：

  ![image](assets/image-20260823141304-hs0347i.png)

  - 由于每一个通道都有一个 **CCR** 寄存器

    **CCR - Capture / Compare Register - 捕获 / 比较寄存器**

    该参数决定了高电压所占的时间
  - 假设 **CCR1 = 4，占空比50%**

    ![image](assets/image-20260823141539-khm8a1w.png)
  - 假设 **CCR1 = 7，占空比80%**

    ![image](assets/image-20260823141616-3zlndej.png)

  - ![image](assets/image-20260823141758-tjglw3g.png)
  - 互补输出只有高级定时器才有
- 为了分析方便，我们定义**三个节点**

  - ![image](assets/image-20260823141947-usbg8y6.png)
  - 在节点一，将 **CCR** 和 **CNT** 进行比较

    - 比较形式有 **8** 种

      - 其中，我们最常使用的是 **PWM1**，其次是 **PWM2**
      - 另外六种我们基本上用不到

      ![image](assets/image-20260823142227-6ssdzj8.png)
  - 把信号分为两路，上边的是正常输出，下面的经过反相器，为互补输出

    ![image](assets/image-20260823175120-t2q3uao.png)

    ![image](assets/image-20260823175234-46g8l2g.png)
  - 关于**极性选择**

    - **Positive -**  正极性，信号原样输出

      - 上下两路信号正常来说，都取正极性

      ![image](assets/image-20260823175404-imipb21.png)
    - **Negative -**  负极性，信号取反输出

      如果上面正极性，下面负极性，则下方有两个反相器，负负得正，信号波形一致

      ![image](assets/image-20260823175617-hu7kyc9.png)

---

## 8.5 呼吸灯实验

> **呼吸灯实验**就是通过控制LED灯的亮度，让它像人呼吸一样，由暗到亮再慢慢变暗，循环往复。这背后其实是用到了**PWM（脉冲宽度调制）** 技术。
>
> 你可以把**PWM**想象成一个快速开关的“水龙头”。虽然水龙头只有开和关两个状态，但如果它开关得足够快，我们看到的就不是闪烁，而是水流的大小（即亮度）。

### 一、Cubemx（1）

- 创建 **New project**

  - 点击 **Sys - Debug - Serial Wire**
- 对于单片机，存在 **4** 个定时器

  在 **Timers** 中，我们选择 **TIM1**

  - **Clock Source** 选择 **Internal Clock（from RCC）**
  - 找到下面的**参数**：

    ![image](assets/image-20260823223607-3x0aa14.png)

    ---

    - **PSC** 设置为 7
    - **Counter Mode** 设置为 **Up（上计数）**
    - **Counter Period（ARR）** 设置为 **999**
    - **RCR** 设置为 **0**
    - **auto-reload preload（ARR预加载）** 设置为 **Enable**
  - 我们使用定时器的 **通道1** 来控制PWM

    ![image](assets/image-20260823223718-mohuhn0.png)

    ![image](assets/image-20260823223625-gdj2abq.png)
  - 需要了解的是，**Channel1** 内有许多选项：

    ![image](assets/image-20260823223840-tscn4c5.png)

    ![image](assets/image-20260823223854-s3ir2v6.png)
- 设置完成后，**CubeMX** 已经自动为我们分配好了串口

  - 接着，如下方原理图，连接电路：

  ![image](assets/image-20260823223955-zej6894.png)
- 接着，我们详细地介绍一下下方的参数：

  ![image](assets/image-20260823224150-bde8cbb.png)

  - **Counter Settings -**  时基单元（已设置）
  - **Trigger Output（TRGO）** 从模式控制器的输出（暂时不用）
  - **Break And Dead Time manager - BRK** 刹车（暂时不用）
  - **Break And Dead Time manager - Output** 死区时间 （暂时不用）
  - **PWM Generation Channel 1 and 1N**

    - **Mode（选择模式）- 选择**

      -  **-PWM mode 1 - PWM1**
      -  **-PWM mode 2 - PWM2**
    - **Pulse（16 bits value）（占空比）- 设置为0**

    - **Output compare preload（设置CCR预加载）- 设置为 Enable**
    - **CH & CHN Polarity（极性）- 设置为High**
- 接着，打开 **Project Manager** 选项卡，选择**MDK-ARM，然后Generate code**

---

### 二、Keil

#### 编程接口：

1. ```cpp
   HAL_StatusTypeDef HAL_TIM_PWM_Start(TIM_HandleTypeDef *htim,uint32_t Channel))
   ```

   - 作用：启动 **PWM** 的正常输出
2. ```cpp
   HAL_StatusTypeDef HAL_TIMEx_PWMN_Start(TIM_HandleTypeDef *htim,uint32_t Channel))
   ```

   - 作用：启动 **PWM** 的互补输出
   - 参数1：**htim**  - 填写定时器的句柄
   - 参数2：**Channel** - 填写通道编号

   ![image](assets/image-20260823231109-iejy2u6.png)
3. 组编程接口

   - `__HAL_TIM_GET_PRESCALER(__HANDLE__) // 读PSC`
   - `__HAL_TIM_SET_PRESCALER(__HANDLE__,__VAL__) //写PSC`
   - `__HAL_TIM_GET_COUNTER(__HANDLE__) //读CNT`
   - `__HAL_TIM_SET_COUNTER(__HANDLE__,__VAL__) //写CNT`
   - `__HAL_TIM_GET_AUTHORLOAD(__HANDLE__) //读ARR`
   - `__HAL_TIM_SET_AUTORELOAD(__HANDLE__,__VAL__) //写ARR`
   - ```cpp
     // 读取捕获/比较寄存器（CCR）当前值
     __HAL_TIM_GET_COMPARE(__HANDLE__, __CHANNEL__);

     // 写入（设置）捕获/比较寄存器（CCR）值
     __HAL_TIM_SET_COMPARE(__HANDLE__, __CHANNEL__, __VAL__);
     ```
   - ### 参数填写示例

     |参数|常见取值|说明|
     | ------| -----------------------| --------------------------------------|
     |`__HANDLE__`|`&htim2`​、`&htim3`等|在`main.c`​或`tim.c`中由 CubeMX 生成的定时器句柄|
     |`__CHANNEL__`|`TIM_CHANNEL_1`​\~`TIM_CHANNEL_4`|对应定时器的 PWM 输出通道|
     |`__VAL__`|`0`​\~`htim2.Init.Period`（即 ARR）|值越大，PWM 占空比越高，LED 越亮|

     ---
4. 呼吸变化公式：$duty$为占空比

   $$
   duty= 0.5sin(2\pi t)+0.5
   $$

   $$
   duty=\dfrac{T_{High}}{T}=\dfrac{CCR}{ARR+1}
   $$

   可以得到：

   $$
   ccr = duty*(arr+1)
   $$

   ‍

   ![image](assets/image-20260823231927-lxhln1o.png)
5. 实现编程格式预览：

   ```cpp
   #include "math.h"
   void main(){
   	HAL_TIM_PWM_Start(&htim1,TIM_CHANNEL_1);//启动PWM的正常输出
   	HAL_TIMEx_PWMN_Start(&htim1,TIM_CHANNEL_1);//启动PWM的互补输出
   	while(1){ //修改PWM占空比
   		float t = HAL_GetTick()*0.001; // 获取当前时间
   		float duty = 0.5 * sin(2*3.14*t) + 0.5; // 计算占空比
   		uint16_t arr = __HAL_TIM_GET_AUTORELOAD(&htim1); // 获取ARR寄存器的值
   		uint16_t ccr = duty * (arr+1)；// 计算CCR寄存器的值
   		__HAL_TIM_SET_COMPARE(&htim1,TIM_CHANNEL_1,ccr);//将计算结果写入ccr
   	}
   }
   ```

6. **Keil** 完整代码：

   ```cpp
   /* USER CODE BEGIN Header */
   /**
     ******************************************************************************
     * @file           : main.c
     * @brief          : Main program body
     ******************************************************************************
     * @attention
     *
     * Copyright (c) 2026 STMicroelectronics.
     * All rights reserved.
     *
     * This software is licensed under terms that can be found in the LICENSE file
     * in the root directory of this software component.
     * If no LICENSE file comes with this software, it is provided AS-IS.
     *
     ******************************************************************************
     */
   /* USER CODE END Header */
   /* Includes ------------------------------------------------------------------*/
   #include "main.h"
   /* Private includes ----------------------------------------------------------*/
   /* USER CODE BEGIN Includes */
   #include "math.h"
   /* USER CODE END Includes */

   /* Private typedef -----------------------------------------------------------*/
   /* USER CODE BEGIN PTD */

   /* USER CODE END PTD */

   /* Private define ------------------------------------------------------------*/
   /* USER CODE BEGIN PD */

   /* USER CODE END PD */

   /* Private macro -------------------------------------------------------------*/
   /* USER CODE BEGIN PM */

   /* USER CODE END PM */

   /* Private variables ---------------------------------------------------------*/
   TIM_HandleTypeDef htim1;

   /* USER CODE BEGIN PV */

   /* USER CODE END PV */

   /* Private function prototypes -----------------------------------------------*/
   void SystemClock_Config(void);
   static void MX_GPIO_Init(void);
   static void MX_TIM1_Init(void);
   /* USER CODE BEGIN PFP */

   /* USER CODE END PFP */

   /* Private user code ---------------------------------------------------------*/
   /* USER CODE BEGIN 0 */

   /* USER CODE END 0 */

   /**
     * @brief  The application entry point.
     * @retval int
     */
   int main(void)
   {

     /* USER CODE BEGIN 1 */

     /* USER CODE END 1 */

     /* MCU Configuration--------------------------------------------------------*/

     /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
     HAL_Init();

     /* USER CODE BEGIN Init */

     /* USER CODE END Init */

     /* Configure the system clock */
     SystemClock_Config();

     /* USER CODE BEGIN SysInit */

     /* USER CODE END SysInit */

     /* Initialize all configured peripherals */
     MX_GPIO_Init();
     MX_TIM1_Init();
     /* USER CODE BEGIN 2 */
   	HAL_TIM_PWM_Start(&htim1,TIM_CHANNEL_1);
   	
   	HAL_TIMEx_PWMN_Start(&htim1,TIM_CHANNEL_1);
     /* USER CODE END 2 */

     /* Infinite loop */
     /* USER CODE BEGIN WHILE */
     while (1)
     {
   		float t = HAL_GetTick()*0.001;
   		float duty = 0.5*sin(2*3.14*t) + 0.5;
   		uint16_t arr = __HAL_TIM_GET_AUTORELOAD(&htim1);
   		uint16_t ccr = duty * (arr+1);
   		
   		__HAL_TIM_SET_COMPARE(&htim1,TIM_CHANNEL_1,ccr);
       /* USER CODE END WHILE */

       /* USER CODE BEGIN 3 */
     }
     /* USER CODE END 3 */
   }

   /**
     * @brief System Clock Configuration
     * @retval None
     */
   void SystemClock_Config(void)
   {
     RCC_OscInitTypeDef RCC_OscInitStruct = {0};
     RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

     /** Initializes the RCC Oscillators according to the specified parameters
     * in the RCC_OscInitTypeDef structure.
     */
     RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
     RCC_OscInitStruct.HSIState = RCC_HSI_ON;
     RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
     RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
     if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
     {
       Error_Handler();
     }

     /** Initializes the CPU, AHB and APB buses clocks
     */
     RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                                 |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
     RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
     RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
     RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
     RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

     if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
     {
       Error_Handler();
     }
   }

   /**
     * @brief TIM1 Initialization Function
     * @param None
     * @retval None
     */
   static void MX_TIM1_Init(void)
   {

     /* USER CODE BEGIN TIM1_Init 0 */

     /* USER CODE END TIM1_Init 0 */

     TIM_ClockConfigTypeDef sClockSourceConfig = {0};
     TIM_MasterConfigTypeDef sMasterConfig = {0};
     TIM_OC_InitTypeDef sConfigOC = {0};
     TIM_BreakDeadTimeConfigTypeDef sBreakDeadTimeConfig = {0};

     /* USER CODE BEGIN TIM1_Init 1 */

     /* USER CODE END TIM1_Init 1 */
     htim1.Instance = TIM1;
     htim1.Init.Prescaler = 7;
     htim1.Init.CounterMode = TIM_COUNTERMODE_UP;
     htim1.Init.Period = 999;
     htim1.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
     htim1.Init.RepetitionCounter = 0;
     htim1.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
     if (HAL_TIM_Base_Init(&htim1) != HAL_OK)
     {
       Error_Handler();
     }
     sClockSourceConfig.ClockSource = TIM_CLOCKSOURCE_INTERNAL;
     if (HAL_TIM_ConfigClockSource(&htim1, &sClockSourceConfig) != HAL_OK)
     {
       Error_Handler();
     }
     if (HAL_TIM_PWM_Init(&htim1) != HAL_OK)
     {
       Error_Handler();
     }
     sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
     sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
     if (HAL_TIMEx_MasterConfigSynchronization(&htim1, &sMasterConfig) != HAL_OK)
     {
       Error_Handler();
     }
     sConfigOC.OCMode = TIM_OCMODE_PWM1;
     sConfigOC.Pulse = 0;
     sConfigOC.OCPolarity = TIM_OCPOLARITY_HIGH;
     sConfigOC.OCNPolarity = TIM_OCNPOLARITY_HIGH;
     sConfigOC.OCFastMode = TIM_OCFAST_DISABLE;
     sConfigOC.OCIdleState = TIM_OCIDLESTATE_RESET;
     sConfigOC.OCNIdleState = TIM_OCNIDLESTATE_RESET;
     if (HAL_TIM_PWM_ConfigChannel(&htim1, &sConfigOC, TIM_CHANNEL_1) != HAL_OK)
     {
       Error_Handler();
     }
     sBreakDeadTimeConfig.OffStateRunMode = TIM_OSSR_DISABLE;
     sBreakDeadTimeConfig.OffStateIDLEMode = TIM_OSSI_DISABLE;
     sBreakDeadTimeConfig.LockLevel = TIM_LOCKLEVEL_OFF;
     sBreakDeadTimeConfig.DeadTime = 0;
     sBreakDeadTimeConfig.BreakState = TIM_BREAK_DISABLE;
     sBreakDeadTimeConfig.BreakPolarity = TIM_BREAKPOLARITY_HIGH;
     sBreakDeadTimeConfig.AutomaticOutput = TIM_AUTOMATICOUTPUT_DISABLE;
     if (HAL_TIMEx_ConfigBreakDeadTime(&htim1, &sBreakDeadTimeConfig) != HAL_OK)
     {
       Error_Handler();
     }
     /* USER CODE BEGIN TIM1_Init 2 */

     /* USER CODE END TIM1_Init 2 */
     HAL_TIM_MspPostInit(&htim1);

   }

   /**
     * @brief GPIO Initialization Function
     * @param None
     * @retval None
     */
   static void MX_GPIO_Init(void)
   {
   /* USER CODE BEGIN MX_GPIO_Init_1 */
   /* USER CODE END MX_GPIO_Init_1 */

     /* GPIO Ports Clock Enable */
     __HAL_RCC_GPIOA_CLK_ENABLE();

   /* USER CODE BEGIN MX_GPIO_Init_2 */
   /* USER CODE END MX_GPIO_Init_2 */
   }

   /* USER CODE BEGIN 4 */

   /* USER CODE END 4 */

   /**
     * @brief  This function is executed in case of error occurrence.
     * @retval None
     */
   void Error_Handler(void)
   {
     /* USER CODE BEGIN Error_Handler_Debug */
     /* User can add his own implementation to report the HAL error return state */
     __disable_irq();
     while (1)
     {
     }
     /* USER CODE END Error_Handler_Debug */
   }

   #ifdef  USE_FULL_ASSERT
   /**
     * @brief  Reports the name of the source file and the source line number
     *         where the assert_param error has occurred.
     * @param  file: pointer to the source file name
     * @param  line: assert_param error line source number
     * @retval None
     */
   void assert_failed(uint8_t *file, uint32_t line)
   {
     /* USER CODE BEGIN 6 */
     /* User can add his own implementation to report the file name and line number,
        ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
     /* USER CODE END 6 */
   }
   #endif /* USE_FULL_ASSERT */

   ```

---

- 编译运行后，实现呼吸灯闪烁（交替点亮）

---

## 8.6 输入捕获

> 对于外部输入的信号，我们通过输入捕获测量信号的时间参数
>
> ![image](assets/image-20260824002239-v1bqd5n.png)

---

- 当定时器开始运行后，外部开始输入信号

  假设在4处获取上升沿，7处获取下降沿，**CCR1** 和 **CCR2** 会分别记录这两次信号，并计算脉宽
- $$
  脉宽 = (CCR2-CCR1)*分辨率
  $$

  ---
- ![image](assets/image-20260824002756-wux16ge.png)

  ---

- 学习了从模式控制器之后，我们还可通过输入捕获来测量PWM的周期和占空比，甚至还可以解析红外遥控器发送来的数据，我们在后面的章节会学习
- 我们不妨放大这一部分：

  ![image](assets/image-20260824003352-mrjr74m.png)

- 了解这一张图，基本就可以明白输入捕获的原理了：

  ![image](assets/image-20260824003429-pt884d3.png)

  ---

  简化掉霍尔传感器，取**通道1**后：

  ![image](assets/image-20260824003604-itc55yu.png)

---

- #### 输入捕获的四个阶段：

  1. 输入滤波：滤过原始信号的“毛刺”

     ![image](assets/image-20260824004323-n98s72x.png)

     ---
  2. 边沿检测：检测上升/下降沿，并产生脉冲（**TIxFPy**）

     ![image](assets/image-20260824004433-kfelkto.png)

     ---
  3. 信号选择（三种）：

     - **TRC**(源于从模式控制器的信号) - 用不到不考虑

       - **直接、间接**
       - ![image](assets/image-20260824004728-e42dpd3.png)![image](assets/image-20260824004742-ovfs4b2.png)

         ‍

         ![image](assets/image-20260824004918-rlv5mt8.png)

         ![image](assets/image-20260824004929-5n4reb0.png)
  4. 分频：

     ![image](assets/image-20260824005031-fala3ow.png)

     - 分频后，触发**CCR**事件，**CNT**的值被拍照保存到**CCRx**，随后我们便可以读取**CCRx**的值
     - ![image](assets/image-20260824005148-yobbnxx.png)

---

## 8.7 超声波测距实验

> ![image](assets/image-20260824012531-46eg1ws.png)
>
> 使用这个传感器，探测前方是否有障碍物，如果有，板载LED点亮，如果没有则熄灭

---

### 一、元件介绍：超声波传感器

- ![image](assets/image-20260824012726-ddn5eug.png)

  - **Vcc** - 接电源+
  - **Gnd** - 接电源-
  - **Trig** - （Trigger 触发），用来启动测量
  - **Echo** - （Echo 回声）
- 所谓超声波，就是频率高于人耳听觉范围的声音

  ![image](assets/image-20260824114129-weru03s.png)
- ![image](assets/image-20260824114154-pnqglil.png)

- #### 如何使用？

  1. 向 **Trig** 引脚施加一个大于 **10us** 的脉冲，左边的眼睛向外发送超声波（频率40kHz，发送8个周期，持续0.2ms左右），声波发送完成之后，**Echo** 会出现一个上升沿，声波返回来之后，超声波接收完成，**Echo** 便产生下降沿脉冲

     ![image](assets/image-20260824173947-ikznu6g.png)

     - $$
       距离 = 声速(340m/s)*传播时间÷2
       $$

       这里，传播时间等于脉冲宽度
  2. ![image](assets/image-20260824174813-piv91ed.png)

---

### 二、CubeMX（1）

1. 创建 **New project**

   - 选择 **System Core - Sys - Debug**

     - 选择 **Serial Wire**
2. 设置 **PA0** 为 **GPIO_Output**，以连接Trig

   - 初始电压 **Low**
   - 模式 **Output Push Pull**
   - 最大输出速度 **Low**
3. 选择 **Timers - TIM1**

   - **Clock Source** ：选择 **Internal**
   - **Channel1 ：Input Capture direct mode - 输入捕获直接**
   - **Channel2 ：Input Capture indirect mode - 输入捕获间接**
   - 下方参数设置：

     ![image](assets/image-20260825154020-0294jus.png)

     - **Polarity Selection**：选择边沿类型：通道1选择上升沿 **（Rising Edge）** ，通道2选择下降沿 **（Falling Edge）**
     - **IC Selection：** 信号来源

       - 通道一 **Direct**

       - 通道二 **Indirect**
     - **Prescaler Division Ratio**：选择分频系数：均为 **No division**
     - **Input Fliter：输入滤波器参数，暂时用不到，不设置**
4. 将 **PC13** 引脚设置为 **GPIO_Output**

   - 初始电压设置为 **High**
   - 模式为 **Output open drain**
   - 最大输出速度 **Low**

5. ![image](assets/image-20260825160235-l48xrbe.png)

   - 按照上述接线器接线

---

### 三、理论依据

- ![image](assets/image-20260825160420-sp7re09.png)
- 遇到上升沿和下降沿，便把 **CNT** 的值保存在 **CCR1** 和 **CCR2** 上面
- #### 分辨率计算（测量精度）：

  ![image](assets/image-20260825160629-5oql1pq.png)

  - 为了使定时周期大于 **Echo** 的最大脉宽（测量距离足够大），所以应该保证周期大于最大脉宽

  ![image](assets/image-20260825160855-58o42iu.png)
- **随后如下设置时基单元：**

- ![image](assets/image-20260825160923-n5svjm7.png)
- ![image](assets/image-20260825160934-ash8jpl.png)

---

### 四、Keil

1. 让 **CNT** 值归零：

   ![image](assets/image-20260825223353-az5829x.png)

   - 调用`__HAL_TIM_SET_COUNTER(&htim1,0);`
   - 代码写在 **keil 内的 while 循环内部**
2. 清除 **CCR1** 和 **CCR2** 的标志位

   - `__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC1);`
   - `__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC2);`
3. 启动**定时器**

   - 有两个**编程接口：**

     ```cpp
     HAL_StatusTypeDef HAL_TIM_IC_Start(TIM_HandleTypeDef *htim,uint32_t Channel)
     ```

     - 作用：启动输入捕获

     ```cpp
     HAL_StatusTypeDef HAL_TIM_IC_Stop(TIM_HandleTypeDef *htim,uint32_t Channel)
     ```

     - 作用：停止输入捕获
     - 参数：**htim -**  填写定时器句柄的指针
     - 参数：**Channel -**  填写通道编号  **- TIM_CHANNEL_1~TIM_CHANNEL_4**

   - #### 启动输入捕获：

     ```cpp
     HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_1);
     HAL_TIM_IC_Start(&htim2,TIM_CHANNEL_2);
     ```
4. 向 **Trig** 引脚发送脉冲

   ![image](assets/image-20260825230259-h2nc4r1.png)

   - **1ms** 过长，可以如下更改

     ![image](assets/image-20260825230428-to5mqv1.png)

   ```cpp
   HAL_GPIO_WritePin(GPIOA,GPIO_PIN_0,GPIO_PIN_SET);
   for(uint32_t i=0;i<10;i++);
   HAL_GPIO_WritePin(GPIOA,GPIO_PIN_0,GPIO_PIN_RESET);
   ```
5. 等待测量结束

   ![image](assets/image-20260825233347-6ktp5qn.png)

   - **编程接口：**

   - ```cpp
     __HAL_TIM_GET_FLAG(__HANDLE__,__FLAG__) 
     ```

     作用：查询标志位的值

     返回值 **（uint32_t）** : **0 - 标志位等于0，非0 - 标志位等于1**
   - ```cpp
     uint32_t cc1Flag = __HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC1);
     uint32_t cc2Flag = __HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC2);
     ```
   - ![image](assets/image-20260825234003-5to0zh1.png)
6. 关闭定时器：关闭输入捕获的通道**1&2**

   ```cpp
   HAL_StatusTypeDef HAL_TIM_IC_Stop(TIM_HandleTypeDef *htim,uimt32_t Channel)
   ```

   - ![image](assets/image-20260825234144-v0opdvf.png)

7. 计算结果

   $$
   脉宽 = (CCR2-CCR1)* 分辨率
   $$

   ```cpp
   //读取CCR1&CCR2的值
   uint16_t ccr1 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_1);
   uint16_t ccr2 = __HAL_TIM_GET_COMPARE(&htim2,TIM_CHANNEL_2);
   ```

   - 定时器的分辨率为：1μs = 1e-6秒
   - ![image](assets/image-20260825234552-6jt6wxq.png)
8. #### main方法代码

   ```cpp
     /* Infinite loop */
     /* USER CODE BEGIN WHILE */
     while (1)
     {
   		// 1.让计数器CNT归零
   		__HAL_TIM_SET_COUNTER(&htim1,0);
   		// 2.清除CC1\CC2标志位
   		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC1);
   		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC2);
   		// 3.启动输入捕获
   		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_1);
   		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_2);
   		// 4.向Trig发送脉冲
   		HAL_GPIO_WritePin(GPIOA,GPIO_PIN_0,GPIO_PIN_SET);
   		for(uint32_t i=0;i<10;i++);
   		HAL_GPIO_WritePin(GPIOA,GPIO_PIN_0,GPIO_PIN_RESET);
   		
   		// 5.等待测量结束
   		uint8_t success = 0;
   		uint32_t expireTime = HAL_GetTick() + 50;
   		while(expireTime > HAL_GetTick()){
   			uint32_t cc1Flag = __HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC1);
   			uint32_t cc2Flag = __HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC2);
   			if(cc1Flag && cc2Flag){
   				success = 1;
   				break;
   			}
   		}
   		// 6.关闭定时器
   		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_1);
   		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_2);
   		
   		// 7.计算结果
   		if(success == 1){
   			uint16_t ccr1 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_1);
   			uint16_t ccr2 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_2);
   			
   			float pulseWidth = (ccr2 - ccr1) * 1e-6f;
   			float distance = (340.0f * pulseWidth)/2.0f;
   			
   			if(distance < 0.2)
   			{
   				HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
   				HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_SET);
   			}else{
   				HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
   				HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_RESET);
   			}
   		}
       /* USER CODE END WHILE */

   ```

---

##### 五、完整代码

```cpp
/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2026 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
TIM_HandleTypeDef htim1;

/* USER CODE BEGIN PV */

/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_TIM1_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */

/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_TIM1_Init();
  /* USER CODE BEGIN 2 */

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
		// 1.让计数器CNT归零
		__HAL_TIM_SET_COUNTER(&htim1,0);
		// 2.清除CC1\CC2标志位
		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC1);
		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC2);
		// 3.启动输入捕获
		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_1);
		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_2);
		// 4.
		HAL_GPIO_WritePin(GPIOA,GPIO_PIN_0,GPIO_PIN_SET);
		for(uint32_t i=0;i<10;i++);
		HAL_GPIO_WritePin(GPIOA,GPIO_PIN_0,GPIO_PIN_RESET);
		
		// 5.等待测量结束
		uint8_t success = 0;
		uint32_t expireTime = HAL_GetTick() + 50;
		while(expireTime > HAL_GetTick()){
			uint32_t cc1Flag = __HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC1);
			uint32_t cc2Flag = __HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC2);
			if(cc1Flag && cc2Flag){
				success = 1;
				break;
			}
		}
		// 6.
		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_1);
		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_2);
		
		// 7.计算结果
		if(success == 1){
			uint16_t ccr1 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_1);
			uint16_t ccr2 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_2);
			
			float pulseWidth = (ccr2 - ccr1) * 1e-6f;
			float distance = (340.0f * pulseWidth)/2.0f;
			
			if(distance < 0.2)
			{
				HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_RESET);
				HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_SET);
			}else{
				HAL_GPIO_WritePin(GPIOC,GPIO_PIN_13,GPIO_PIN_SET);
				HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_RESET);
			}
		}
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief TIM1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_TIM1_Init(void)
{

  /* USER CODE BEGIN TIM1_Init 0 */

  /* USER CODE END TIM1_Init 0 */

  TIM_ClockConfigTypeDef sClockSourceConfig = {0};
  TIM_MasterConfigTypeDef sMasterConfig = {0};
  TIM_IC_InitTypeDef sConfigIC = {0};

  /* USER CODE BEGIN TIM1_Init 1 */

  /* USER CODE END TIM1_Init 1 */
  htim1.Instance = TIM1;
  htim1.Init.Prescaler = 7;
  htim1.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim1.Init.Period = 65535;
  htim1.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
  htim1.Init.RepetitionCounter = 0;
  htim1.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
  if (HAL_TIM_Base_Init(&htim1) != HAL_OK)
  {
    Error_Handler();
  }
  sClockSourceConfig.ClockSource = TIM_CLOCKSOURCE_INTERNAL;
  if (HAL_TIM_ConfigClockSource(&htim1, &sClockSourceConfig) != HAL_OK)
  {
    Error_Handler();
  }
  if (HAL_TIM_IC_Init(&htim1) != HAL_OK)
  {
    Error_Handler();
  }
  sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
  sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
  if (HAL_TIMEx_MasterConfigSynchronization(&htim1, &sMasterConfig) != HAL_OK)
  {
    Error_Handler();
  }
  sConfigIC.ICPolarity = TIM_INPUTCHANNELPOLARITY_RISING;
  sConfigIC.ICSelection = TIM_ICSELECTION_DIRECTTI;
  sConfigIC.ICPrescaler = TIM_ICPSC_DIV1;
  sConfigIC.ICFilter = 0;
  if (HAL_TIM_IC_ConfigChannel(&htim1, &sConfigIC, TIM_CHANNEL_1) != HAL_OK)
  {
    Error_Handler();
  }
  sConfigIC.ICPolarity = TIM_INPUTCHANNELPOLARITY_FALLING;
  sConfigIC.ICSelection = TIM_ICSELECTION_INDIRECTTI;
  if (HAL_TIM_IC_ConfigChannel(&htim1, &sConfigIC, TIM_CHANNEL_2) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN TIM1_Init 2 */

  /* USER CODE END TIM1_Init 2 */

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};
/* USER CODE BEGIN MX_GPIO_Init_1 */
/* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOC_CLK_ENABLE();
  __HAL_RCC_GPIOA_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOC, GPIO_PIN_13, GPIO_PIN_SET);

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_0|GPIO_PIN_9, GPIO_PIN_RESET);

  /*Configure GPIO pin : PC13 */
  GPIO_InitStruct.Pin = GPIO_PIN_13;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_OD;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOC, &GPIO_InitStruct);

  /*Configure GPIO pins : PA0 PA9 */
  GPIO_InitStruct.Pin = GPIO_PIN_0|GPIO_PIN_9;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

/* USER CODE BEGIN MX_GPIO_Init_2 */
/* USER CODE END MX_GPIO_Init_2 */
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */

```

---

## 8.8 从模式控制器

> **从模式控制器**是定时器内**最复杂**的结构
>
> ![image](assets/image-20260825235041-7mvn3h3.png)
>
> ![image](assets/image-20260825235051-sxojxeg.png)

---

### 一、内部结构

- ![image](assets/image-20260826114146-t7w67ts.png)

  ---

- **TRGI (Trigger Input)：触发输入**

  **TRGO (Trigger Output)：触发输出**

---

### 二、使用对象与工作模式

- ![image](assets/image-20260826114457-3on7png.png)

  ---
- 从模式控制器的主机和从机作用可以同时发挥作用

---

#### 工作模式：

- ##### 作为从机：

  - **Slave Mode disable** - 从模式禁止（需掌握）

    - 从模式禁止：不适用从机功能

      ![image](assets/image-20260826115550-x33mvpo.png)
  - ---

  - **Encoder Mode 1** - 编码器模式1（暂时不讲）

  - **Encoder Mode 2** - 编码器模式2（暂时不讲）

  - **Encoder Mode 3** - 编码器模式3（暂时不讲）
  - ---

  - **Reset Mode -**  复位模式（需掌握）

    - 复位模式：使用 **TRGI** 的上升沿来复位 **CNT**，同时产生 **Update** 事件
    - **CNT** 清零，同时发生 **update** 事件

      ![image](assets/image-20260826121333-8lcr6c9.png)
  - ---

  - **Gated Mode -**  门模式（需掌握）

    - 门模式：使用 **TRGI** 控制时基单元的开关
    - ![image](assets/image-20260826122830-y8n7bl0.png)
  - ---

  - **Trigger Mode -**  触发模式（需掌握）

    - 触发模式：使用 **TRGI** 的上升沿来启动定时器

      ![image](assets/image-20260826194609-sh343x6.png)

    - 本模式与门模式**的区别是**：触发启动只需要一个脉冲，而门模式要一直保持高电平
  - ---

  - **External Clock Mode -**   外部时钟模式1（需掌握）

    - 外部时钟模式1：把 **TRGI** 作为定时器的时钟

      ![image](assets/image-20260826160126-ldmcx4w.png)

---

- ##### 作为主机：

  - **Reset** - 复位

  - ---

  - **Enable** - **使能（需掌握）**

    - 使能：通过 **TRGO 把时基单元的开关状态输出出去**
    - ![image](assets/image-20260826160531-u5j8ttb.png)
  - ---

  - **Update** - **更新（需掌握）**

    - 更新：每产生一个 **Update** 事件就向 **TRGO** 输出一个脉冲

    ![image](assets/image-20260826160804-fpfvxzr.png)
  - ---

  - **Compare Pulse** - 输出比较脉冲

  - **Compare OC1Ref** - 输出比较参考信号1

  - **Compare OC2Ref** - 输出比较参考信号2

  - **Compare OC3Ref** - 输出比较参考信号3

  - **Compare OC4Ref** - 输出比较参考信号4

---

## 8.9 占空比测量实验

> 衔接上节，本实验的目的是使用**从模式控制器**来测量 **PWM** 信号的**占空比**
>
> 需要注意的是，该实验同时也运用到**输入捕获**和**输出比较**的知识，两者的 **CCR** 的运作规律是不同的，不要混淆

- **CubeMX原理图：**

- ![image](assets/image-20260826165409-uy2119v.png)

- **实验接线图：**

  ![image](assets/image-20260826165431-f6fyojz.png)
- ---

### 一、**测试串口通信是否正常**

- 打开**CubeMX，** 创建 **New project**

  - 设置 **Serial Wire**
- 点击 **USART1**

  - **Mode** 选择 **Asychronous**

  - 下方的参数保持不变

- 点击 **Project Manager** 选项卡

  - 命名文件
  - 选择工具链：**MDK-ARM**
- 点击 **Generate code**

##### 接下来，通过串口1打印“你好世界”：

- 找到 **main** 方法
- 找到 **BEGIN 2** 与 **END 2** 之间的部分，**填写：**

  - ```cpp
    HAL_UART_Transmit(&huart1,(const uint8_t *)"你好世界"，12，HAL_MAX_DELAY)
    ```

  - ###### 说明：

    - 对于中文字符 **（utf-8）** ，一个汉字字符占用3字节，因此共占用12个字节
    - 对于`(const uint8_t *)`:

      由于 **char** 和 **uint8_t** 容量均为一个字节，此处格式可以使用后者代替
    - ![image](assets/image-20260827002428-tvwzjmm.png)

##### 打开串口调试助手：

- 设置好具体串口
- 点击左上角选项 - 字符编码 - **utf-8**
- 下载 **Keil** 程序后，按下单片机复位按钮
- ![image](assets/image-20260827002635-6ekmdwd.png)
- 出现“你好世界”，证明串口通信正常

---

### 二、产生参数已知的PWM信号

![image](assets/image-20260827004325-dk2xlhr.png)

- 使用通用定时器**TIM3的通道1，** 与高级定时器相比，通用定时器缺少了RCR以及互补输出。
- 参数设置如下：

  ![image](assets/image-20260827004347-hrl3ih1.png)
- 产生信号格式：

  ![image](assets/image-20260827004416-29z3sjc.png)
- 回到 **CubeMX ：**

  - 选择 **TIM3**

    - 勾选 **Internal Clock**
    - **Channel 1 - PWM Generation CH1**
  - 设置 **Counter Settings：**

    ![image](assets/image-20260827004738-03txvak.png)
  - 设置 **PWM Generation Channel 1**

    ![image](assets/image-20260827004842-kxzoi58.png)
- **再次生成代码**

  - 将“你好世界”注释掉：

    ![image](assets/image-20260827004930-qb2ggyo.png)

---

- #### 启动TIM3_CH1以产生PWM

  - 在注释的下方编写：

    ```cpp
    HAL_TIM_PWM_Start(&htim3,TIM_CHANNEL_1);
    ```

    ![image](assets/image-20260827005110-krk23s6.png)
- 编译并下载代码到单片机，按下复位，能够发现LED以较暗程度亮起

  ![image](assets/image-20260827005207-e456983.png)

---

### 三、测量PWM的参数

> 实际上，我们要测量的就是脉宽和周期

![image](assets/image-20260827005732-rpjs1hw.png)

- ![image](assets/image-20260827005833-b8jw2ue.png)
- 从手册可以知道，**TRGI** 有多种来源，此处只学习 **TI1FP1** 和 **TI2FP2**

  - ![image](assets/image-20260827010330-2vwl7be.png)
  - TI - Timer Input - 定时器输入
  - x - 从哪个通道来
  - F - Flitered - 经过滤波之后的
  - P - Polarized - 极性选择后的（即捕获上升或下降沿）
  - y - 到那个通道去
- ![image](assets/image-20260827010402-oh663xq.png)

- ![image](assets/image-20260827010430-rsxckap.png)
- 如**上图所示**，**TI1FP1** 采取上升沿，并充当 **TRGI**（从机复位模式下）输入至从模式控制器，对 **CNT** 做清零操作，**TI2FP2** 采取下降沿。

- 回到 **CubeMX** ，参数设置如下：

  ![image](assets/image-20260827010915-8dvk2f8.png)
- 分配上升沿和下降沿：

  ![image](assets/image-20260827011005-f05q925.png)
- 接着，设置**从模式控制器：**

  ![image](assets/image-20260827011130-ohjk6hn.png)

  - 将从机模式设置为**复位模式（Reset）**
  - **Trigger Source** 设置为 **TI1FP1**
- **Generate Code**

---

#### 为什么这么设置？

- ![image](assets/image-20260827011323-kjjhkig.png)

- 输入信号 **PWM** 每上升一次，**TRGI 出现脉冲**，由于从模式控制器处于复位模式，**CNT 会被清零**，并产生一个 **update** 事件，接着，再遇到上升沿的时候，**CNT**的值会被保存到 **CCR1（周期）**  中，相应地，下降沿出现时，**CNT** 的值会被保存到 **CCR2（作为脉宽）**  中。
- ![image](assets/image-20260827012158-69rr1ha.png)

---

#### 过程实现：

![image](assets/image-20260827012333-0p85svy.png)

- 在 **while** 循环内，编写代码：

- ![image](assets/image-20260827012449-ctni3zm.png)

```cpp
  /* USER CODE BEGIN WHILE */
  while (1)
  {
		// 1.清除CC1标志位
		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC1);
		
		// 2.启动定时器
		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_1);
		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_2);
		
		// 3.等待CC1标志位，并再次清除它
		while(__HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC1) == 0);
		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC1);
		
		// 4.再次等待CC1标志位
		while(__HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC1) == 0);
		
		// 5.停止定时器(关闭通道1&2的输入捕获)
		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_1);
		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_2);
		
		// 6.计算测量结果
		uint16_t ccr1 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_1);
		uint16_t ccr2 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_2);
		
		float period = ccr1 * 1e-6;
		float pulseWidth = ccr2 * 1e-6;
		float duty = pulseWidth / period;
		
		
		UART_Printf("脉宽 = %.1fus,周期 = %.1fus,占空比 = %.1f%%",pulseWidth*1e6f,period*1e6f,duty*100.0f);
    	HAL_Delay(500);
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
```

---

#### 接着，需要把数据具现化输出：

- 为此，教程设计了一个函数：

  ```cpp
  #include <stdarg.h>
  #include <stdio.h>
  #include <string.h>

  static void UART_Printf(const char *format, ...)
  {
  	char tmp[128];
  	
  	va_list argptr;
  	va_start(argptr, format);
  	vsprintf((char* )tmp, format, argptr);
  	va_end(argptr);
  	
  	HAL_UART_Transmit(&huart1, (const uint8_t *)&tmp, strlen(tmp), HAL_MAX_DELAY);
  }
  ```

- 将这一段代码放在 **Keil - Private user code** 下方的 **BEGIN&END 0** 之间：

  ```cpp
  /* Private user code ---------------------------------------------------------*/
  /* USER CODE BEGIN 0 */
  #include <stdarg.h>
  #include <stdio.h>
  #include <string.h>

  static void UART_Printf(const char *format, ...)
  {
  	char tmp[128];
  	
  	va_list argptr;
  	va_start(argptr, format);
  	vsprintf((char* )tmp, format, argptr);
  	va_end(argptr);
  	
  	HAL_UART_Transmit(&huart1, (const uint8_t *)&tmp, strlen(tmp), HAL_MAX_DELAY);
  }
  /* USER CODE END 0 */
  ```

- 接着，在主程序代码下方进行打印程序的编写：

  - ![image](assets/image-20260827013001-42wm40c.png)
  - 同时，为了方式打印速度过快，使用 **HAL_Delay** 进行延时
  - 代码如下：

    ```cpp
    UART_Printf("脉宽 = %.1fus,周期 = %.1fus,占空比 = %.1f%%",pulseWidth*1e6f,period*1e6f,duty*100.0f);
    HAL_Delay(500);
    ```

---

- **保持串口开启，下载编程即可**

- **实验结果：**

  ![image](assets/image-20260827013240-6yr2m3e.png)

---

#### 完整代码：

```cpp
/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2026 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
TIM_HandleTypeDef htim1;
TIM_HandleTypeDef htim3;

UART_HandleTypeDef huart1;

/* USER CODE BEGIN PV */

/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_TIM3_Init(void);
static void MX_TIM1_Init(void);
static void MX_USART1_UART_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */
#include <stdarg.h>
#include <stdio.h>
#include <string.h>

static void UART_Printf(const char *format, ...)
{
	char tmp[128];
	
	va_list argptr;
	va_start(argptr, format);
	vsprintf((char* )tmp, format, argptr);
	va_end(argptr);
	
	HAL_UART_Transmit(&huart1, (const uint8_t *)&tmp, strlen(tmp), HAL_MAX_DELAY);
}
/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_TIM3_Init();
  MX_TIM1_Init();
  MX_USART1_UART_Init();
  /* USER CODE BEGIN 2 */
	// HAL_UART_Transmit(&huart1,(const uint8_t *)"你好世界",12,HAL_MAX_DELAY);
	HAL_TIM_PWM_Start(&htim3,TIM_CHANNEL_1);
  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
		// 1.清除CC1标志位
		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC1);
		
		// 2.启动定时器
		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_1);
		HAL_TIM_IC_Start(&htim1,TIM_CHANNEL_2);
		
		// 3.等待CC1标志位，并再次清除它
		while(__HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC1) == 0);
		__HAL_TIM_CLEAR_FLAG(&htim1,TIM_FLAG_CC1);
		
		// 4.再次等待CC1标志位
		while(__HAL_TIM_GET_FLAG(&htim1,TIM_FLAG_CC1) == 0);
		
		// 5.停止定时器(关闭通道1&2的输入捕获)
		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_1);
		HAL_TIM_IC_Stop(&htim1,TIM_CHANNEL_2);
		
		// 6.计算测量结果
		uint16_t ccr1 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_1);
		uint16_t ccr2 = __HAL_TIM_GET_COMPARE(&htim1,TIM_CHANNEL_2);
		
		float period = ccr1 * 1e-6;
		float pulseWidth = ccr2 * 1e-6;
		float duty = pulseWidth / period;
		
		
		UART_Printf("脉宽 = %.1fus,周期 = %.1fus,占空比 = %.1f%%",pulseWidth*1e6f,period*1e6f,duty*100.0f);
    	HAL_Delay(500);
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief TIM1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_TIM1_Init(void)
{

  /* USER CODE BEGIN TIM1_Init 0 */

  /* USER CODE END TIM1_Init 0 */

  TIM_ClockConfigTypeDef sClockSourceConfig = {0};
  TIM_SlaveConfigTypeDef sSlaveConfig = {0};
  TIM_MasterConfigTypeDef sMasterConfig = {0};
  TIM_IC_InitTypeDef sConfigIC = {0};

  /* USER CODE BEGIN TIM1_Init 1 */

  /* USER CODE END TIM1_Init 1 */
  htim1.Instance = TIM1;
  htim1.Init.Prescaler = 7;
  htim1.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim1.Init.Period = 65535;
  htim1.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
  htim1.Init.RepetitionCounter = 0;
  htim1.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
  if (HAL_TIM_Base_Init(&htim1) != HAL_OK)
  {
    Error_Handler();
  }
  sClockSourceConfig.ClockSource = TIM_CLOCKSOURCE_INTERNAL;
  if (HAL_TIM_ConfigClockSource(&htim1, &sClockSourceConfig) != HAL_OK)
  {
    Error_Handler();
  }
  if (HAL_TIM_IC_Init(&htim1) != HAL_OK)
  {
    Error_Handler();
  }
  sSlaveConfig.SlaveMode = TIM_SLAVEMODE_RESET;
  sSlaveConfig.InputTrigger = TIM_TS_TI1FP1;
  sSlaveConfig.TriggerPolarity = TIM_INPUTCHANNELPOLARITY_RISING;
  sSlaveConfig.TriggerFilter = 0;
  if (HAL_TIM_SlaveConfigSynchro(&htim1, &sSlaveConfig) != HAL_OK)
  {
    Error_Handler();
  }
  sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
  sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
  if (HAL_TIMEx_MasterConfigSynchronization(&htim1, &sMasterConfig) != HAL_OK)
  {
    Error_Handler();
  }
  sConfigIC.ICPolarity = TIM_INPUTCHANNELPOLARITY_RISING;
  sConfigIC.ICSelection = TIM_ICSELECTION_DIRECTTI;
  sConfigIC.ICPrescaler = TIM_ICPSC_DIV1;
  sConfigIC.ICFilter = 0;
  if (HAL_TIM_IC_ConfigChannel(&htim1, &sConfigIC, TIM_CHANNEL_1) != HAL_OK)
  {
    Error_Handler();
  }
  sConfigIC.ICPolarity = TIM_INPUTCHANNELPOLARITY_FALLING;
  sConfigIC.ICSelection = TIM_ICSELECTION_INDIRECTTI;
  if (HAL_TIM_IC_ConfigChannel(&htim1, &sConfigIC, TIM_CHANNEL_2) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN TIM1_Init 2 */

  /* USER CODE END TIM1_Init 2 */

}

/**
  * @brief TIM3 Initialization Function
  * @param None
  * @retval None
  */
static void MX_TIM3_Init(void)
{

  /* USER CODE BEGIN TIM3_Init 0 */

  /* USER CODE END TIM3_Init 0 */

  TIM_ClockConfigTypeDef sClockSourceConfig = {0};
  TIM_MasterConfigTypeDef sMasterConfig = {0};
  TIM_OC_InitTypeDef sConfigOC = {0};

  /* USER CODE BEGIN TIM3_Init 1 */

  /* USER CODE END TIM3_Init 1 */
  htim3.Instance = TIM3;
  htim3.Init.Prescaler = 7;
  htim3.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim3.Init.Period = 999;
  htim3.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
  htim3.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_ENABLE;
  if (HAL_TIM_Base_Init(&htim3) != HAL_OK)
  {
    Error_Handler();
  }
  sClockSourceConfig.ClockSource = TIM_CLOCKSOURCE_INTERNAL;
  if (HAL_TIM_ConfigClockSource(&htim3, &sClockSourceConfig) != HAL_OK)
  {
    Error_Handler();
  }
  if (HAL_TIM_PWM_Init(&htim3) != HAL_OK)
  {
    Error_Handler();
  }
  sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
  sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
  if (HAL_TIMEx_MasterConfigSynchronization(&htim3, &sMasterConfig) != HAL_OK)
  {
    Error_Handler();
  }
  sConfigOC.OCMode = TIM_OCMODE_PWM1;
  sConfigOC.Pulse = 200;
  sConfigOC.OCPolarity = TIM_OCPOLARITY_HIGH;
  sConfigOC.OCFastMode = TIM_OCFAST_DISABLE;
  if (HAL_TIM_PWM_ConfigChannel(&htim3, &sConfigOC, TIM_CHANNEL_1) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN TIM3_Init 2 */

  /* USER CODE END TIM3_Init 2 */
  HAL_TIM_MspPostInit(&htim3);

}

/**
  * @brief USART1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_USART1_UART_Init(void)
{

  /* USER CODE BEGIN USART1_Init 0 */

  /* USER CODE END USART1_Init 0 */

  /* USER CODE BEGIN USART1_Init 1 */

  /* USER CODE END USART1_Init 1 */
  huart1.Instance = USART1;
  huart1.Init.BaudRate = 115200;
  huart1.Init.WordLength = UART_WORDLENGTH_8B;
  huart1.Init.StopBits = UART_STOPBITS_1;
  huart1.Init.Parity = UART_PARITY_NONE;
  huart1.Init.Mode = UART_MODE_TX_RX;
  huart1.Init.HwFlowCtl = UART_HWCONTROL_NONE;
  huart1.Init.OverSampling = UART_OVERSAMPLING_16;
  if (HAL_UART_Init(&huart1) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN USART1_Init 2 */

  /* USER CODE END USART1_Init 2 */

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
/* USER CODE BEGIN MX_GPIO_Init_1 */
/* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOA_CLK_ENABLE();

/* USER CODE BEGIN MX_GPIO_Init_2 */
/* USER CODE END MX_GPIO_Init_2 */
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */

```

---

## 8.10 编码器实验

> 在学习从模式控制器章节时，我们提到了当其作为从机时，一共有八种模式，本节我们将解释没有讲过的三种编码器模式
>
> ![image](assets/image-20260827013718-he9naj0.png)

### 一、元件介绍

- 编码器，实际上就是一种传感器，一般用在电机上，用于测量电机的角度和转速

- ![image](assets/image-20260827130725-oftumga.png)
- ![image](assets/image-20260827130739-bp70qhw.png)
- ![image](assets/image-20260827130755-javzvc1.png)

- 在旋转编码器的时候，金属片会一起旋转，金属片会在A,B点上不断的接触脱离。
- #### 外围电路结构：

  ![image](assets/image-20260827142953-ymqjdym.png)

- ![image](assets/image-20260827143111-skdvnu1.png)

- #### 如何区分金属片转动的方向？

  ![image](assets/image-20260827143836-4j7pur6.png)

- 翻开芯片手册 **page 200**

  编码器如何控制时钟信号？

  ![image](assets/image-20260827144430-6ngfgs9.png)

  ![image](assets/image-20260827144452-bs2om56.png)

---

### 二、从模式控制器的编码器模式

|模式|说明|
| -------| ---------------------------------------|
|模式1|在A相的边沿计数(Counting On TI1 Edge)|
|模式2|在B相的边沿计数(Counting On TI2 Edge)|
|模式3|双边沿计数(Counting On Both Edge)|

- ![image](assets/image-20260827150756-l9h1tas.png)
- **Encoder Mode 1** - 编码器模式 1

  - 在<span data-type="text" style="color: var(--b3-font-color8);"> A相边沿 </span>计数

  ![image](assets/image-20260827151004-q90fjgm.png)
- **Encoder Mode 2 -**  编码器模式 2

  - 在<span data-type="text" style="color: var(--b3-font-color11);"> B相边沿 </span>计数

  ![image](assets/image-20260827152328-bcialwt.png)
- **Encoder Mode 3 -**  编码器模式 3

  - 既在<span data-type="text" style="color: var(--b3-font-color8);"> A相边沿 </span>计数，又在<span data-type="text" style="color: var(--b3-font-color11);"> B相边沿 </span>计数

  ![image](assets/image-20260827152428-cpy6yf4.png)
- **综合来看：**

  ![image](assets/image-20260827152447-a7lywhx.png)

---

### 三、实验流程

- 使用定时器 **TIM3** 的通道**1&2**，连接**A&B**

  ![image](assets/image-20260827154447-4pbgbz0.png)

- 由于需要通过串口发送测量结果
- 所以需要单片机与转接口模块连接

  ![image](assets/image-20260827154749-fpvzht6.png)

- **转换为接线图如下：**

  ![image](assets/image-20260827155213-2ip9oxx.png)

---

#### 运行CubeMX：

- 创建新的文件
- 点击左侧的 S**ystem core - sys - Debug** ,选择 **Serial wire**

---

> 本次实验，我们选择 **编码器模式1** 作为从模式控制器的从机模式
>
> ![image](assets/image-20260827161359-a58mbbw.png)

---

- 选择 **Timers - TIM3**

  - 选择 **Slave Mode - Disable**
  - 选择 **Combined Channels - Encoder Mode**
- 在下方的 **Parameter Settings 中**

  - 找到 **Encoder** 一项：

    - 选择 **Encoder Mode - Encoder Mode TI1**
  - 找到 **Counter Settings：**

    ![image](assets/image-20260827171704-ohmiver.png)

    - 如图，设置**PSC = 0：**  代表每转动一下，**CNT** 增加 **1**
    - 设置 **ARR = 10**，满10后 **update**
    - 时基单元**具体设置如下：**
    - ![image](assets/image-20260827172337-v1njp10.png)
  - 在 **TIM3** 输入中，我们要设置 **捕获A上升沿，B上升沿**：

    ![image](assets/image-20260827172803-7stcgor.png)

    ![image](assets/image-20260827173111-6hbwoee.png)
- 最后，打开 **Connectivity -**  **USART1**

  - 选择 **Mode - Asynchronous**
  - 这样就把串口也设置好了

- 按以下步骤 **Generate code**

  ![image](assets/image-20260827173329-u9fuz5t.png)

---

#### 代码编写：

##### 接口 1：

- ```cpp
  HAL_StatusTypeDef HAL_TIM_Encoder_Start(TIM_HandleTypeDef *htim,uint32_t Channel);
  ```

  - 作用：启动编码器

- ```cpp
  HAL_StatusTypeDef HAL_TIM_Encoder_Stop(TIM_HandleTypeDef *htim,uint32_t Channel);
  ```

  - 作用：停止编码器

- ![image](assets/image-20260827181233-dwzgi2u.png)

---

- 在 **BEGIN&END2** 之间编写：

  ```cpp
    /* USER CODE BEGIN 2 */
  	// 启动编码器A相（输入捕获通道1）
  	HAL_TIM_Encoder_Start(&htim3,TIM_CHANNEL_1);
  	// 启动编码器B相（输入捕获通道2）
  	HAL_TIM_Encoder_Start(&htim3,TIM_CHANNEL_2);
    /* USER CODE END 2 */
  ```

- 在 **BEGIN&END0** 之间编写：

  ```cpp
  /* Private user code ---------------------------------------------------------*/
  /* USER CODE BEGIN 0 */
  #include <stdarg.h>
  #include <stdio.h>
  #include <string.h>

  static void UART_Printf(const char *format, ...)
  {
  	char tmp[128];
  	
  	va_list argptr;
  	va_start(argptr, format);
  	vsprintf((char* )tmp, format, argptr);
  	va_end(argptr);
  	
  	HAL_UART_Transmit(&huart1, (const uint8_t *)&tmp, strlen(tmp), HAL_MAX_DELAY);
  }
  /* USER CODE END 0 */
  ```

  > 是不是有点熟悉？这段代码就是上一节自定义的串口的**读取打印函数**
  >

```cpp
UART_Printf("Encoder = %u\r\n",cnt);
```

- 其中 %u - 无符号整数
- \r\n - 换行 + 回车

##### 找到 while 循环，编写：

```cpp
uint16_t cnt = __HAL_TIM_GET_COUNTER(&htim3);
UART_Printf("Encoder = %u\r\n",cnt);
HAL_Delay(200);
```

---

- 记得打开**串口调试助手**
- 编译，运行，转动编码器，可以观测到串口输出助手上输出数据递增或递减

---

### 四、完整代码

```cpp
/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2026 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
TIM_HandleTypeDef htim3;

UART_HandleTypeDef huart1;

/* USER CODE BEGIN PV */

/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_TIM3_Init(void);
static void MX_USART1_UART_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */
#include <stdarg.h>
#include <stdio.h>
#include <string.h>

static void UART_Printf(const char *format, ...)
{
	char tmp[128];
	
	va_list argptr;
	va_start(argptr, format);
	vsprintf((char* )tmp, format, argptr);
	va_end(argptr);
	
	HAL_UART_Transmit(&huart1, (const uint8_t *)&tmp, strlen(tmp), HAL_MAX_DELAY);
}
/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_TIM3_Init();
  MX_USART1_UART_Init();
  /* USER CODE BEGIN 2 */
	// 启动编码器A相（输入捕获通道1）
	HAL_TIM_Encoder_Start(&htim3,TIM_CHANNEL_1);
	// 启动编码器B相（输入捕获通道2）
	HAL_TIM_Encoder_Start(&htim3,TIM_CHANNEL_2);
  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
		uint8_t cnt = __HAL_TIM_GET_COUNTER(&htim3);
		UART_Printf("Encoder = %u\r\n",cnt);
		HAL_Delay(200);
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief TIM3 Initialization Function
  * @param None
  * @retval None
  */
static void MX_TIM3_Init(void)
{

  /* USER CODE BEGIN TIM3_Init 0 */

  /* USER CODE END TIM3_Init 0 */

  TIM_Encoder_InitTypeDef sConfig = {0};
  TIM_MasterConfigTypeDef sMasterConfig = {0};

  /* USER CODE BEGIN TIM3_Init 1 */

  /* USER CODE END TIM3_Init 1 */
  htim3.Instance = TIM3;
  htim3.Init.Prescaler = 0;
  htim3.Init.CounterMode = TIM_COUNTERMODE_UP;
  htim3.Init.Period = 10;
  htim3.Init.ClockDivision = TIM_CLOCKDIVISION_DIV1;
  htim3.Init.AutoReloadPreload = TIM_AUTORELOAD_PRELOAD_DISABLE;
  sConfig.EncoderMode = TIM_ENCODERMODE_TI1;
  sConfig.IC1Polarity = TIM_ICPOLARITY_RISING;
  sConfig.IC1Selection = TIM_ICSELECTION_DIRECTTI;
  sConfig.IC1Prescaler = TIM_ICPSC_DIV1;
  sConfig.IC1Filter = 0;
  sConfig.IC2Polarity = TIM_ICPOLARITY_RISING;
  sConfig.IC2Selection = TIM_ICSELECTION_DIRECTTI;
  sConfig.IC2Prescaler = TIM_ICPSC_DIV1;
  sConfig.IC2Filter = 0;
  if (HAL_TIM_Encoder_Init(&htim3, &sConfig) != HAL_OK)
  {
    Error_Handler();
  }
  sMasterConfig.MasterOutputTrigger = TIM_TRGO_RESET;
  sMasterConfig.MasterSlaveMode = TIM_MASTERSLAVEMODE_DISABLE;
  if (HAL_TIMEx_MasterConfigSynchronization(&htim3, &sMasterConfig) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN TIM3_Init 2 */

  /* USER CODE END TIM3_Init 2 */

}

/**
  * @brief USART1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_USART1_UART_Init(void)
{

  /* USER CODE BEGIN USART1_Init 0 */

  /* USER CODE END USART1_Init 0 */

  /* USER CODE BEGIN USART1_Init 1 */

  /* USER CODE END USART1_Init 1 */
  huart1.Instance = USART1;
  huart1.Init.BaudRate = 115200;
  huart1.Init.WordLength = UART_WORDLENGTH_8B;
  huart1.Init.StopBits = UART_STOPBITS_1;
  huart1.Init.Parity = UART_PARITY_NONE;
  huart1.Init.Mode = UART_MODE_TX_RX;
  huart1.Init.HwFlowCtl = UART_HWCONTROL_NONE;
  huart1.Init.OverSampling = UART_OVERSAMPLING_16;
  if (HAL_UART_Init(&huart1) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN USART1_Init 2 */

  /* USER CODE END USART1_Init 2 */

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
/* USER CODE BEGIN MX_GPIO_Init_1 */
/* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOA_CLK_ENABLE();

/* USER CODE BEGIN MX_GPIO_Init_2 */
/* USER CODE END MX_GPIO_Init_2 */
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */


```

---

# ADC篇

> **ADC -**  **Analog** **to** **Digital** **Converter**
>
> 一种把**模拟信号转换为数字信号**的**转换器**

---

## 9.1 逐次逼近型ADC

> 没有暗广

- 模拟信号：**时间**和**幅度**都连续，自然界

  ![image](assets/image-20260827205446-97nydni.png)

---

- 数字信号：**时间**和**幅度**都离散，计算机（单片机）

  ![image](assets/image-20260827210039-bxod4ch.png)

---

### ADC的参数

- #### **举个例子：**

![image](assets/image-20260827210917-r7tcpk5.png)

- ##### **12位 - 采样深度**：用<span data-type="text" style="color: var(--b3-font-color8);">多少位</span><span data-type="text" style="color: var(--b3-font-color11);">二进制</span>数来表示一个<span data-type="text" style="color: var(--b3-font-color8);">采样点</span>

  ![image](assets/image-20260827211105-5vcty1u.png)

  - **ADC** 的采样深度越深，转换的结果越精细，采样深度是衡量 **ADC** 性能的重要指标
- ##### **逐次逼近型（SAR）**

  |ADC 类型|工作原理|优点|缺点|应用|
  | -----------------------| ----------------------------------------------------------------| --------------------------------------------------------------| -----------------------------------------------| ----------------------------------|
  |逐次逼近型 (SAR)|逐次逼近算法，每次比较输入电压与内部基准电压，逐步逼近输入电压|速度适中，功耗低，分辨率高（8-18位）|电路复杂，成本高，功耗大，分辨率有限（4-8位）|数据采集系统、传感器接口|
  |闪存型 (Flash)|使用并行比较器同时比较输入电压和一组参考电压|转换速度非常快（纳秒级）|转换速度慢，延迟高|高速数据采集、视频信号处理|
  |积分型 (Integrating)|对输入信号进行积分，然后比较积分结果与参考电压|高精度，适合低频信号|转换速度慢|精密测量仪器，如数字电压表|
  |Σ-Δ (Sigma-Delta)|利用过采样和数字滤波，通过调制和积分实现高分辨率转换|非常高的分辨率（16-24位），噪声性能好|转换速度慢，延迟高|高精度音频设备、精密测量仪器|
  |流水线 (Pipeline)|将转换过程分为多个阶段，每个阶段逐步提高分辨率|中高速度和高分辨率，转换速度比逐次逼近型快，分辨率高于闪存型|电路复杂，延迟较高|通信系统、高性能数据采集|
  |双积分型 (Dual Slope)|先对输入信号积分一定时间，然后对基准电压反向积分，比较结果|高精度，对电源噪声和信号噪声不敏感|转换速度慢|精密测量设备，如高精度数字万用表|

  - 单片机的 **ADC** 类型为 **逐次逼近型**
  - 逐次逼近型ADC内部结构：

    - 相当于一个天平，下方是模拟信号

    ![image](assets/image-20260827213218-reg95gg.png)

  ---

  ![image](assets/image-20260827215807-35u5c5k.png)

  - $$
    每份 = \dfrac{3.3-0}{2^4-1} = 0.22V
    $$
  - ![image](assets/image-20260827215939-gimezsy.png)
  - ##### 在ADC中，这个数据实际上是怎么转换出来的？

    - 输入模拟信号电压后，$C_{ADC}$开始充电，再将开关断开，由模拟电路知识可知，输入到比较器的电流恒为0，因此$C_{ADC}$和比较器 **＋** 端均保持**2.21V 不变。**

      ![image](assets/image-20260827225531-msjdz5s.png)
    - 因此可知，**采样保持电路**的作用就是将电压采集进来，再通过储能的形式保证输入电压在后续过程中保持不变

    - ![image](assets/image-20260827230252-7xby7yq.png)
    - 随后，结果寄存器从高位到低位逐级填写数字，使结果逼近模拟信号

---

## 9.2 ADC模块的基本原理

- 通过上一节内容，我们知道采样保持电路的这个开关对于逐次逼近型 **ADC** 至关重要

- ![image](assets/image-20260828130838-yg1bltz.png)
- 从输入模拟信号到读取输出信号，流程大概是这样的；

  ![image](assets/image-20260828141114-93xuyk7.png)
- 当模拟信号有很多个时，可以对电路变形

  ![image](assets/image-20260828141159-k269sh1.png)
- 第一路信号率先充电，结果保存到寄存器中，接着断开**信号1**通路，**信号2**充电，以此类推

  - 信号一般是从 **IO** 引脚输入进来的，同时还包括芯片内部的**温度计**和**参考电压**

    ![image](assets/image-20260828141627-lhf8tid.png)
- 在ADC中，为了有条不紊地规划这么多路输入，我们需要制定一个 **“计划”**

  ![image](assets/image-20260828141753-p9nzj33.png)

  - **比如说我们要依次对AIN1,AIN4和AIN2进行转换：**

    ![image](assets/image-20260828142026-guvvh3f.png)

    - 首先把计划写入**常规或注入序列**
    - 然后通过右侧的**外部触发**发送脉冲
    - **1，4，2**就会被依次转换
    - ![image](assets/image-20260828142046-c53nzf9.png)
  - 再比如，我们要通过 **AIN5** 输入一个正弦波，使用ADC，每1ms对这个信号转换一次，如何实现？

    - 把 **AIN5** 写入常规序列
    - 设置为每 1ms 外部触发发送1个脉冲

      ![image](assets/image-20260828142328-vomfrwf.png)

---

- **恭喜，你已经学会了ADC的基本用法**

---

## 9.3 采样时间和转换时间

> 使用**逐次逼近型ADC**，就相当于在用天平称量一个重物，本节我们学习一下**ADC的时钟**，以及**两种时间的计算方式**
>
> - 放置重物的时间：**采样时间**
> - 调整砝码的时间：**转换时间**
>
> ![image](assets/image-20260828155247-cybecse.png)

---

### 一、ADC的时钟

- **ADC1 & ADC2** 的时钟信号是经过 **PCLK2** 的分频器分频后得到的

  ![image](assets/image-20260828160014-dlqoo15.png)
- **ADC1 & ADC2** 的时钟信号应  **≤14MHz**，否则ADC将无法正常工作

- 我们打开 **CubeMX，** 创建一个 **Project**

---

### 二、采样时间和转换时间

> **为什么要讲时钟？**
>
> 因为实际上，当我们需要表示**采样时间和转换时间**的时候，一般使用**时钟周期的倍数**来表示
>
> 这样表示主要是为了**后面的编程**，大家学到后面就明白了

- 假设输入 **ADC1/ADC2** 的时钟频率是 **14MHz**，采样时间 = **0.1us**，转换时间 = **0.9us**
- $$
  时钟周期 = \dfrac{1}{14MHz} = \dfrac{1}{14}us
  $$

- $$
  采样时间 = 0.1us = 1.5 *\dfrac{1}{14}us = 1.5\,cycle
  $$

- $$
  转换时间 = 0.9us = 12.5 *\dfrac{1}{14}us = 12.5\,cycle
  $$

---

#### 1、转换时间计算方式

- 在这个**单片机**里面，ADC的采样深度为 **12**

  - 即有 **12 种不同的砝码**
  - 对于这 **12** 种砝码来说，每一种砝码都需要尝试一次，一共会消耗掉 **12** 个时钟周期，加上额外的 **0.5 个周期**（用于结果锁存），一共为 **12.5 个周期**

---

#### 2、采样时间计算方式

- ![image](assets/image-20260828195830-cg5b0zt.png)
- $$
  采样时间 = 开关闭合的时间 = 电容充电的时间
  $$

- **通过充电的特性我们能够知道：**

  - 充电（采样）时间越长，误差越小
  - 如果 **ADC** 采样时间过长，那么会降低它的效率
- ##### 如何在效率和精度上维持平衡？

  - 只需使 **误差 << ADC的最大精度**
  - 具体标准：

    $$
    采样误差 < \dfrac{1}{4}*ADC分辨率
    $$
  - 对于**STM32F103C8T6：**

    ![image](assets/image-20260828203247-p9dfvrs.png)
  - ---
- #### **STM32F103C8T6的**最优采样时间计算公式：

  $$
  T_s = (R_{AIN}+R_{ADC}) * C_{ADC} * ln(2^{N+2})
  $$

  ![image](assets/image-20260828203908-0pqpmu5.png)

  ![image](assets/image-20260828203927-fsdmkh2.png)

  ---

  ![image](assets/image-20260828204019-hcmje71.png)

  ---

  ![image](assets/image-20260828204138-n0t5w0g.png)

  ---
- ##### 在CubeMX中，采样时间可选的8个挡位：

  - **1.5 Cycle**
  - **7.5 Cycle**
  - **13.5** **Cycle**
  - **28.5 Cycle**
  - **41.5 Cycle**
  - **55.5 Cycle**
  - **71.5 Cycle**
  - **239.5 Cycle**
- **根据内阻大小，选择采样周期即可**

  ![image](assets/image-20260828204729-qbkw4jv.png)

---

## 9.4 单通道转换实验

- 从本节开始，我将会使用 **Vscode + STM32CubeIDE for Visual Studio Code**进行编程，这是一种相对于 **Keil** 值得上手体验的，更方便快捷的**Debug**方式

> 本次实验我们要制作一个 **“太阳能手电筒”** ：
>
> - 有光的时候会亮
> - 没光的时候不会亮
> - 拿光照它的时候它会亮
>
> 为了进行实验，我们需要使用到**光敏传感器**

---

- **实验原理图：**

  ![image](assets/image-20260829221055-zuf5evo.png)

---

- **接线图：**

  ![image](assets/image-20260829222545-hsg813q.png)

  - 注意二极管正负级不要接反

---

### 一、光敏传感器元件介绍

- ![image](assets/image-20260829175723-gjahrp1.png)

- 本次实验仅使用模拟输出，数字输出不使用

- **该元件的输出电压与光照强度关系如图：**

  ![image](assets/image-20260829220147-cw8ax5j.png)

- #### 工作原理：

  - 用 **单片机ADC模块** 去测量光敏传感器的电压，若**大于1.5，LED熄灭**，若**小于1.5，LED点亮**
- **模块电路图：**

  ![image](assets/image-20260829223406-bdzw2l4.png)

  - ![image](assets/image-20260829223840-sufi35q.png)
  - 选取模拟信号的部分，如图，可以发现我们需要考虑 **R1（光敏电阻）和  R2（10kΩ）的串联分压关系**，为了更好的处理这种关系，我们可以使用**戴维南等效定理**去处理电路。

    ![image](assets/image-20260829224211-ea8zuin.png)

    ![image](assets/image-20260829233000-lck6m6b.png)

    ##### 1. 求等效电压源（开路电压 Uoc）

    - **操作**：将输出端（AO点）断开，不接任何负载（即开路）。
    - **分析**​：此时 AO 点没有电流流出。左侧电路中，电流从 VCC 经过 R1、R2 流向 GND。R1 和 R2 构成了一个简单的​**串联分压电路**。
    - **计算**：AO 点的电位（即 R2 两端的电压）为：

      $$
      U_{oc}​=VCC×\dfrac{R_2}{R_1+R_2}
      $$

      这个电压就是右侧等效电路中的理想电压源 U。

    ##### 2. 求等效串联电阻（戴维南电阻 Req）

    - **操作**​：将电路内部的​**独立电压源置零**​。根据电路定理，理想电压源置零就是​**短路**（VCC 变成导线，直接连到 GND）。
    - **分析**：从 AO 端往电路里看进去，此时 VCC 接地了。电阻 R1 的一端接在 AO 点，另一端通过短接的 VCC 接地；电阻 R2 的一端接在 AO 点，另一端本身就已经接地。
    - **计算**：因此，R1 和 R2 变成了**并联**关系。等效电阻为：

      $$
      R_eq = R1||R_2
      $$

      这就是右侧虚线框中的等效电阻。

---

### 二、计算过程

---

- ![image](assets/image-20260829233342-v2h6iz3.png)
- ---
- $$
  T_s = (R_{AIN} + 1000) * 77.6 * 10^{-12} \\
  = (1\text{e}4 + 1000) * 77.6 * 10^{-12} \\
  \approx 0.85\mu\text{s}
  $$

  ---
- 从 **CubeMX** 可知 **ADC1/2** 的时钟为 **4MHz**
- $$
  T_s \approx 0.85\mu s * 4MHz = 3.4 Cycle
  $$

  - ![image](assets/image-20260830000655-ykayw9y.png)
  - 我们选择 **7.5 Cycle** 进行试验

---

### 三、CubeMX

- 打开 **New Project**

  - 选择 **System core - SYS - Debug - Serial Wire**

#### 1. 写入常规序列：采用“通道号 + 采样时间”

> ![image](assets/image-20260830000921-uen7m96.png)

- 点击 **ADC1，可以发现ADC里面有很多参数**
- 点击 **ADC_Regular_ConversionMode（设置ADC的常规序列）**

  ![image](assets/image-20260830173740-rnex9zv.png)

  ---

  - Enable Regular Conversions - 使能常规序列：**选择 Enable**

    - Enable - 使能
    - Disable - 禁止
  - Number Of Conversion - 设置转换的数量（1~16）：**选择 1**
  - Rank（每个都对应常规序列的一个格子）：**选择 1**

    - 展开后，**通道1设置为0，7.5cycles**
  - External Trigger Conversion Source - 选择常规序列的**外部触发信号**：

    选择**软件启动（Regular Conversion launched by Software）**

    这是最简单的一种启动方式

    ![image](assets/image-20260830174806-zwkkw2n.png)
- ---
- 最后，选择合适的工具链，**Generate code**

---

#### 2. 编程接口

- ```cpp
  HAL_StatusTypeDef HAL_ADC_Start(ADC_HandleTypeDef *hADC);
  ```

  - 作用：启动常规序列

    1. 闭合外部触发的开关
    2. 如果选择的是软件触发，则通过编程方式发送一个脉冲
- ```cpp
  HAL_StatusTypedef HAL_ADC_PollForConversion(ADC_HandleTypeDef *hADC,
  													uint32_t Timeout);
  ```

  - 作用：以轮询（标志位）的方式等待（常规序列）转换完成
  - **Poll** - 轮询
  - **Conversion** - 转换

  ![image](assets/image-20260830181820-0azkjl3.png)

  - **AWD - Analog Watch Dog -**  模拟看门狗标志位（暂时用不到）
  - **EOC - End Of Conversion - 常规转换结束标志位（结束返回1）**
  - JEOC - 注入转换结束标志位（结束返回1）

- ```cpp
  uint32_t HAL_ADC_GetValue(ADC_HandleTypeDef *hADC);
  ```

  - 作用：获取常规序列的转换结果
  - 本质上是从结果寄存器 **（DR）** 中读取结果

---

### 三、代码实现

```cpp
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    //#1.启动常规序列
    HAL_ADC_Start(&hadc1);
    //#2.等待转换完成
    HAL_ADC_PollForConversion(&hadc1,HAL_MAX_DELAY);
    //#3.从结果寄存器获取结果，保存在dr
    uint32_t dr = HAL_ADC_GetValue(&hadc1);
    //#4.把结果转换成电压
    float voltage = dr * (3.3f - 0.0f) / 4095.0f;
    if(voltage > 1.5){
      HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_SET);
    }else{
      HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_RESET);
    }
```

- 编译并运行即可，当环境较暗的时候，LED亮起，有光时便熄灭

---

### 四、完整代码

```cpp
/* USER CODE BEGIN Header */
/**
  ******************************************************************************
  * @file           : main.c
  * @brief          : Main program body
  ******************************************************************************
  * @attention
  *
  * Copyright (c) 2026 STMicroelectronics.
  * All rights reserved.
  *
  * This software is licensed under terms that can be found in the LICENSE file
  * in the root directory of this software component.
  * If no LICENSE file comes with this software, it is provided AS-IS.
  *
  ******************************************************************************
  */
/* USER CODE END Header */
/* Includes ------------------------------------------------------------------*/
#include "main.h"

/* Private includes ----------------------------------------------------------*/
/* USER CODE BEGIN Includes */

/* USER CODE END Includes */

/* Private typedef -----------------------------------------------------------*/
/* USER CODE BEGIN PTD */

/* USER CODE END PTD */

/* Private define ------------------------------------------------------------*/
/* USER CODE BEGIN PD */

/* USER CODE END PD */

/* Private macro -------------------------------------------------------------*/
/* USER CODE BEGIN PM */

/* USER CODE END PM */

/* Private variables ---------------------------------------------------------*/
ADC_HandleTypeDef hadc1;

/* USER CODE BEGIN PV */

/* USER CODE END PV */

/* Private function prototypes -----------------------------------------------*/
void SystemClock_Config(void);
static void MX_GPIO_Init(void);
static void MX_ADC1_Init(void);
/* USER CODE BEGIN PFP */

/* USER CODE END PFP */

/* Private user code ---------------------------------------------------------*/
/* USER CODE BEGIN 0 */

/* USER CODE END 0 */

/**
  * @brief  The application entry point.
  * @retval int
  */
int main(void)
{

  /* USER CODE BEGIN 1 */

  /* USER CODE END 1 */

  /* MCU Configuration--------------------------------------------------------*/

  /* Reset of all peripherals, Initializes the Flash interface and the Systick. */
  HAL_Init();

  /* USER CODE BEGIN Init */

  /* USER CODE END Init */

  /* Configure the system clock */
  SystemClock_Config();

  /* USER CODE BEGIN SysInit */

  /* USER CODE END SysInit */

  /* Initialize all configured peripherals */
  MX_GPIO_Init();
  MX_ADC1_Init();
  /* USER CODE BEGIN 2 */

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    //#1.启动常规序列
    HAL_ADC_Start(&hadc1);
    //#2.等待转换完成
    HAL_ADC_PollForConversion(&hadc1,HAL_MAX_DELAY);
    //#3.从结果寄存器获取结果，保存在dr�?
    uint32_t dr = HAL_ADC_GetValue(&hadc1);
    //#4.把结果转换成电压
    float voltage = dr * (3.3f - 0.0f) / 4095.0f;
    if(voltage > 1.5){
      HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_SET);
    }else{
      HAL_GPIO_WritePin(GPIOA,GPIO_PIN_9,GPIO_PIN_RESET);
    }
    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
  /* USER CODE END 3 */
}

/**
  * @brief System Clock Configuration
  * @retval None
  */
void SystemClock_Config(void)
{
  RCC_OscInitTypeDef RCC_OscInitStruct = {0};
  RCC_ClkInitTypeDef RCC_ClkInitStruct = {0};
  RCC_PeriphCLKInitTypeDef PeriphClkInit = {0};

  /** Initializes the RCC Oscillators according to the specified parameters
  * in the RCC_OscInitTypeDef structure.
  */
  RCC_OscInitStruct.OscillatorType = RCC_OSCILLATORTYPE_HSI;
  RCC_OscInitStruct.HSIState = RCC_HSI_ON;
  RCC_OscInitStruct.HSICalibrationValue = RCC_HSICALIBRATION_DEFAULT;
  RCC_OscInitStruct.PLL.PLLState = RCC_PLL_NONE;
  if (HAL_RCC_OscConfig(&RCC_OscInitStruct) != HAL_OK)
  {
    Error_Handler();
  }

  /** Initializes the CPU, AHB and APB buses clocks
  */
  RCC_ClkInitStruct.ClockType = RCC_CLOCKTYPE_HCLK|RCC_CLOCKTYPE_SYSCLK
                              |RCC_CLOCKTYPE_PCLK1|RCC_CLOCKTYPE_PCLK2;
  RCC_ClkInitStruct.SYSCLKSource = RCC_SYSCLKSOURCE_HSI;
  RCC_ClkInitStruct.AHBCLKDivider = RCC_SYSCLK_DIV1;
  RCC_ClkInitStruct.APB1CLKDivider = RCC_HCLK_DIV1;
  RCC_ClkInitStruct.APB2CLKDivider = RCC_HCLK_DIV1;

  if (HAL_RCC_ClockConfig(&RCC_ClkInitStruct, FLASH_LATENCY_0) != HAL_OK)
  {
    Error_Handler();
  }
  PeriphClkInit.PeriphClockSelection = RCC_PERIPHCLK_ADC;
  PeriphClkInit.AdcClockSelection = RCC_ADCPCLK2_DIV2;
  if (HAL_RCCEx_PeriphCLKConfig(&PeriphClkInit) != HAL_OK)
  {
    Error_Handler();
  }
}

/**
  * @brief ADC1 Initialization Function
  * @param None
  * @retval None
  */
static void MX_ADC1_Init(void)
{

  /* USER CODE BEGIN ADC1_Init 0 */

  /* USER CODE END ADC1_Init 0 */

  ADC_ChannelConfTypeDef sConfig = {0};

  /* USER CODE BEGIN ADC1_Init 1 */

  /* USER CODE END ADC1_Init 1 */

  /** Common config
  */
  hadc1.Instance = ADC1;
  hadc1.Init.ScanConvMode = ADC_SCAN_DISABLE;
  hadc1.Init.ContinuousConvMode = DISABLE;
  hadc1.Init.DiscontinuousConvMode = DISABLE;
  hadc1.Init.ExternalTrigConv = ADC_SOFTWARE_START;
  hadc1.Init.DataAlign = ADC_DATAALIGN_RIGHT;
  hadc1.Init.NbrOfConversion = 1;
  if (HAL_ADC_Init(&hadc1) != HAL_OK)
  {
    Error_Handler();
  }

  /** Configure Regular Channel
  */
  sConfig.Channel = ADC_CHANNEL_0;
  sConfig.Rank = ADC_REGULAR_RANK_1;
  sConfig.SamplingTime = ADC_SAMPLETIME_7CYCLES_5;
  if (HAL_ADC_ConfigChannel(&hadc1, &sConfig) != HAL_OK)
  {
    Error_Handler();
  }
  /* USER CODE BEGIN ADC1_Init 2 */

  /* USER CODE END ADC1_Init 2 */

}

/**
  * @brief GPIO Initialization Function
  * @param None
  * @retval None
  */
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};
/* USER CODE BEGIN MX_GPIO_Init_1 */
/* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOA_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIOA, GPIO_PIN_9, GPIO_PIN_RESET);

  /*Configure GPIO pin : PA9 */
  GPIO_InitStruct.Pin = GPIO_PIN_9;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIOA, &GPIO_InitStruct);

/* USER CODE BEGIN MX_GPIO_Init_2 */
/* USER CODE END MX_GPIO_Init_2 */
}

/* USER CODE BEGIN 4 */

/* USER CODE END 4 */

/**
  * @brief  This function is executed in case of error occurrence.
  * @retval None
  */
void Error_Handler(void)
{
  /* USER CODE BEGIN Error_Handler_Debug */
  /* User can add his own implementation to report the HAL error return state */
  __disable_irq();
  while (1)
  {
  }
  /* USER CODE END Error_Handler_Debug */
}

#ifdef  USE_FULL_ASSERT
/**
  * @brief  Reports the name of the source file and the source line number
  *         where the assert_param error has occurred.
  * @param  file: pointer to the source file name
  * @param  line: assert_param error line source number
  * @retval None
  */
void assert_failed(uint8_t *file, uint32_t line)
{
  /* USER CODE BEGIN 6 */
  /* User can add his own implementation to report the file name and line number,
     ex: printf("Wrong parameters value: file %s on line %d\r\n", file, line) */
  /* USER CODE END 6 */
}
#endif /* USE_FULL_ASSERT */

```

---

## 9.5 定时器触发实验

- 本教程已经接近尾声，恭喜你能够坚持到这一步，祝贺！

> 使用单片机内部的**ADC**，把模拟信号转换成数字信号，然后把转换的结果发送到电脑，最终在电脑的屏幕上看到结果曲线
>
> ![image](assets/image-20260830183001-6gbnraa.png)
>
> - 需要下载的软件：
>
>   [https://www.vofa.plus/downloads/](https://www.vofa.plus/downloads/)

---

- **实验原理图：**

  ![image](assets/image-20260830223501-t40xsxn.png)

---

- **接线图：**

  ![image](assets/image-20260830223720-6vqct8l.png)

---

### 一、CubeMX

1. 创建新项目：点击**System core - SYS - Debug - Serial Wire**
2. 配置 **ADC：** 勾选 **Analog - IN0**
3. 配置串口：点击 **USART1 - Mode - Asychoronous**

---

### 二、如何获得波形曲线？

- 使用单片机的ADC不断进行采样，本次取采样间隔 **1ms**

  ![image](assets/image-20260831014629-569ybo4.png)

  ---
- 在 **CubeMX** 中找到 **ADC1**

  - 打开 **ADC Regular ConversionMode**

    - 设置如下；

      ![image](assets/image-20260831020830-af9bs4l.png)
  - 我们已经知道 **ADC** 的外部触发有8个来源，分别是：

    - TIM1_CCx（x=1~3）
    - TIM2_CC2
    - **TIM3_TRGO**（**本次实验中用到，从模式控制器设置为主机Update，输出TRGO信号**）

      ![image](assets/image-20260831022252-mi7xkcr.png)
    - TIM4_CC4
    - EXTI15
    - 软件启动
  - 从而实现间隔 1ms 采样

    ![image](assets/image-20260831022416-9qq73vw.png)
- 为了每 **1ms** 获得一个脉冲，应找到 **TIM3**

  - 勾选 **Internal Clock，并找到下方的 Parameter Settings**
  - 时基单元 **Counter Settings** 设置参数如下：

    - **PSC - 填写7**

    - **Counter Mode - Up**
    - **Counter Period - 999**

    其余不必设置
  - **Trigger Output(TRGO) Parameter** 设置参数如下：

    - **Trigger Event Selection - Update Event**

    其余不必设置
- 到此为止，所有参数已经设置完毕

---

### 三、生成代码

- **Generate code 之后，打开 Keil：**

  - 在 **BEGIN&END 2** 之间 **；**
  - ```cpp
      /* USER CODE BEGIN 2 */
      HAL_TIM_Base_Start(&htim3); // 启动定时器3
      HAL_ADC_Start(&hadc1); // 启动ADC1
      /* USER CODE END 2 */
    ```
  - 在 **while 循环**内部

    ```cpp
      /* USER CODE BEGIN WHILE */
      while (1)
      {
    		// 1.等待转换结束
        HAL_ADC_PollForConversion(&hadc1, HAL_MAX_DELAY);
        
        // 2.读取转换结果
        uint32_t dr = HAL_ADC_GetValue(&hadc1);

        // 3.将结果转换为电压
        float voltage = (dr * 3.3f) / 4095.0f; // Assuming a 12-bit ADC and a reference voltage of 3.3V
        
        // 4.通过串口以波形方式发送出去(VOFA+要求)
        char buffer[32];

        sprintf(buffer,"%.3f\n",voltage);

        HAL_UART_Transmit(&huart1,(uint8_t *)buffer,strlen(buffer),HAL_MAX_DELAY);  

        /* USER CODE END WHILE */

    ```
  - 在文件约**第20行**处，**添加相关的库：**

    ```cpp
    /* Private includes ----------------------------------------------------------*/
    /* USER CODE BEGIN Includes */
    #include <stdio.h>
    #include <string.h>
    /* USER CODE END Includes */
    ```

---

### 四、VOFA+

- 打开 **VOFA+**

- ![image](assets/image-20260831024027-2ibqnae.png)

---

- 本段代码已经在上方代码中实现，即已经通过`sprintf()`转换为对应字符串格式
- 连接 **ST-LINK与串口USB，** 按照下图对 **VOFA+**  进行配置

- ![image](assets/image-20260831024427-a7e0yxc.png)

---

- 接着，将代码下载到单片机内部，点击左上角的蓝色圆圈，若其开始闪烁，说明通信已建立
- ![image](assets/image-20260831024920-2q4dao6.png)

- 如上图所示，将控件一栏中的波形图移到主屏幕

  右键找到 **填充 - 选择第一个选项**

  ![image](assets/image-20260831025042-ogvcv9v.png)
- 再次右键点击 **Y轴 - IO**

  完成后，改变光照强度，可以发现**波形开始变化**

  ![image](assets/image-20260831025140-lo493m9.png)

---

‍

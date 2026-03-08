不同的设备，譬如步进电机、无刷电机、串口摄像头，根据用途不同，使用的协议也有所不同，但是基础格式是相同的。

不同设备都推荐支持的两个基础协议是：设备信息查询 和 寄存器读写。

本文仅示范  Level 0 协议，Level 0 协议可以覆盖绝大多数应用。

使用 CDNET 的设备通常在上电后的一小段时间内，固定使用 115200 bps 通讯速率，其后切换为用户设定的速率。
若忘记设定的速率，可以在设备刚上电时，使用 115200 bps 和广播地址恢复与设备的连接。

## 协议格式

本协议是小端模式，串口为 8N1 配置，协议的格式如下：

![_cdnet_l0](https://github.com/user-attachments/assets/bdbc21de-5492-4736-a912-5aeb57096519)

#### 地址说明：

SRC\_MAC 是发送方地址，DST\_MAC 是接收方地址。

广播地址 ff 除外都是普通单播地址（如果有用到组播功能，可以指定任意普通地址为组播地址）。

本文所有示范，主机地址默认为 00, 设备地址默认为 fe.

回包的时候，原地址和目标地址会交换，如果是广播/组播包，回包的原地址为回复者的单播地址。

#### 长度说明：

LEN 指示其后的数据长度，范围为 2 ~ 253 字节，不包含结尾 CRC 字段。

#### 端口说明：

SRC_PORT 是源端口，DST_PORT 是目标端口。

原端口和目标端口的最高位都固定为 0（对应 Level 0 简化版通信）。

对于下发的命令：
 - 原端口为临时端口（默认 ≥ 0x40），每次都可以任意变化。  
  （为了降低协议开销，个别功能端口会根据临时端口的某些位的值选择不同行为，详见各功能端口的说明。）
 - 目标端口为功能端口（默认 < 0x40），详见各功能端口号的定义。

回包的时候，原端口和目标端口会交换。

从机主动上报事件时，相当于从机主动发命令给主机，主机通常不回包。

#### 端口数据：

PAYLOAD 为端口数据，长度为 0 ~ 251 字节（LEN - 2）。

#### CRC 校验：

校验算法为 Modbus CRC，包头也参与校验。


## 信息字符串查询 #01

字符串基础查询功能：往 01 功能端口写入一个空数据包，该端口回复的数据即为待查询的字符串。

完整命令和回复示范（M 为主机，S 为从机）：

![_p1](https://github.com/user-attachments/assets/9aadc511-9e6f-4f01-b9fc-cc970e43b286)

 - $\color{#58d68d}{①}$：原地址
 - $\color{#58d68d}{②}$：目标地址
 - $\color{#58d68d}{③}$：长度
 - $\color{#5dade2}{④}$：原端口
 - $\color{#5dade2}{⑤}$：目标端口
 - $\color{#58d68d}{⑥}$：CRC 校验
 - $\color{#af7ac5}{⑦}$：端口数据

回包的数据为一个字符串，譬如这里返回 `"M: cdstep; S: 6f0089000350523250333420; SW: v5.1"`，
字符串的十六进制数据为 $\texttt{\color{#af7ac5}{4d 3a 20 63 64 ... 2e 31}}$.  
（字串内容由厂商自己定义，这里 M 表示 model 型号，S 是序列号，SW 是软件版本。bootloader 模式下，cdstep 后面会增加 (bl) 以便上位机识别当前模式。）

本章节 `信息字符串查询` 的命令是否实现是可选的（推荐实现），用户也可以选择把版本等信息放在下一小节的寄存器列表中，以供主机查询。


## 寄存器读写 #05

和 Modbus 等常见协议一样，CDNET 也有类似的寄存器表，方便用户配置、控制，以及查询设备状态。

CDNET 的寄存器默认是真实的地址偏移，譬如 0x0124 地址有一个 uint32_t 类型的变量，那么 0x0124 ~ 0x0127 都属于这个变量。

寄存器读写的端口号是 05，CDNET payload 数据的定义如下：

```
read:     [0x00, offset_16, len_8] | return: [ret_8, data]
read_dft: [0x01, offset_16, len_8] | return: [ret_8, data]
write:    [0x20, offset_16, data]  | return: [ret_8]
write_nr: [0xa0, offset_16, data]  | no return
```

其中有 4 个子命令，分别为读寄存器当前值、读寄存器默认值、写寄存器、无回复写寄存器。

状态码 ret_8:
 - Bit 7: 置位表示存在全局报错
 - Bit 6: 置位表示存在全局报警
 - Bit [5:4]: 保留为 0
 - Bit [3:0]: 当前命令是否执行出错：
   * 0: 没有错误
   * 1: 读写错误


#### 读寄存器示范：

![_p5_read](https://github.com/user-attachments/assets/64e729b5-0b01-432a-bbef-3e09eb09a9a3)

 - $\color{#5dade2}{①}$：目标端口为功能端口 05
 - $\color{#af7ac5}{②}$：子命令 read
 - $\color{#af7ac5}{③}$：目标寄存器地址 0x0124
 - $\color{#af7ac5}{④}$：读取 4 个字节长度（也可以一次性读写多个寄存器）
 - $\color{#af7ac5}{⑤}$：0 表示没有错误发生
 - $\color{#af7ac5}{⑥}$：返回的寄存器的数据为 0x01020304

#### 写寄存器示范：

![_p5_write](https://github.com/user-attachments/assets/fff801f0-6af2-431b-b54b-91bf8d0ab9ad)

 - $\color{#af7ac5}{①}$：子命令 write
 - $\color{#af7ac5}{②}$：目标寄存器地址 0x0124
 - $\color{#af7ac5}{③}$：写入不定长度数据，此处数据为 0x01020304
 - $\color{#af7ac5}{④}$：0 表示没有错误发生

#### 寄存器列表示范：

不同设备的寄存器列表定义不同，不过开头基本相同，为设备地址设置、波特率、复位、保存配置等比较通用的操作。
具体设备可以查看具体文档，或者通过上位机软件查看寄存器定义，譬如步进电机的寄存器列表如下：

![_p5_gui](https://github.com/user-attachments/assets/d5ef8892-e7b2-4dfb-894e-2334d8b7e8f2)

譬如使步进电机运转，先执行一次电机上电（state 寄存器写 1）：

![_p5_eg1](https://github.com/user-attachments/assets/a8c07dae-6637-4131-8202-f1d67ba2f7d7)

再往 tp_pos 写入目标位置即可（tp 是梯形速度规划的缩写），譬如写入 0x01020304：

![_p5_eg2](https://github.com/user-attachments/assets/bfc8e9a3-0c29-4d77-a20b-4b64a04569d8)


## 寄存器快速读写 #06

对于电机控制等应用，我们需要频繁设置目标位置、速度、加速度等参数，不想每次命令都带寄存器地址，所以可以提前定义好快速读写的目标寄存器地址，然后只需要发送位置、速度等数据即可。

对于不需要高效率快速交换数据的其它应用，无需实现此功能。

快速读写的目标寄存器地址可以通过代码写死，或者通过上一小节的寄存器读写功能来提前配置（譬如上图 qxchg 相关配置，可以配置同时读写不连续的寄存器，qxchg 为 quick exchange 的缩写）。

寄存器快速读写 的端口号是 06，CDNET payload 数据的定义如下：

```
write:       [data_w]                        | return: [data_r]
write_multi: [data_w0, data_w1, data_w2 ...] | return: [data_r]
```

其中，write 为写入，内容为要写入的数据（支持不完整写入，譬如预定义了位置和速度，可以只写位置），返回提前定义好的要读取的数据，譬如返回错误状态寄存器、编码器位置、母线电压等数据（如果命令本身出错返回空包）。  
write_multi 为多轴数据合并写入，每个设备从预先定义好的偏移和长度取出自己的数据，取出的数据和 write 的定义相同，返回数据定义也相同。  

原端口号：
 - Bit 4: 命令类型 (0 = write, 1 = write\_multi)
 - Bit 3: 为 1 命令不回复


#### 单轴目标位置和速度设定命令示范：

![_p6_write](https://github.com/user-attachments/assets/6dd6ab90-5431-4887-a4c2-d46722d92da7)

 - $\color{#5dade2}{①}$：目标端口为功能端口 06
 - $\color{#af7ac5}{②}$：写入位置 0x00020000
 - $\color{#af7ac5}{③}$：写入速度 0x00010000
 - $\color{#af7ac5}{④}$：返回电机错误标志（该字段也是普通可以配置的内容，不是必选）
 - $\color{#af7ac5}{⑤}$：真实位置 0x00020042
 - $\color{#af7ac5}{⑥}$：真实速度 0x00010087

#### 多轴目标位置和速度设定命令示范：

![_p6_write_multi](https://github.com/user-attachments/assets/ba32ba53-3e2e-4611-af70-f38e45505f30)

 - $\color{#58d68d}{①}$：目标地址为广播地址或组播地址（广播地址固定为 0xff, 可以指定其它任意地址为组播地址）
 - $\color{#5dade2}{②}$：原端口号 bit4 为 1 时, 数据包为含多轴数据的 write_multi 命令
 - $\color{#af7ac5}{③}$：第一个轴的目标位置和目标速度
 - $\color{#af7ac5}{④}$：第二个轴的目标位置和目标速度
 - $\color{#af7ac5}{⑤⑥⑦}$：返回内容和单轴数据包相同（回复都是单播地址，示范中的两个轴的地址分别为 0x01 和 0x02）


## IAP 固件升级 #08

Flash 操作的 端口号是 08，CDNET payload 数据的定义如下：

```
erase:    [0x2f, addr_32, len_32] | return: [ret_8]
write:    [0x20, addr_32, data]   | return: [ret_8]
write_nr: [0xa0, addr_32, data]   | no return
read:     [0x00, addr_32, len_8]  | return: [ret_8, data]
cal_crc:  [0x10, addr_32, len_32] | return: [ret_8, crc_16] # modbus crc
```

有 5 个子命令，分别是擦除、写入、无回复写入、读取、和校验。

其中校验接口可以不实现，可以通过读出全部数据比对来做校验，速度慢一些。

这里操作的地址是 flash 真实地址，除了固件升级，此命令还可以用来读写 flash 中的配置表等数据。

此命涉及的 flash 数据可以是非加密的，也可以是加密过的。

状态码 ret_8:
 - Bit 7: 置位表示存在全局报错
 - Bit 6: 置位表示存在全局报警
 - Bit [5:4]: 保留为 0
 - Bit [3:0]: 当前命令是否执行出错：
   * 0: 没有错误
   * 1: 擦写错误

通常，bootloader 和 app 固件都支持该协议，可以在 bootloader 状态下升级 app，或者是在 app 状态下升级 bootloader.  
可以通过往 reboot 寄存器写 1 指定进入 bootloader（写 2 进入 app）。也可以在刚上电的时候，往 keep_bl 寄存器写 1 让设备停留在 bootloader 模式。  
当前模式可以通过 `信息字符串查询` 命令查询。

#### 擦除命令示范：

![_p8_erase](https://github.com/user-attachments/assets/6b31084d-8f05-4dce-8210-f27e689c0080)

 - $\color{#5dade2}{①}$：目标端口为功能端口 08
 - $\color{#af7ac5}{②}$：子命令擦除
 - $\color{#af7ac5}{③}$：擦除地址 0x08006000
 - $\color{#af7ac5}{④}$：长度 0x00000800 (2 KB)
 - $\color{#af7ac5}{⑤}$：0 表示没有错误发生

#### 写数据示范：

![_p8_write](https://github.com/user-attachments/assets/754e10fe-bc11-4765-a6c1-3943e8a8fa52)

 - $\color{#af7ac5}{①}$：子命令写数据
 - $\color{#af7ac5}{②}$：写地址 0x08006000
 - $\color{#af7ac5}{③}$：写入 0x01 ~ 0x08 共 8 字节数据（IAP 升级通常读写 128 字节）
 - $\color{#af7ac5}{④}$：0 表示没有错误发生

#### 读数据示范：

![_p8_read](https://github.com/user-attachments/assets/1b34fe54-05fe-4cef-895c-2c7d9baf268f)

 - $\color{#af7ac5}{①}$：子命令读数据
 - $\color{#af7ac5}{②}$：读地址 0x08006000
 - $\color{#af7ac5}{③}$：读数据长度
 - $\color{#af7ac5}{④}$：0 表示没有错误发生
 - $\color{#af7ac5}{⑤}$：读到 0x01 ~ 0x08 共 8 字节数据

#### 读 CRC 校验示范：

![_p8_crc](https://github.com/user-attachments/assets/797867b1-c005-4adb-8bbc-67378a4d0f3f)

 - $\color{#af7ac5}{①}$：子命令 crc 校验
 - $\color{#af7ac5}{②}$：校验地址 0x08006000
 - $\color{#af7ac5}{③}$：校验数据长度
 - $\color{#af7ac5}{④}$：0 表示没有错误发生
 - $\color{#af7ac5}{⑤}$：校验值，数据 `01 02 03 04 05 06 07 08` 的 crc 为 0xcfb0


## 调试打印 #09

设备装好外壳通常不方便使用 串口打印 或者 JTAG 调试，此时可以通过用户串口进行打印调试，用户程序需要不被此信息干扰，否则应该关闭此功能（dbg_en 寄存器写 0）。  
（也可以在用户主控和目标设备之间加一个过滤器，打印消息可以过滤并转发到另一台调试设备。）

#### 打印调试上报示范：

![_p9_dbg](https://github.com/user-attachments/assets/82197f80-54a1-4afe-a931-45760b67046d)

 - $\color{#5dade2}{①}$：目标端口为功能端口 09
 - $\color{#af7ac5}{②}$：上报 `"D: adc cali: ab 1665 1568, ca 1608 1664, cb 1608 1568"` 这样一个字符串，字符串的十六进制数据为 $\texttt{\color{#af7ac5}{44 3a 20 61 ... 36 38}}$.


## 波形调试 #0a

除了调试打印，我们往往还要显示波形数据，以调试电机三环等参数。

波形调试 的目标端口号为 0x0a, CDNET payload 数据定义如下：

```
report type 0: [x, d1,d2,d3, d1,d2,d3 ...]
report type 1: [x,d1,d2,d3, x,d1,d2,d3 ...]
```

原端口号低 4 位存放波形号 index，譬如 0 号波形是电流环数据，1 号波形是速度环相关的数据，对应上位机不同的波形窗口。

x 是时间标号，对应波形图的 x 时间轴数据，譬如电流环周期 20KHz，每个电流环周期 x 加 1.

 - Type 0 用于固定周期的波形，譬如下面的示范，由于周期固定，所以一个数据包只需要在开头存放一个 x 数据，对应第一组数据的 x 值，后续数据按照固定间隔值推算 x 值。  
 - Type 1 用于非固定周期的上报，每组数据都要在开头加一个单独的 x 值。

当前数据为 type 0 还是 1，以及每组数据的定义等，都是在上位机进行配置和指定，命令本身不包含这些信息。  
上报数据来源可以在 MCU 代码中写死，或者通过寄存器读写来配置。


#### 连续上报两个 type 0 数据包示范：

![_pa_plot](https://github.com/user-attachments/assets/763ecf3f-1c98-433a-ad72-d33e78f64fbc)

 - $\color{#5dade2}{①}$：原端口号低 4 位存放波形号 index, 此例 index 为 0
 - $\color{#5dade2}{②}$：目标端口为功能端口 0a
 - $\color{#af7ac5}{③}$：x 值是 uint16_t 型的数据，此例每组数据之间 x 值差值为 2
 - $\color{#af7ac5}{④⑤⑥}$：每组中有两个数据，第一个数据为 int32_t 型，譬如表示当前位置，第二个数据为 uint8_t 型，譬如表示某个电压值

那么以上两个数据包，总共包含 6 组数据，列为表格如下：  
（为了方便演示，命令中的数据组比较少。）

| 波形时间轴 x | 位置           | 电压 |
|------------|---------------|------|
| 0x0002     | 0x01020304    | 0x24 |
| 0x0004     | 0x01020305    | 0x22 |
| 0x0006     | 0x01020306    | 0x21 |
| 0x0008     | 0x01020307    | 0x20 |
| 0x000a     | 0x01020309    | 0x1f |
| 0x000c     | 0x0102030a    | 0x1e |


## CDCAM 图片上报格式 #10

图片上报 的目标端口号为 0x10, CDNET payload 数据的定义如下：  
（0x10 及之后的端口通常为不同应用的特定协议，同一个端口号对于不同类型设备定义也可不同，小于 0x10 的端口为较为通用的协议。）

```
report: [data]
```

原端口号的格式：
 - [5:4]: FRAGMENT: 00: 保留, 01: 首包, 10: 中间包, 11: 尾包
 - [3:0]: cnt, 对应第一个分包为 0，后续分包每次加 1.

主机按顺序，把接收到的一个首包、多个中间包、一个尾包的 data 拼接起来，即为一张 jpg 图片（或其它图片格式）。

寄存器 `capture` 写 1 返回单张 jpg 图片，写 255 连续返回 jpg 图片，再次写 0 停止返回新图。

#### 图片文件上报示范：

![_p10_pic](https://github.com/user-attachments/assets/16dae1e2-1cda-4eff-92d5-7dad7a521155)

 - $\color{#5dade2}{①}$：原端口
 - $\color{#5dade2}{②}$：目标端口为功能端口 0x10
 - $\color{#af7ac5}{③}$：jpg 等图片文件内容

## 更多资料

CDNET-协议中文版：https://github.com/dukelec/cdnet/wiki/CDNET-协议中文版  
CDBUS 协议：https://cdbus.org


<!--
$\texttt{TX:}$
$\texttt{\color{#58d68d}{00 fe 02} \{ }
\color{#5dade2}{40 01} \{ }
\color{#58d68d}{44 28}}$
-->

<!-- p style="font-family:monospace;">
<span style="color:#58d68d;">00 fe 02</span>&nbsp;
<span style="color:#5dade2;">40 01</span>&nbsp;
<span style="color:#58d68d;">44 28</span>
</p -->
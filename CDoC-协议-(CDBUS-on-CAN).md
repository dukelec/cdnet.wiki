Rev2.0

## 1. 简述

CDoC 是将 CDBUS 帧承载于 CAN / CAN FD 总线上的映射规范，CDBUS 之上的各种上层协议均可通过 CDoC 传输。  
本文以 CDNET L0 为例说明：CDNET 帧头中的地址等字段映射到 CAN 的 29 位扩展 ID，端口及其后的数据放入 CAN 数据区（不分包时源端口也映射到 ID），详见第 2 章。  
各功能端口的定义与 CDNET 完全一致，请另行参考 CDNET 协议文档。

CDoC 的主要特点：

- 同时支持 CAN 2.0 和 CAN FD；
- 只使用扩展数据帧（29 位 ID），忽略远程帧；
- 分包功能可选：单帧放不下的数据包可拆分为多帧传输。

本文所有示范，主机地址默认为 `00`, 设备地址默认为 `fe`. 


## 2. CDNET 到 CDoC 的映射

CDNET 串口帧与 CDoC 帧的对应关系如下图所示（FRAG = 0，不分包）：

<img width="748" height="227" alt="_can_map" src="https://github.com/user-attachments/assets/ff7ee541-4550-4766-acdf-22424b075d2b" />

- SRC_MAC、DST_MAC 映射到 CAN ID 的 bit[27:12]；
- SRC_PORT 映射到 CAN ID 的 bit[11:4]；
- DST_PORT 以及其后的 PAYLOAD 原样放入 CAN 数据区；
- LEN 字段舍弃：数据长度由 CAN 帧的 DLC 与 PAD_LEN 共同确定；
- CRC 字段舍弃：CAN 总线本身自带 CRC 校验；
- FRAG 不分包时固定为 0；
- PAD_LEN 使用 CAN 2.0 而非 CAN FD 时固定为 0，数据区也没有 PADDING。

分包传输时（FRAG = 1）的映射如下图：ID 中 SRC_PORT 的位置改为分包状态字符 FRAG_ST，CAN 数据区为从 SRC_PORT 开始的完整 CDBUS payload 按帧切分后的一段，只有尾包带 PADDING，详见第 3 章。

<img width="748" height="295" alt="_can_map_frag" src="https://github.com/user-attachments/assets/ed1186ee-ba33-4521-b8a7-89167f9f8bae" />


回包规则与 CDNET 相同：源地址与目标地址互换，源端口与目标端口互换。


### 2.1 CAN ID 定义

总共 29 位 ID 按顺序划分为 `[1-bit, 8-bit, 8-bit, 8-bit, 4-bit]` 共 5 个字段：

- **FRAG**: bit[28]，是否分包传输：0 不分包，1 分包。
- **SRC_MAC**: bit[27:20]，CDNET 的源地址，与串口帧中的同名字段一致。
- **DST_MAC**: bit[19:12]，CDNET 的目标地址，`ff` 为广播地址。
- **SRC_PORT / FRAG_ST**: bit[11:4]，其含义由 FRAG 位决定：
  - FRAG 为 0（不分包）：此字段为 CDNET 的源端口，即 CDBUS payload 的第 1 字节；
  - FRAG 为 1（分包）：此字段为分包状态字符 FRAG_ST，详见下一章。
- **PAD_LEN**: bit[3:0]，数据尾部的 padding 字节数。CAN 2.0 固定为 0；CAN FD 的数据长度只能取 0 ~ 8、12、16、20、24、32、48、64 这些值，当有效数据长度不满足时，需在尾部补 0 至最近的合法长度，并用 PAD_LEN 指示补了多少字节，接收方据此丢弃尾部无用数据。


### 2.2 数据区

CAN 数据区的内容取决于 FRAG 位：

- FRAG = 0（不分包）：数据区为 CDBUS payload 去掉第 1 字节（SRC_PORT）后的剩余数据，即 DST_PORT + 端口数据，之后是 PAD_LEN 个字节的 PADDING（如有）；
- FRAG = 1（分包）：数据区为完整 CDBUS payload（SRC_PORT + DST_PORT + 端口数据）按帧切分后的一段，只有尾包带 PADDING，详见第 3 章。

因此不分包时每帧可携带的端口数据最多为 7 字节（CAN 2.0）或 63 字节（CAN FD）；超出时必须使用分包传输。


### 2.3 示范：读寄存器

以读寄存器命令为例（功能端口 05，读取地址 0x0124 的 4 个字节），对应的 CDNET 串口帧为 `00 fe 06 40 05 00 24 01 04 [CRC]`, 映射为 CDoC 后如下（M 为主机，S 为从机，竖线左侧为 CAN ID 的 5 个字段，右侧为 CAN 数据区）。由于 ID 各字段均按半字节对齐，把 ID 写成 8 位十六进制数即可直接读出各字段，例如 `0x000fe400` 即 FRAG = 0、SRC_MAC = 00、DST_MAC = fe、SRC_PORT = 40、PAD_LEN = 0：

<img width="748" height="151" alt="_eg_read" src="https://github.com/user-attachments/assets/4fd108b1-af7f-4a1a-a2e2-940ec5d95b6a" />

- $\color{#f5b041}{①}$ : FRAG 为 0，不分包
- $\color{#58d68d}{②}$ : 源地址 `00`（主机）
- $\color{#58d68d}{③}$ : 目标地址 `fe`（设备）
- $\color{#5dade2}{④}$ : 源端口，临时端口 `40`
- $\color{#f5b041}{⑤}$ : PAD_LEN 为 0，无 padding
- $\color{#5dade2}{⑥}$ : 目标端口，功能端口 `05`（寄存器读写）
- $\color{#af7ac5}{⑦}$ : 端口数据：子命令 read、寄存器地址 0x0124、长度 4
- $\color{#af7ac5}{⑧}$ : 回包状态码，0 表示没有错误
- $\color{#af7ac5}{⑨}$ : 返回的寄存器数据为 0x01020304

回包时地址与端口互换：ID 中源地址为 `fe`，目标地址为 `00`，源端口为功能端口 `05`，数据区第 1 字节为目标端口 `40`。


### 2.4 示范：CAN FD 的 padding

同样读取地址 0x0124，但一次读取 8 个字节。回包的数据区为 `40 00` 加 8 字节寄存器数据，共 10 字节，在 CAN FD 下需要补至 12 字节：

<img width="748" height="151" alt="_eg_canfd" src="https://github.com/user-attachments/assets/35c55af2-813e-4681-bce0-8fc4ae9875ac" />

- $\color{#af7ac5}{①}$ : 读取长度 8
- $\color{#f5b041}{②}$ : PAD_LEN 为 2，指示尾部有 2 字节 padding
- $\color{#af7ac5}{③}$ : 返回的 8 字节寄存器数据
- $\color{#f5b041}{④}$ : 2 字节 padding，接收方应丢弃

若使用 CAN 2.0，此回包无法放入单帧，则需要分包传输，见下一章示范。


## 3. 分包传输

当 CDBUS payload（含 SRC_PORT、DST_PORT）超过单帧容量，即 CDNET 的 LEN 大于 9（CAN 2.0）或 65（CAN FD）时，可将其拆分为多帧传输。分包功能为可选支持，不支持分包的设备只能收发单帧能容纳的数据包。

分包传输时 FRAG 位置 1，ID 中原来 SRC_PORT 的位置改为分包状态字符 FRAG_ST；CAN 数据区为 CDBUS payload 从 SRC_PORT 开始的完整数据，依次切分为每帧最多 8 字节（CAN 2.0）或 64 字节（CAN FD），只有最后一帧可以带 padding：

<img width="748" height="242" alt="_can_frag" src="https://github.com/user-attachments/assets/e85bd720-c6c5-4c33-8f84-69fc12b75b20" />

同一个数据包的所有分包，其 SRC_MAC 与 DST_MAC 相同，接收方以此区分不同发送方的分包。


### 3.1 分包状态字符 FRAG_ST

<img width="748" height="98" alt="_frag_st" src="https://github.com/user-attachments/assets/2476cd1e-39c9-4490-b05e-d62d185438e9" />

- bit[7:6]: 预留，固定为 0
- bit[5:4] TYPE: 分包类型
  - 00: 首包
  - 01: 中间包
  - 10: 尾包
  - 11: 主动取消传输（可选支持）
- bit[3:0] CNT: 自增计数，每发一包加 1（模 16），首包不要求从 0 开始

接收方若发现 CNT 不连续、数据包过大或暂时无法接收，直接丢弃该数据包，不作回复；由上层协议通过超时重发等方式处理。按半字节阅读 FRAG_ST 时，高位即分包类型，低位即计数，例如 `00 11 12 23` 表示首包、中间包（CNT 1、2）、尾包（CNT 3）。


### 3.2 示范：CAN 2.0 分包

沿用上一章读取 8 字节寄存器的例子，在 CAN 2.0 下回包的 CDBUS payload 共 11 字节，需拆分为 8 + 3 两帧：

```
05 40 00 08 07 06 05 04 03 02 01
```

<img width="748" height="212" alt="_eg_frag" src="https://github.com/user-attachments/assets/99186fa5-b92e-476d-8f3c-ce7f48b974f4" />


- $\color{#f5b041}{①}$ : FRAG 为 1，分包传输
- $\color{#f5b041}{②}$ : 首包 FRAG_ST 为 `00`：类型为首包，CNT 为 0
- $\color{#5dade2}{③}$ : 分包时数据区从 SRC_PORT 开始：源端口 `05`、目标端口 `40`
- $\color{#f5b041}{④}$ : 尾包 FRAG_ST 为 `21`：类型为尾包，CNT 加 1 为 1
- $\color{#f5b041}{⑤}$ : CAN 2.0 的 PAD_LEN 固定为 0
- $\color{#af7ac5}{⑥}$ : 剩余 3 字节数据

接收方拼接两帧数据区后，即得到与 CDNET 串口帧相同的 payload，LEN 为 11。

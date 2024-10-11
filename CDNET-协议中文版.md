# CDNET：面向 CDBUS 的可选高层协议

协议状态: 稳定 [版本 v1.0]

CDBUS 包含 CDNET 数据包的帧格式如下：  
`[src, dst, len] + [CDNET package] + [crc_l, crc_h]`  
`[src, dst, len] + [CDNET header, payload] + [crc_l, crc_h]`

## CDNET Levels

CDNET 协议提供两个级别，由协议头的第一个字节的第 7 位决定：

| Bit7 | DESCRIPTION            |
|------|------------------------|
| 0    | Level 0: 简化版通信      |
| 1    | Level 1: 标准版通信      |

根据需要，您可以选择一个或多个 levels 应用于您的程序。

CDNET 是小端模式的。

## Level 0 格式

### 请求
单字节头：

| 位段   | 描述     |
|-------- |-----------------|
| [7]     | 总是 0：Level 0 |
| [6]     | 总是 0：表示请求    |
| [5:0]   | dst_port，范围 0 ~ 0x3f |

备注：端口类似于 UDP 端口，也可以看作是命令号。

### 回复
单字节头：

| 位段   | 描述     |
|-------- |-----------------|
| [7]     | 总是 0：Level 0 |
| [6]     | 总是 1：表示回复    |
| [5:0]   | 第一个 payload 字节的低位 |

第一个 payload 字节省略了位 [7:6]，它们本来应该是 `b10`。

例如：头部 `0x42` 意味着 payload 首字节为 `0x82`。

## Level 1 格式

头部的第一个字节：

| 位段   | 描述     |
|-------- |-----------------|
| [7]     | 总是 1          |
| [5]     | MULTI_NET       |
| [4]     | MULTICAST       |
| [2:1]   | PORT_SIZE       |
| [6][3][0] | _保留为 0_     |

### MULTI_NET & MULTICAST

| MULTI_NET | MULTICAST | 描述                                                    |
|-----------|-----------|----------------------------------------------------------------|
| 0         | 0         | 本地网络：追加 0 字节                                           |
| 0         | 1         | 本地网络多播：追加 2 字节 `[mh, ml]`                             |
| 1         | 0         | 跨网络：追加 4 字节 `[src_net, src_mac, dst_net, dst_mac]`       |
| 1         | 1         | 跨网络多播：追加 4 字节 `[src_net, src_mac, mh, ml]`             |

备注：
 - mh + ml：多播 ID，ml 映射到 mac 层的多播地址（h：高字节，l：低字节）；
 - 可以简单地使用 MULTI_NET = 0 和 MULTICAST = 0 用于本地网络的多播和广播。
 - MULTI_NET 和 MULTICAST 的实现是可选的。

### PORT_SIZE:

| Bit2 | Bit1 | SRC_PORT      | DST_PORT      |
|------|------|---------------|---------------|
| 0    | 0    | 默认端口        | 1 字节         |
| 0    | 1    | 1 字节         | 默认端口      |
| 1    | 0    | 1 字节         | 1 字节         |
| 1    | 1    | 2 字节         | 2 字节         |

备注：
 - 默认端口为 `0xcdcd`，符合约定且不占用空间。
 - 先追加 `src_port` 字节，后追加 `dst_port` 字节。
 - 2 字节端口的实现是可选的。

## Payload 第一个字节的推荐定义

对于请求和报告，第一个字节的定义如下：

| 位段   | 描述     |
|-------- |----------------------------|
| [7]     | is_reply，总是 0           |
| [6]     | not_reply（不要回复）       |
| [5:0]   | 子命令                     |

对于回复，第一个字节的定义如下：

| 位段   | 描述     |
|-------- |----------------------------|
| [7]     | is_reply，总是 1           |
| [6:0]   | 状态，0 表示无错误         |


## 端口分配建议

建议将端口 0 到 0xf 用于一般目的。
具体而言，端口 1 用于设备信息查询。  
虽然此范围中的所有端口都是可选的，但建议实现端口 1 的基本功能（读取 device_info）。

### 端口 1

提供设备信息。

```
数据类型:
 - mac_start 和 mac_end: uint8_t
 - max_time: uint16_t (单位毫秒)
 - "string": 变长字符串，包含空字符串 (字串不含 '\0' 结尾)


读取 device_info 字符串:
  写入 [0x00]
  返回 [0x80, "device_info"]

使用过滤器搜索设备 (为了处理 mac 地址冲突):
  写入 [0x10, max_time, mac_start, mac_end, "string"]
  返回 [0x80, "device_info"] 等待一个随机时间且满足以下两个条件才返回，随机时间范围为 [0, max_time]
    当 "device_info" 字符串内包含 "string" (空字符也当作包含)
    当前本机 mac 地址在此返回内 [mac_start, mac_end] (首尾也包含)
  其它情形不返回
    并且拒绝执行后续任何修改 mac 地址（或保存配置）的命令
```
`device_info` 的示例：  
  `M: model; S: serial id; HW: hardware version; SW: software version` ...  

内容顺序不做要求，建议内容至少包含 model 型号。



## CDNET 字符串地址格式

```
           localhost      local link     unique local    multicast
            10:00:00
level0:                    00:NN:MM
level1:                    80:NN:MM        a0:NN:MM       f0:MH:ML
```

备注：
  - NN: net_id, MM: mac_addr, MH+ML: multicast_id (H: 高位字节, L: 低位字节)。
  - 该字符串地址类似 IPv6 的地址。


## 示例

请求设备 info 字符串：  
（本地网络、请求方 mac 地址: `0x0c`、目标 mac 地址: `0x0d`）

返回设备 info 字符串示范：`"M: c1; S: 1234"`,
该字符串用十六进制表示：`[0x4d, 0x3a, 0x20, 0x63, 0x31, 0x3b, 0x20, 0x53, 0x3a, 0x20, 0x31, 0x32, 0x33, 0x34]`.

Level 0 格式:
 * 请求:
   - CDNET socket: `[00:00:0c]:0xcdcd` -> `[00:00:0d]:1`: `0x00`
   - CDNET packet: `[0x01,  0x00]` (`dst_port`: `0x01`)
   - CDBUS frame: `[0x0c, 0x0d, 0x02,  0x01, 0x00,  crc_l, crc_h]`
 * 回复:
   - CDNET socket: `[00:00:0d]:1` -> `[00:00:0c]:0xcdcd`: `0x80` + `"M: c1; S: 1234"`
   - CDNET packet: `[0x40, 0x4d, 0x3a, 0x20 ... 0x34]` (第一个 `0x40` 包含的首个 payload 字节为 `0x80`)
   - CDBUS frame: `[0x0d, 0x0c, 0x0f,  0x40, 0x4d, 0x3a, 0x20 ... 0x34,  crc_l, crc_h]`

Level 1 格式:
 * 请求:
   - CDNET socket: `[80:00:0c]:0xcdcd` -> `[80:00:0d]:1`: `0x00`
   - CDNET packet: `[0x80, 0x01,  0x00]` (`src_port`: 默认端口, `dst_port`: `0x01`)
   - CDBUS frame: `[0x0c, 0x0d, 0x03,  0x80, 0x01, 0x00,  crc_l, crc_h]`
 * 回复:
   - CDNET socket: `[80:00:0d]:1` -> `[80:00:0c]:0xcdcd`: `0x80` + `"M: c1; S: 1234"`
   - CDNET packet: `[0x82, 0x01,  0x80, 0x4d, 0x3a, 0x20 ... 0x34]` (`src_port`: `0x01`, `dst_port`: 默认端口)
   - CDBUS frame: `[0x0d, 0x0c, 0x11,  0x82, 0x01, 0x80, 0x4d, 0x3a, 0x20 ... 0x34,  crc_l, crc_h]`



### 序列 和 流控

用于传输大数据，例如在 `cdcam` 项目中传输 jpg 图像时，子命令定义如下：

```
[5:4] FRAGMENT: 00: 不分包, 01: 首包, 10: 中间包, 11: 尾包, [3:0]: cnt
```

此处的 cnt 值对应第一个分包为 0，后续分包每次加 1.

如果需要流控，可以每 12 个包做为一组传输，每组仅最后一个数据包的 not_reply 为 0
首先传输 2 组数据包，等接收到针对第一组的最后一个数据包的回复，再继续追加一组数据包。

对于没有定义类似上述 cnt 的子命令，如果想实现命令的唯一性，譬如确保某个命令只能执行一次，还可以通过多个原端口号轮流发命令来实现。

这样当某个命令没有回复，重新发送该命令，接收方端口判断接收到命令的原端口号是否和上一条命令相同，相同的话就不重复执行。

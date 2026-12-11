# 【MT7628】便携式无线 WiFi 放大器

> **作者声明**
>
> 本仓库是该开源硬件项目的 GitHub 文档仓库,完整 EDA 工程文件托管在[嘉立创开源硬件平台](https://oshwhub.com/ssj1322320585/portable-wireless-amplifier)。
> 项目本着分享精神开源,仅供学习交流与硬件参考;若你参考本设计、修改或进行二次开发,请在你的项目说明中附上以下原始链接,尊重原作者劳动成果:
>
> - 原始 GitHub 仓库:<https://github.com/shesongjiang/mt7628-portable-wifi-amplifier>
> - 立创开源项目:<https://oshwhub.com/ssj1322320585/portable-wireless-amplifier>
>
> 如有疑问、交流或合作意向,请联系作者邮箱:1322320585@qq.com

> **立创开源平台项目地址(含完整 EDA 工程、附件资料):**
> <https://oshwhub.com/ssj1322320585/portable-wireless-amplifier>

基于 MT7628N 开发的 WiFi 放大器,PCBA 适配小米 WiFi 放大器。

## 项目功能

通过中继 WiFi 实现放大 WiFi 信号。

## 项目参数

| 项目 | 参数 |
| --- | --- |
| 处理器 | MT7628 |
| ROM | 2MB Nor Flash |
| 内存 | 内置 8MB DDR1 |
| 2.4G WiFi | 2×2(最高速率 300Mbps) |
| 天线 | 外置全向高增益天线 2 根(2.4G 最大增益 3dBi) |

### 指示灯状态

- 蓝灯常亮:正常工作
- 蓝灯闪烁:正在升级
- 黄灯常亮:正在启动
- 黄灯闪烁:等待初始化
- 红灯闪烁:硬件故障

### 重置孔

按压超过 5 秒,恢复出厂设置。

## 原理解析(硬件说明)

本项目由以下部分组成:电源部分、主控部分、LED 灯部分。使用 220V 转 5V 模块。

![](images/34b52193cefc448a8a5d77fd31d8d6ca.jpg)
![](images/b364f96f895c44379c1ce3c486577fb1.jpg)
![](images/835235b029824fc3b51cb7f64316c75f.jpg)
![](images/9fc3998d221247deb2dad867d90c72cf.jpg)
![](images/fcdbc68efcfa4086835152531a5f56bf.jpg)

### 电源电路

5V 转 3.3V 电路:

![](images/76322dcce6344a24bc7fbd3f1885fd3d.png)
![](images/38ff6340a4aa44dba9c114dc4199d6b1.png)

### LED 电路

LED 灯,同步小米 WiFi PRO 的指示灯:

![](images/f6f1aa09d06b4abcb9bd8655f28b996d.png)
![](images/1161d021c4fe4b37925a373d78dc8763.jpg)
![](images/66df84a2557f4b76b90d79c4b27577b0.jpg)
![](images/01c6fe68307c40d1807eab1f4e2d5c1b.jpg)
![](images/f2b19621db974fbfba1f6933a7db024d.jpg)
![](images/02ce724b51c54f869c469a01eeb2c8a9.jpg)
![](images/67ee57b4254c4f7b92c22be31f210908.jpg)

## 软件代码

百度网盘:<https://pan.baidu.com/s/1bTMgy8n5r4hvbZ6jxq_vPg> (提取码: yx3t)

所有的资料都在网盘,可自行编译,附件带上模块资料。

## 注意事项

- 220V 模块要使用电流 1A 的。
- 有其他问题可交流咨询:569495436

![](images/41e6e1ab0a6045c1b3336be3c2e9bc6e.png)

## 工程文件

完整的嘉立创 EDA 工程(SCH/PCB/BOM 等)请在立创开源平台项目页登录后查看并下载:

<https://oshwhub.com/ssj1322320585/portable-wireless-amplifier>

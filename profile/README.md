# 搬瓦工怎么样：搬瓦工是什么、适合谁，测试机实测评测

**搬瓦工怎么样：洛杉矶普通线路的入门款到国内三网平均 184～208 毫秒，晚高峰实测没有丢包，CPU 和硬盘够建站、学 Linux 用；想要更低的延迟、晚上更稳，选 CN2 GIA 或香港、日本机房。** 下面是 2026 年在一台搬瓦工测试机上实测的结果：ITDOG 全国 289 个检测点、跑分、重启和下载。还没买的，[40G CN2 GIA-E](https://www.bwg-cn88.com/9.html?f=gh-review)（$89.99/季）是我们拿不准时的首选。

**目录**：[**在售套餐和价格**](#在售套餐拿不准就选线路优先的那款) · [搬瓦工是什么](#搬瓦工是什么美国的-vps-品牌自带-kiwivm-面板) · [适合谁](#搬瓦工适合谁建站学-linux-的人) · [国内延迟](#搬瓦工国内延迟itdog-全国-289-个检测点实测) · [跑分](#搬瓦工跑分cpu内存硬盘) · [重启和下载](#重启重装和下载日常用起来多快) · [优点和缺点](#搬瓦工的优点和缺点) · [测试脚本](#测试脚本自己的-vps-也能一条命令跑) · [常见问题](#常见问题)

## 在售套餐：拿不准就选线路优先的那款

> [!TIP]
> **拿不准就选线路优先的 40G CN2 GIA-E：CN2 GIA 线路，晚高峰也稳，多个机房能免费换。** 价格优先选 40G KVM PROMO（年付 $99.99，和测试机同一系列的普通线路）；配置优先选 80G KVM PROMO（4 GB 内存，月付 $19.99）。

<!-- 推荐套餐三张卡：由 businesses/bwg/github/cards.py 生成，改内容改 cards.json -->
<table>
<thead>
<tr><th width="400" align="center">价格优先</th><th width="400" align="center">⭐ 线路优先 · 推荐</th><th width="400" align="center">配置优先</th></tr>
</thead>
<tbody>
<tr><td align="center">40G KVM PROMO</td><td align="center"><b>40G CN2 GIA-E</b></td><td align="center">80G KVM PROMO</td></tr>
<tr><td align="center">$52.99&nbsp;/&nbsp;半年</td><td align="center"><b>$89.99&nbsp;/&nbsp;季</b></td><td align="center">$19.99&nbsp;/&nbsp;月</td></tr>
<tr><td align="center">2 GB 内存 · 40 GB 硬盘</td><td align="center"><b>2 GB 内存 · 40 GB 硬盘</b></td><td align="center">4 GB 内存 · 80 GB 硬盘</td></tr>
<tr><td align="center">普通线路 · 2 TB/月</td><td align="center"><b>CN2 GIA 线路 · 2000 GB/月</b></td><td align="center">普通线路 · 3 TB/月</td></tr>
<tr><td align="center">年付 $99.99，月均 8.3 美元</td><td align="center"><b>晚高峰也稳，可免费换机房</b></td><td align="center">月付 $19.99，不续即停</td></tr>
<tr><td align="center"><a href="https://www.bwg-cn88.com/24.html?f=gh-review">查看购买页</a></td><td align="center"><b><a href="https://www.bwg-cn88.com/9.html?f=gh-review">👉 查看购买页</a></b></td><td align="center"><a href="https://www.bwg-cn88.com/25.html?f=gh-review">查看购买页</a></td></tr>
</tbody>
</table>

价格和库存以购买页为准。要更大的配置，看[全部在售方案](https://www.bwg-cn88.com/all.html?f=gh-review)。我们的测试机是 20G KVM PROMO，这一款现在缺货。

## 搬瓦工是什么：美国的 VPS 品牌，自带 KiwiVM 面板

**搬瓦工（BandwagonHost）是美国 IT7 Networks 公司的 VPS 品牌：买到的是一台有 root 权限的海外虚拟服务器，用它自带的 KiwiVM 面板管理，按月、季、半年或年付费。**

<table>
<thead>
<tr><th width="165" align="left">项目</th><th width="863" align="left">情况</th></tr>
</thead>
<tbody>
<tr><td align="left">公司和网络</td><td align="left">IT7 Networks Inc.（主站页脚写明），自己的网络 AS25820</td></tr>
<tr><td align="left">管理面板</td><td align="left">KiwiVM：开关机、重装系统、快照、迁移机房都在面板里点</td></tr>
<tr><td align="left">线路</td><td align="left">普通线路，和 CN2 GIA、香港、日本这类到国内更快的线路</td></tr>
<tr><td align="left">付款</td><td align="left">PayPal、信用卡、银联、支付宝；不自动扣款，续费账单自己付</td></tr>
<tr><td align="left">退款</td><td align="left">新订单 30 天内、当月流量不到 10% 等条件都满足才能退</td></tr>
</tbody>
</table>

## 搬瓦工适合谁：建站、学 Linux 的人

**适合想要一台自己完全控制的海外服务器的人：建网站、学 Linux、跑自己的小程序；不适合要大硬盘存东西、或者不想自己管服务器的人。**

<table>
<thead>
<tr><th width="383" align="left">你的情况</th><th width="153" align="left">合不合适</th><th width="456" align="left">怎么选</th></tr>
</thead>
<tbody>
<tr><td align="left">建网站，访客在国内</td><td align="left">合适</td><td align="left">选 CN2 GIA，晚上更稳</td></tr>
<tr><td align="left">学 Linux、练手</td><td align="left">合适</td><td align="left">普通线路里年付最便宜的那款</td></tr>
<tr><td align="left">访客在美国、欧洲</td><td align="left">合适</td><td align="left">普通线路就够</td></tr>
<tr><td align="left">要存大量文件</td><td align="left">不太合适</td><td align="left">入门款硬盘 20～80 GB</td></tr>
<tr><td align="left">不想自己装系统、配环境</td><td align="left">不合适</td><td align="left">系统和软件都要自己装</td></tr>
</tbody>
</table>

## 搬瓦工国内延迟：ITDOG 全国 289 个检测点实测

**测试机在洛杉矶、走普通线路：ITDOG 全国 289 个检测点，电信平均 184 毫秒、联通 206、移动 208，只有 5 个检测点没回应；从杭州 ping 白天和晚高峰都是 0 丢包。**

<img src="images/itdog-3isp.svg" alt="ITDOG 国内三网延迟：电信 98 个检测点平均 184 毫秒（139 到 244），联通 92 个平均 206（161 到 305），移动 99 个平均 208（159 到 267）" width="100%">

*图：三家运营商的平均延迟和最快到最慢的范围。*

<table>
<thead>
<tr><th width="478" align="left">测试</th><th width="549" align="left">结果</th></tr>
</thead>
<tbody>
<tr><td align="left">ITDOG 电信 98 个检测点</td><td align="left">平均 184 ms，139～244，3 个没回应</td></tr>
<tr><td align="left">ITDOG 联通 92 个检测点</td><td align="left">平均 206 ms，161～305，全部回应</td></tr>
<tr><td align="left">ITDOG 移动 99 个检测点</td><td align="left">平均 208 ms，159～267，2 个没回应</td></tr>
<tr><td align="left">杭州电信 ping 30 次（白天）</td><td align="left">平均 226.7 ms，丢包 0%</td></tr>
<tr><td align="left">杭州电信 ping 30 次（晚高峰）</td><td align="left">平均 225.2 ms，丢包 0%</td></tr>
</tbody>
</table>

<img src="images/itdog-regions.svg" alt="七个地区到测试机的平均延迟：华东 189、华北 193、华中 196、华南 199、西南 202、东北 206、西北 213 毫秒" width="100%">

*图：分地区的平均延迟，华东最低、西北最高，差别在 25 毫秒以内。*

ITDOG 每个检测点只 ping 一次，是白天的一次结果；同一时段自己测，可以看[搬瓦工测速教程](https://www.bwhguide.com/tutorials/speed-test/?f=gh-review)。买之前想先测各机房，见[搬瓦工测试 IP](https://www.bwhguide.com/tutorials/test-ip/?f=gh-review)。

## 搬瓦工跑分：CPU、内存、硬盘

**入门款 1 GB 内存、2 个核：CPU 单线程每秒 225 次、4K 随机读每秒 182 MB，建站和跑几个小服务够用；长时间满负荷不行，服务条款限制一小时平均 CPU。**

<table>
<thead>
<tr><th width="229" align="left">项目</th><th width="359" align="left">测试机结果</th><th width="380" align="left">怎么理解</th></tr>
</thead>
<tbody>
<tr><td align="left">CPU 单线程</td><td align="left">224.81 次/秒</td><td align="left">sysbench，质数上限 20000</td></tr>
<tr><td align="left">CPU 双线程</td><td align="left">419.34 次/秒</td><td align="left">两个核一起跑</td></tr>
<tr><td align="left">内存</td><td align="left">2522.90 MiB/s</td><td align="left">sysbench，1K 块写 10 GB</td></tr>
<tr><td align="left">硬盘 4K 随机读</td><td align="left">182.0 MB/s，46589 IOPS</td><td align="left">网站、数据库常用的读写</td></tr>
<tr><td align="left">硬盘 4K 随机写</td><td align="left">114.7 MB/s，29357 IOPS</td><td align="left">同上</td></tr>
</tbody>
</table>

测试机：Intel Xeon、2 核、1 GB 内存、20 GB 硬盘，AlmaLinux 9。服务条款的公平使用一节写着，20G 套餐一小时平均 CPU 不能超过一个核的 50%，所以每项只跑 30 秒。顺序读写的数字在仓库的完整输出里，受宿主机缓存影响偏高，这里不拿来比。

## 重启、重装和下载：日常用起来多快

**从 KiwiVM 点重启到能 SSH 登录 31 秒，重装系统约 5 分钟，拍快照约 20 秒；下载在洛杉矶本地很快，跨洲单线程受时段影响大。**

<table>
<thead>
<tr><th width="468" align="left">项目</th><th width="571" align="left">实测</th></tr>
</thead>
<tbody>
<tr><td align="left">重启（接口发出到 SSH 能连）</td><td align="left">31 秒</td></tr>
<tr><td align="left">重装系统到能 SSH 登录</td><td align="left">约 5 分钟</td></tr>
<tr><td align="left">拍一个快照（20 GB 硬盘）</td><td align="left">约 20 秒，期间自动重启</td></tr>
<tr><td align="left">从洛杉矶下载 100 MB</td><td align="left">每秒 87～192 MB</td></tr>
<tr><td align="left">从法兰克福下载 100 MB</td><td align="left">每秒 12～20 MB</td></tr>
<tr><td align="left">从东京、新泽西下载 100 MB</td><td align="left">每秒 1～17 MB，不同时段差十几倍</td></tr>
</tbody>
</table>

下载都是单线程、每次 100 MB，北京时间上午、下午、晚上各测一次，给的是范围。

## 搬瓦工的优点和缺点

**优点是线路选择多、面板好用、付款不会被自动扣；缺点是便宜的入门款常缺货、普通线路晚上不保证稳、硬盘不大。**

<table>
<thead>
<tr><th width="486" align="left">优点</th><th width="544" align="left">缺点</th></tr>
</thead>
<tbody>
<tr><td align="left">普通线路、CN2 GIA、香港、日本都有</td><td align="left">入门款常缺货，测试机这款现在就缺</td></tr>
<tr><td align="left">KiwiVM 面板功能全，重装、快照、迁移都能自己点</td><td align="left">普通线路晚高峰容易拥堵，这次没丢包不代表每天都这样</td></tr>
<tr><td align="left">不自动扣款，续费账单自己付</td><td align="left">入门款硬盘 20～80 GB，存不了太多文件</td></tr>
<tr><td align="left">新订单 30 天内按条件可以退款</td><td align="left">退款条件多，流量用到 10% 就不能退</td></tr>
</tbody>
</table>

## 测试脚本：自己的 VPS 也能一条命令跑

**我们用的跑分脚本放在这个组织的仓库里：在自己的 VPS 上一条命令跑完 CPU、内存、硬盘和下载，约 5 分钟，测完自动删掉测试文件。**

**[bandwagonhost-benchmark](https://github.com/bandwagonhost-reviews/bandwagonhost-benchmark)**：只用 sysbench、fio、curl 和 python3，不上传任何结果；`results/` 里是测试机的原样输出和 ITDOG 数据表。

```bash
git clone https://github.com/bandwagonhost-reviews/bandwagonhost-benchmark.git
cd bandwagonhost-benchmark
bash bench.sh
```

下载不了时，在仓库页面点 Code → Download ZIP。缺 sysbench、fio 时脚本会提示安装命令。只想测下载，运行 `bash bench.sh download`。

## 常见问题

### 搬瓦工是哪个国家的？

**美国的。** 主站页脚写明由 IT7 Networks Inc. 运营，网络是它自己的 AS25820。

### 搬瓦工 VPS 推荐哪一款？

**拿不准就选 40G CN2 GIA-E。** 只做练手、访客不在国内，选年付的 40G KVM PROMO；要 4 GB 内存，选月付的 80G KVM PROMO。

### 晚上会不会卡？

**这台普通线路测试机这次晚高峰没有丢包。** 普通线路晚高峰容易拥堵，不能保证每天都这样；在意晚上，选 CN2 GIA。

### 搬瓦工能退款吗？

**能，但新订单 30 天内、当月流量不到 10% 等条件都要满足。** 退款按账户算，账户下所有服务会一起取消。

### 跑分脚本会不会伤到服务器？

**不会。** 只临时写一个 1 GB 的测试文件，测完删除；每项只跑 30 秒，不改系统设置。

回到[在售套餐和价格](#在售套餐拿不准就选线路优先的那款)。

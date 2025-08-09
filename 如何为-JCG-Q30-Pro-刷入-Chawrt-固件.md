<html>
<body>
<h1>如何为 JCG Q30 Pro 刷入 Chawrt 固件</h1>
<p>JCG Q30 Pro 是一款基于 MediaTek Filogic 平台的千兆无线路由器，性能稳定、功耗低，非常适合刷入 Chawrt 系统以获得更强大的功能和更高的可玩性。本文将介绍它的硬件信息及刷机步骤。</p>
<h2>一、硬件规格</h2>

项目 | 规格
-- | --
SoC | MediaTek MT7981B（双核 Cortex-A53）
闪存 | Winbond 128MB
内存 | DDR3 256MB
以太网 | 4× 10/100/1000 Mbps
交换芯片 | MediaTek MT7531AE
无线 | MediaTek MT7976C
按键 | Reset 复位键
电源 | DC 12V / 1A


<p>该设备搭载的 MT7981B 平台为新一代 Filogic 系列，支持高性能网络转发和 WiFi 6。</p>
<hr>
<h2>二、刷机前准备</h2>
<p>在刷机前，你需要准备以下硬件和软件环境：</p>
<ol>
<li>
<p><strong>电脑一台</strong>（建议使用 Linux 或 macOS，Windows 也可）</p>
</li>
<li>
<p><strong>USB 转 TTL 串口线</strong>（波特率 115200）</p>
</li>
<li>
<p><strong>网线</strong>一根（用于直连路由器）</p>
</li>
<li>
<p><strong>TFTP 服务器</strong>（如 <code inline="">tftpd-hpa</code> 或 <code inline="">atftp</code>）</p>
</li>
<li>
<p><strong>Chawrt 固件文件</strong>：</p>
<ul>
<li>
<p><code inline="">preloader.bin</code></p>
</li>
<li>
<p><code inline="">bl31-uboot.fip</code></p>
</li>
<li>
<p><code inline="">chawrt-mediatek-filogic-jcg_q30-pro-initramfs-recovery.itb</code></p>
</li>
<li>
<p>对应的 <code inline="">sysupgrade.bin</code> 固件</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>三、刷机步骤</h2>
<h3>1. 配置电脑网络</h3>
<ul>
<li>
<p>将电脑通过 <strong>千兆网口</strong> 直连路由器。</p>
</li>
<li>
<p>手动设置电脑的有线网卡 IP：</p>
<pre><code>IP 地址：192.168.1.254
子网掩码：255.255.255.0
网关：192.168.1.1
</code></pre>
</li>
</ul>
<h3>2. 连接 UART 串口</h3>
<ul>
<li>
<p>打开路由器外壳，找到串口接口（GND / RX / TX）。</p>
</li>
<li>
<p>通过 USB-TTL 转接器连接电脑，波特率设置为 <strong>115200</strong>。</p>
</li>
<li>
<p>使用 <code inline="">minicom</code>、<code inline="">screen</code> 或 <code inline="">putty</code> 打开串口终端。</p>
</li>
</ul>
<h3>3. 进入 U-Boot 菜单</h3>
<ul>
<li>
<p>启动路由器后，按任意键暂停启动，进入 U-Boot 菜单。</p>
</li>
</ul>
<h3>4. 刷写 Bootloader</h3>
<p>在 U-Boot 菜单中：</p>
<ol>
<li>
<p>选择 <strong>Upgrade ATF BL2</strong>，上传 <code inline="">preloader.bin</code></p>
</li>
<li>
<p>选择 <strong>Upgrade ATF FIP</strong>，上传 <code inline="">bl31-uboot.fip</code></p>
</li>
</ol>
<h3>5. 通过 TFTP 启动 Chawrt</h3>
<ol>
<li>
<p>将 <code inline="">initramfs</code> 固件放在 TFTP 服务器目录下。</p>
</li>
<li>
<p>在 U-Boot 中执行：</p>
<pre><code>reset
</code></pre>
<p>路由器会进入 <strong>TFTP 恢复模式</strong>，自动下载固件。</p>
</li>
</ol>
<h3>6. 刷入正式固件</h3>
<ul>
<li>
<p>路由器进入 Chawrt 临时系统后，使用以下命令刷入正式固件：</p>
<pre><code>sysupgrade -n /tmp/chawrt-mediatek-filogic-jcg_q30-pro-squashfs-sysupgrade.bin
</code></pre>
</li>
</ul>
<hr>
<h2>四、注意事项</h2>
<ol>
<li>
<p><strong>务必备份原厂分区</strong></p>
<ul>
<li>
<p>由于该机型关闭了 NMBM，所有分区数据应在刷机前完整备份。</p>
</li>
<li>
<p>可以使用：</p>
<pre><code>dd if=/dev/mtdX of=/tmp/backup_X.bin
</code></pre>
</li>
</ul>
</li>
<li>
<p><strong>不要尝试原厂固件升级 Chawrt</strong></p>
<ul>
<li>
<p>虽然原厂固件支持升级，但需要 MediaTek 特定签名及双启动内核 Hack，不建议使用，稳定方法是通过串口刷机。</p>
</li>
</ul>
</li>
<li>
<p><strong>风险提示</strong></p>
<ul>
<li>
<p>刷机有风险，请确保电源稳定，避免中途断电。</p>
</li>
<li>
<p>错误的 Bootloader 刷写可能导致设备无法启动。</p>
</li>
</ul>
</li>
</ol>
<hr>
<h2>五、ASCII 文本刷机流程图</h2>
<pre><code>+-------------------------+
| 电脑配置静态IP 192.168.1.254 |
+-----------+-------------+
            |
            v
+-------------------------+
| 连接USB-TTL串口并启动路由器 |
+-----------+-------------+
            |
            v
+-------------------------+
| 进入U-Boot菜单           |
+-----------+-------------+
            |
            v
+-------------------------+
| 选择Upgrade ATF BL2      |
| 上传 preloader.bin      |
+-----------+-------------+
            |
            v
+-------------------------+
| 选择Upgrade ATF FIP      |
| 上传 bl31-uboot.fip     |
+-----------+-------------+
            |
            v
+-------------------------+
| TFTP模式下载initramfs固件 |
| (reset后自动下载)        |
+-----------+-------------+
            |
            v
+-------------------------+
| 启动Chawrt临时系统        |
+-----------+-------------+
            |
            v
+-------------------------+
| sysupgrade刷入正式固件    |
+-------------------------+
</code></pre>

</body>
</html>
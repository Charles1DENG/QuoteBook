<h1 align="center">
  <img src="docs/images/icon.png" width="40" height="40" alt="" align="absmiddle">
  行情通
</h1>

<p align="center">把 A 股自选放在 Windows 桌面一角。收起只看星标，点开一只股票就能查分时和日 K。</p>

<p align="center">
  <strong><a href="https://github.com/Charles1DENG/QuoteBook/releases/latest/download/QuoteBookSetup.exe">下载 Windows 版</a></strong>
  · <a href="#安装与添加自选">快速上手</a>
  · <a href="#查看个股详情">看图教程</a>
  · <a href="https://github.com/Charles1DENG/QuoteBook/releases">版本记录</a>
</p>

![展开显示全部六只自选，收起后仅显示两只星标股，靠边隐藏后屏幕边缘只留一个展开箭头](docs/images/overview.png)

## 安装与添加自选

适用于 **Windows 10 / 11**，需要联网并安装 .NET Framework 4.8 或更高版本。无需注册，也不需要 Python 或 WSL。

1. 下载 [**QuoteBookSetup.exe**](https://github.com/Charles1DENG/QuoteBook/releases/latest/download/QuoteBookSetup.exe)。如果打开的是版本发布页，请在 **Assets** 里选这个文件，跳过 *Source code* 压缩包。
2. 双击安装包，确认后行情通会自动打开。以后从桌面或开始菜单启动即可。
3. 试着输入 `300274`，按键盘上的 **Enter** 或点 **＋ 添加**。只填六位代码即可，软件会自动识别沪深京市场。

<p align="center">
  <img src="docs/images/entry.png" width="390" alt="在看板输入框填入 300274，点击右侧的添加按钮" align="top">
  <img src="docs/images/added.png" width="390" alt="查询成功后，阳光电源出现在置顶组，左侧星标变蓝" align="top">
</p>

添加成功后，阳光电源会自动置顶。点 **★** 取消置顶，股票仍在自选中。右键点击股票行，选择「移除自选」即可删除。

<details>
<summary>Windows 提示未知发布者时如何校验？如何升级或卸载？</summary>

安装包尚未签名，Windows 可能会提示未知发布者。请从本仓库下载，并在下载目录打开 PowerShell，执行下面的命令，将结果与[对应版本的 SHA-256](https://github.com/Charles1DENG/QuoteBook/releases) 核对。

```powershell
Get-FileHash .\QuoteBookSetup.exe -Algorithm SHA256
```

升级前，右键点击系统托盘里的行情通图标，选择「退出」，再运行新版安装包。通过 Windows「已安装的应用」卸载后，个人设置仍会保留。

</details>

## 整理看板

- **只看重点股**　点「收起 ↑」只显示星标股。点「展开」恢复全部列表，按钮上的数字是自选总数。
- **拖动排序**　点「排序」，按住股票行拖到同组的蓝线位置，松开后点「完成」。拖动中按 `Esc` 可取消这次移动。
- **调整透明度**　点「···」，拖动「背景不透明度」滑块。点「到托盘」可完全隐藏看板，单击托盘图标恢复。

<p align="center">
  <img src="docs/images/sort.png" width="390" alt="排序模式下拖动阳光电源，蓝线标出中芯国际下方的插入位置" align="top">
  <img src="docs/images/settings.png" width="390" alt="更多设置中的背景不透明度、到托盘和本机复盘同步开关" align="top">
</p>

**想把看板藏到另一侧？** 拖动标题栏，把看板移到屏幕另一半，再点「···」左边的蓝色箭头。边缘的小箭头可以上下拖动，单击它或任务栏图标就能恢复看板。

## 查看个股详情

点击股票名称、价格或小分时图打开详情，按 `Esc` 关闭。以下用 **2026 年 12 月 17 日** 的阳光电源演示。截图中的行情仅用于说明操作。

### 用分时图回看放量后的走势

把鼠标移到分时线上的**橙色圆点**、对应的成交额柱，或下方的时间标签。蓝线表示分时价，橙线表示成交均价。

![阳光电源分时图选中 09:46，十字线对应分钟成交额，下方显示这次放量后的走势](docs/images/intraday.png)

- **读成交额**　图中选中了 **09:46**，这分钟成交了 **4,107.87 万元**。顶部的 **17.18 亿元** 是全天累计成交额。
- **看后续走势**　下方「放量复盘」显示，股价在 09:46 跌破 67.10 元，随后 10 分钟都没回到这个价位上方。盘中后续数据不足时，可能显示「放量待确认」。

### 切换日 K 范围，查看支撑与压力

在日 K 图上滚动滚轮，或点右上角的 **20 日、40 日、60 日、120 日**。鼠标移到某根 K 线上，就能查看当天的开盘价、最高价、最低价、收盘价、涨跌幅和成交额。

![选择 60 日并悬停在 12 月 3 日，日 K 图上方显示对应日期的成交额、均线和短期支撑压力](docs/images/kline.png)

图里选的是 **60 日**。标题的 **12/17** 是行情截止日，十字线指向 **12/03**。上方绿色区域显示当时的短期支撑，红色区域显示压力。每个价位旁都标明了依据，例如「前 5 日低」。复权方式见图表标题。

## 常见问题

<details>
<summary>没有本机复盘服务，可以独立使用吗？</summary>

可以。自选、排序、分时、日 K 和放量复盘都能独立使用。若提示名单离线，点「···」取消勾选「同步本机复盘名单」即可。自动名单和入选依据需要另行部署的本机复盘服务，安装包不含选股系统、报告或模型。

</details>

<details>
<summary>行情为什么会延迟，或者有些指标显示为横线？</summary>

先看报价时间，再点个股详情右上角的「刷新」。行情源限流、网络中断或财报字段缺失都可能影响显示。「—」表示暂无可用数值，不能按零计算。软件不连接券商交易账户，也不提供下单功能。

</details>

<details>
<summary>自选和设置保存在哪里？</summary>

自选、排序、星标和窗口设置保存在本机 `%LOCALAPPDATA%\QuoteBook`。查询行情与财报时，客户端会将证券代码发送给新浪、腾讯、同花顺或东方财富等数据源。

</details>

遇到问题可[提交反馈](https://github.com/Charles1DENG/QuoteBook/issues/new)。请注明 Windows 版本、软件版本和复现步骤，截图前遮住个人信息和自选名单。

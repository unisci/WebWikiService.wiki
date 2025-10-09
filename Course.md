# 课程
* 我们会提供一些课程，供用户按需使用。我们的课程是不含广告性质的。我们只提供必要的部分基础课程，如有更多授课需求，请付费咨询。<br/>
* 所有提到的软件的版权和著作权属于对应的公司或开发者。<br/>
* 所有课程的版权归星月社所有。<br/>
***
## 目录
[软件课程](#软件课程)<br/>
-[环境安装](#环境安装)<br/>
-[Stellarium软件课程](#Stellarium软件课程)<br/>
-[TheSky软件课程](#TheSky软件课程)<br/>
-[Starry-Night软件课程](#Starry-Night软件课程)<br/>
-[Cartes-du-Ciel软件课程](#Cartes-du-Ciel软件课程)<br/>
-[Virtual-Moon-Atlas软件课程](#Virtual-Moon-Atlas软件课程)<br/>
-[ASIStudio软件课程](#ASIStudio软件课程)<br/>
-[SkySafari软件课程](#SkySafari软件课程)<br/>
[摄影课程](#摄影课程)<br/>
-[对极轴](#对极轴)<br/>
-[调光轴](#调光轴)<br/>
[示例教程课程](#示例教程课程)<br/>
-[信达小黑摄影课](#信达小黑摄影课)<br/>
## 软件课程
### 环境安装
请注意，这些环境可能不是必须的，但是我们推荐你考虑安装它们。  
**普通用户仅安装(推荐)：**
* [Java](www.java.com/download)
* [Microsoft Office](www.office.com)
* [Microsoft Visual C++ Redistributable](learn.microsoft.com/cpp/windows/latest-supported-vc-redist/)

**仅高级用户请安装(如果你不懂，请不要安装这些东西中的任何一个！)：**  
针对高级用户，我们默认你知道这些东西如何安装，我们将不再赘述。  
* [GoLong](go.dev/dl)
* [JDK](www.oracle.com/java/technologies/downloads)
* [Node](nodejs.org/download)
* [Octave](www.octave.org/download)
* [Python](www.python.org/downloads)
* [Visual Studio Code](code.visualstudio.com/download)
### Stellarium软件课程
#### 准备工作
##### 基础需求
请先确认您的计算机满足基础需求。  
* 操作系统：64位，Windows 7+，MacOS 10.13+，Linux。
* 内存：512MB(推荐1GB)。
* 显卡：支持OpenGL 2.1及GLSL 1.3或OpenGLS 2.0的3D显卡(推荐支持OpenGL 3.3)。
* 存储空间：600MB(推荐1.5GB)。
* 其它硬件：键盘、定点设备(鼠标等)。
##### 软件下载
首先，请访问Stellarium软件的官方网站(stellarium.org)，然后在网站上方根据所需的操作系统下载。  
请注意：Stellarium采取Github CDN进行软件包分发，由于特殊原因，国内访问Github可能存在困难，请挑选网络连接较为稳定的时间段使用多线程下载器(例如IDM等)快速下载。
* 对于Windows操作系统：Windows7和Windows8请下载【Windows x86_64 Qt5 Windows 7+】，Windows10和Windows11请下载【Windows x86_64 Qt6 Windows 10+】。
* 对于Macintosh电脑(MacOS操作系统)，请下载【macOS 11.0+ Qt6 universal】。
* 对于Linux操作系统，请下载【Linux amd64 Qt5 AppImage】。
* 对于其它操作系统，我们视为您是具有必要的计算机知识的用户，请您根据自己的计算机和操作系统选择所需的版本。
##### 软件安装
* 对于对于Windows和macOS操作系统：按照安装程序的要求进行安装。你可以自定义安装目录。
* 对于Linux操作系统：直接运行，无需安装。
#### 基础配置与说明
##### 程序说明
##### 软件配置
请注意：所有设置完成后，均需要在左侧的【设置】的【主要设置】的【预设选项】处，选择【保存设置】后才能生效，否则关闭后重新打开软件将不会生效。
* 位置设置：点击左侧的【所在地点】，将其设置为你的实际地点。
* 语言设置：点击左侧的【设置】，在【主要设置】中，将两种语言全部设置为简体中文(如果你需要使用其它语言，例如英文，请选择对应的语言)。
* 天体信息设置：点击左侧的【设置】，在【信息】中，将【已选天体信息】设置为【自定义】，然后**仅勾选**【名称】【视星等】【类型】【尺寸】【星表编号】【赤经/赤纬(当前)】【方位角/地平高度】【星座】【升，中天和落】【太阳和月球的位置】。
* 全局显示设置：点击左侧的【设置】，在【附加设置】中，不勾选任何【附加信息设置】，在【显示附加按钮】处，**不勾选**【黄道网格】【国际天球参考系网格】【银道网格】【数字化巡天】【分层累进式巡天】，剩下的按钮全部勾选。
* 安装天体目录：点击左侧的【设置】，在【附加设置】中，在【天体目录更新】处，安装全部的天体目录。
* 时间设置：点击左侧的【设置】，在【时间】中，在【启动时的日期及时间】中，勾选【系统日期及时间】，在【显示日期和时间格式】处的【Date】选择【年-月-日】，【时间】选择【24小时制】。
* 工具设置：点击左侧的【设置】，在【工具】中，在天文馆选项中选择【启用键盘导航】【启用鼠标导航】【启用鼠标缩放】，勾选【地面坐标】的全部内容。
* 插件设置：点击左侧的【设置】，在【插件】中，选中【角度测量】【可观测性分析】【流星雨】【目镜效果】【人造卫星】【明亮新星】的【选项】的【启动时加载】，使用计算机化望远镜的用户请额外勾选【导航星】，高级用户请额外勾选【鼠标坐标插件】，使用大口径望远镜的拥有丰富观测经验的用户可考虑勾选【类星体】【脉冲星】。完成此操作后请进行保存设置，然后重启软件。
* 导航星设置(如果启用)：点击左侧的【设置】，在【插件】中，选中【导航星】，点击【设置】，将【导航星设置】设置为你需要的模式，然后点击下方的【保存设置】。
* 角度测量设置：点击左侧的【设置】，在【插件】中，选中【角度测量】，点击【设置】，选择【显示赤道坐标】【显示地平坐标】。
* 可观测性分析设置：点击左侧的【设置】，在【插件】中，选中【可观测性分析】，点击【设置】，勾选全部的【显示选项】，并自行设置观测选项。
* 类星体设置(如果启用)：点击左侧的【设置】，在【插件】中，选中【类星体】，点击【设置】，在【通过网络更新星表】中勾选【从网络更新】，【更新频率】可自行设置，并点击【立即更新】，在【类星体设置】中勾选【在工具栏中显示类星体】。
* 流星雨设置：点击左侧的【设置】，在【插件】中，选中【流星雨】，点击【设置】，勾选【通用】【辐射点】【更新】中的全部，并自行设置【更新】中的【更新频率】，然后点击【立即更新】。
* 人造卫星设置：点击左侧的【设置】，在【插件】中，选中【人造卫星】，点击【设置】，在【设置】选项卡中，勾选【更新】中的全部，自行设置【更新频率】，然后点击【立即更新】，并在【可视化设置】中，选择【为不可见人造卫星设置颜色】，并赋予一种你记得住的颜色。
* 鼠标坐标插件设置(如果启用)：点击左侧的【设置】，在【插件】中，选中【鼠标坐标插件】，点击【设置】，勾选【鼠标坐标插件】选项卡中的【在工具栏显示插件按钮】，并点击【保存设置】。
* 脉冲星设置(如果启用)：点击左侧的【设置】，在【插件】中，选中【脉冲星】，点击【设置】，在【通过网络更新星表】中勾选【从网络更新】，【更新频率】可自行设置，并点击【立即更新】，在【脉冲星设置】中勾选【在工具栏中显示脉冲星】。
* 明亮新星设置：点击左侧的【设置】，在【插件】中，选中【明亮新星】，点击【设置】，在【通过网络更新星表】中勾选【从网络更新】，【更新频率】可自行设置，并点击【立即更新】。
* 目镜效果设置：点击左侧的【设置】，在【插件】中，选中【目镜效果】，点击【设置】，在【通用】选项卡中，在【界面】中勾选【屏幕上的控制栏】，在【传感器视场】中勾选【使用度和分来表示CCD视场】，在【目镜视场】中勾选【缩放成像圈】【自动限制恒星星等】【使用半透明遮挡】【启用时隐藏网格和线】【显示目镜视场轮廓线】在【Telrad寻星镜视场】中的【视场】从左到右依次输入【0.5°】【2.0°】【4.0°】【0.0°】。在【目镜】选项卡中，删除列表中原有的全部目镜，并点击【添加】，手动配置你的目镜和双筒望远镜。在【透镜】中，删除列表中原有的全部透镜，并点击【添加】，手动配置你的巴洛镜(增倍镜)或夏普利镜(减焦镜)。在【传感器】选项卡中，删除列表中原有的全部传感器，并点击【添加】，手动配置你的单反相机或CCD。在【望远镜】选项卡中，删除列表中原有的全部望远镜，并点击【添加】，手动配置你的望远镜。
* 视觉设置：点击左侧的【星空及显示】，在【天空】选项卡中，勾选【天空】栏目中的【银河亮度/饱和度】【黄道光亮度】，并将其设置为【1.00】，然后勾选【人眼动态视觉调适】。在【星宿】栏目中勾选【星宿】和【显示附加的恒星名称】，并在【投影方式】栏目中选择【立体投影】，然后将【最大视场】设置为【235°】，将【垂直视图偏移】设置为为【0°】，并将【自定义视场限制】设置为【360°】。
* 太阳系设置：点击左侧的【星空及显示】，在【太阳系】选项卡中，勾选【太阳系的天体】，并勾选【标签与标识】，并将【行星星等算法】设置为【Mallama & Hilton】。
* DSO星表设置：点击左侧的【星空及显示】，在【深空天体】选项卡中，在【显示星表中的天体】栏目中，勾选【M】【C】【NGC】【IC】，然后勾选【标签和标识】【使用附加的深空天体名】。
* 天球标示设置：点击左侧的【星空及显示】，在【标示】选项卡中，勾选【赤道网络(当前)】【方位基点】【罗盘标记】【黄道(当前)】【地平线】【天极(当前)】【拱极圈(当前)】【天顶和天底】【地球本影】【地球半影】【视场中心】。
* 地景设置：点击左侧的【星空及显示】，在【地景】选项卡中，选择【零地平线】，然后**仅勾选**【显示地景标签】。
* 星空文化设置：点击左侧的【星空及显示】，在【星空文化】选项卡中，选择【现代】，然后勾选【将此星空文化设为默认】，然后再选择【显示星座标签】【显示星座连线】【行星使用原生名称】【显示星群标签】。
* 视场设置：将视场中心对准正南方(仅限北半球，南半球请对准正北方)，高度0°，将视野缩放至最大，然后点击左侧的【设置】，在【主要设置】选项卡中，在【预设选项】栏目中点击【保存视场】，然后点击【保存设置】。
### TheSky软件课程
#### 准备工作
##### 基础需求
请先确认您的计算机满足基础需求。 
* 操作系统：Windows10/11+，或macOS11-14，或Linux
* 内存：Windows和macOS操作系统需要16GB+(至少需要4GB)，Linux操作系统需要4GB+
* 显示器：1024×600
* 显卡：Windows需要128MB，macOS需要64MB
* 存储空间：16GB+
* 输入设备：鼠标、键盘
* Linux AMD64需要Ubuntu18.04LTS+的AMDx86_64计算机，支持Ubuntu GUI和OpenGL
* Linux ARM64(含运行Raspberry Pi OS的Raspberry Pi 4)，需要Ubuntu18+或Raspberry Pi
* Linux ARM32(含运行Raspian的Raspberry Pi Model 3)，需要第三代Raspberry Pi设备(Raspberry Pi 3 Model B)，需要SanDisk Ultra PLUS 16GB或更大容量的microSD HC UHS-I卡，需要Raspberry Pi的5V电源
##### 软件下载
请知悉：TheSky软件为付费闭源软件。首先，请访问TheSky软件的官方网站(Software Bisque:www.bisque.com)，然后根据所需的操作系统购买，购买后才能根据官方提供的方式下载。  
请注意：因Software Bisque采取Amazon CDN进行软件包分发，由于特殊原因，国内访问网站可能存在困难，请挑选网络连接较为稳定的时间段使用多线程下载器(例如IDM等)快速下载。
* 请您根据自己的计算机和操作系统选择所需的版本。如需多操作系统支持，请从软件官网处购买【Multi-OS+】支持。
##### 软件安装
请根据TheSky软件的官方网站的用户指南手册进行安装。你可以自定义安装目录。
#### 基础配置与说明
##### 软件配置
请注意：所有设置完成后，均需要点击【File】-【Save】后才能生效，否则关闭后重新打开软件将不会生效。
* 位置设置：点击【Input】-【Location…】，然后再点击【Custom】，手动输入纬度(Latitude)、经度(Longitude)、时区(Time Zone)、海拔(Elevation)，然后点击【Close】关闭配置页面。
* 显示设置：点击【Display】-【Command Center…】，然后点击【Chart Elements】选项卡，然后将除了【Constellation Drawing】之外的所有项目全选。
* 天体信息设置：点击【Edit】-【Find】，然后点击【Labels】选项卡，然后全选所有项目。
* 视场设置：点击【Orientation】-【Celestial Sphere】设置为天球模式(【Terrestial Sphere】为地球圆球体模式，选择【Free Rotation】进入自由旋转模式)，然后再在点击【Orientation】-【Zoom To】选择最大视场【Maximum】(235°×235°)。
* 时间设置：点击【Tools】-【Time Skip】-【Use Computer's Clock】，将时间设置为当前时间。
* 快捷菜单栏设置：在菜单栏上鼠标右击，可设置快捷菜单栏。
### Starry-Night软件课程
#### 准备工作
##### 基础需求
* 操作系统：Windows10+，或Macintosh OS X 10.0+
* CPU：1GHz
* 内存：1GB+
* 存储空间：12GB+
* 显卡：支持128MB OpenGL 1.4
### Cartes-du-Ciel软件课程
#### 准备工作
##### 基础需求
* 操作系统：Windows的64位或32位操作系统，按照有Intel处理器的Mac OS X(不含PPC)且运行Mac OS X 10.6+，Debian GNU/Linux，或Fedora，或Linux Megera操作系统。
##### 软件下载
首先，请访问Cartes du Ciel软件的官方网站(ap-i.net/skychart)，然后点击【Download stable version】，在【Software】处按需下载。  
请注意：Cartes du Ciel采取SourceForge CDN进行软件包分发，由于特殊原因，国内访问SourceForge可能存在困难，请挑选网络连接较为稳定的时间段使用多线程下载器(例如IDM等)快速下载。
* 对于Windows操作系统：任意32位操作系统请下载【Windows 32bit setup】，任意64位操作系统请下载【Windows 64bit setup】。
* 对于Macintosh电脑(MacOS操作系统)，请下载【Mac OS X x86_64】。
* 对于Linux操作系统，使用Ubuntu或Debian操作系统的用户请下载【Linux Deb 32bit】或【Linux Deb 64bit】，使用CentOS或CentOS Stream操作系统的用户请下载【Linux RPM 32bit】或【Linux RPM 64bit】，使用Raspberry Pi操作系统的用户请下载【RPi ARM Deb 32bit】或【RPi ARM Deb 64bit】，使用FreeBSD操作系统的用户请下载【FreeBSD 64bit】。
* 对于其它操作系统，我们视为是具有必要的计算机知识的用户，请您根据自己的计算机和操作系统选择所需的版本。
##### 软件安装
* 对于对于Windows和macOS操作系统：按照安装程序的要求进行安装。你可以自定义安装目录。
* 对于Linux操作系统：安装方法请自行探索，遵照Linux软件安装规则命令安装。对于使用Linux操作系统的用户，我们默认你有必要的知识，故不再对安装方法进行赘述。
#### 基础配置与说明
##### 软件配置
请注意：所有设置完成后，均需要点击【Setup(设置)】-【Save configuration now(现在保存设置)】后才能生效，否则关闭后重新打开软件将不会生效。推荐勾选【Save configuration on exit(退出时保存设置)】，这样就不需反复手动保存设置了。在设置中进行操作时，在切换选项卡前必须选择【Apply(应用)】或【(Ok)】以保存设置效果。
* 一般设置：点击【Setup(设置)】-【All configuration options…(所有设置)】，然后在【General(一般)】中的【Language(语言)】选项卡中，勾选你所需要的语言复选框(只能选择1种语言)，然后再选择【Apply(应用)】。然后，在【Telescope(望远镜)】选项卡中，【Telescope settings(望远镜设置)】-【Select the telescope interface(选择望远镜接口)】处，选择【ASCOM】模式(如果你有必要选择其它模式，请根据自己的需要选择对应的模式)。在【一般】选项卡中，勾选【Screen resolution】中的【Adjust the window size to the DPI】。在【Server(服务器)】选项卡中，勾选【TCP/IP server(TCP/IP服务器)】中的【Use TCP/IP server(使用TCP/IP服务器)】和【Client connection keep alive(客户端连接保持活动)】，并将其中的【Server IP interface(服务器IP接口)】配置为【127.0.0.1】，并将【Server IP port(服务器IP端口)】配置为【3292】，然后勾选【Coordinate system to use with clients】中的【Current chart coordinate system】。
* 时间设置：点击【Setup(设置)】-【All configuration options…(所有设置)】，然后在【Date/time(日期和时间)】中的【Date/time(日期和时间)】选项卡中，勾选【Use system time(UT)(使用系统时间(协调世界时))】，然后勾选【Auto-refresh(自动刷新)】，并设置为每隔【10】秒。
* 地点设置：点击【Setup(设置)】-【All configuration options…(所有设置)】，然后在【Observatory(观测地点)】中的【Observatory(观测地点)】选项卡中，输入经纬度或选择地点，然后再在【Time Zone(时区)】中勾选【Country timezone(国家时区)】，选择所需的选项。也可使用【Internet localization(互联网定位)】快速设置。在【Horizon(地平线)】选项卡中，勾选【使用地平线颜色填充】【Show 0d horizon line】【显示地平线下的天体】。
### Virtual-Moon-Atlas软件课程
#### 准备工作
##### 基础需求
* 操作系统：Windows7/8/10/11，或Linux
* 显卡：支持OpenGL的显卡
##### 软件下载
首先，请访问Virtual Moon Atlas软件的官方网站(Virtual Moon:www.ap-i.net/avl/en/start)，然后点击【Download it free!】，在【Basic Software】处按需下载。  
请注意：Virtual Moon Atlas采取SourceForge CDN进行软件包分发，由于特殊原因，国内访问SourceForge可能存在困难，请挑选网络连接较为稳定的时间段使用多线程下载器(例如IDM等)快速下载。
* 对于Windows操作系统：请下载【Windows】。
* 对于Linux操作系统：请下载【Linux basic data】。
* 对于其它操作系统，我们视为是具有必要的计算机知识的用户，请您根据自己的计算机和操作系统选择所需的版本。
##### 软件安装
* 对于对于Windows操作系统：按照安装程序的要求进行安装。你可以自定义安装目录。
* 对于Linux操作系统：安装方法请自行探索，遵照Linux软件安装规则命令安装。对于使用Linux操作系统的用户，我们默认你有必要的知识，故不再对安装方法进行赘述。
#### 基础配置与说明
##### 软件配置
* 位置配置：点击【Configuration】，然后点击【General】选项卡，在【Observatory】处选择【Toppcentric】，然后在【Latitude】处配置纬度，在【Longitude】处配置经度，在【Altitude】处配置海拔；然后，在【Date/Time】处，勾选【Use Computer Date and Time】，在【Country】处选择国家，在【Time Zone】处选择时区。然后，在【Language】处选择语言。
* 其它配置：点击【Configuration】，然后点击【Dtatbase】选项卡，全选；然后点击【Display】选项卡，全选；然后点击【Texture】选项卡，选择【Texture(standard texture selection)】；分别点击【Eyepieces】选项卡和【CCD】选项卡，删除原有配置，填写你的配置；然后点击【Printing】选项卡，勾选【Print the map】【Print the ephemeris】【Print the information】复选框。
* 
## 摄影课程
### 对极轴
#### 低精度·粗对极轴
将望远镜冲北放置，镜筒在赤道仪零位下指向北极星。此方法适用于对精度要求不高的目视观测或小焦距广域星野摄影。
#### 中精度·快对极轴
如果你的望远镜没有极轴镜，将望远镜冲北放置，镜筒在赤道仪零位下指向北极星。如果你的望远镜有极轴镜，可以使用极轴镜，将北极星安置在合适的位置。
#### 高精度·一星极轴
* 首先，按照前文对好极轴。
* 然后，将望远镜指向天球赤道附近一个确定坐标的恒星，调整赤道仪定位度盘的显示，
* 将望远镜指向北极星坐标，指导北极星处于目镜视场中央。
#### 高精度·两星漂移
* 首先，按照前文对好极轴。
* 现在，插入一个十字丝目镜，并令其沿赤经赤纬方向。
* 开启赤道仪的跟踪，需要确认目镜方位，若目标向北漂移说明指向偏西，若向南则指向偏东。若长时间未在赤经轴方向漂移，将望远镜对准东方的恒星，若向向北漂移说明赤道仪仰角过高。
### 调光轴
## 示例教程课程
### 初级摄影课
#### 配件选购
请按照以下要求选购对应的配件：
* 信达(Sky-Watcher)的BKP150750EQ3钢脚(国外用户为BK P15075 EQ3 w/steel tripod)<br/>
如有需要，可以分别购买：<br/>
※信达(Sky-Watcher)的EQ3D钢脚(国外用户为EQ3 mount with steel triopd)赤道仪<br/>
※信达(Sky-Watcher)的BKP150750 OTA(国外用户为BK150PDS)<br/>
需要说明的是，对于摄影用户，你也可以直接购买信达(Sky-Watcher)的Quattro 150P，这是摄影版本的小黑。但我们建议你直接购买信达小黑，然后自行对信达小黑进行改装或选配。<br/>
* 信达(Sky-Watcher)的EQ3双轴电跟(国外用户为DMD-EQ3)
* 支持点烟器插头的12V移动电源(国内用户可选星特朗(Celestron)的PowerTank 7，国外用户可选星特朗(Celestron)的PowerTank 17)或输出直流12V的电源适配器(国外用户可选信达(Sky-Watcher)的AC/DC Adapter for ScyScan GoTo Mount或星特朗(Celestron)的AC Adapter - 5 Amp；前者能提供13.7V 4A的输出，后者能提供12V 5A的输出)
* 佳能(Canon)的单反数码相机(以EOS 70D为例)(此项默认每个人都有)
* 任意运行Windows操作系统的计算机(强烈不推荐使用MacOS)(此项默认每个人都有)
#### 信达小黑的改装

### 中级摄影课
##### 配件选购
* 锐星(Askar)的103APO复消色差折射式望远镜
* 振旺(ZWO)的谐波赤道仪AM3(或AM5)(推荐)<br/>
※也可选用：信达(Sky-Watcher)的HEQ5 Pro赤道仪，或星特朗(Celestron)的AVX赤道仪<br/>
* 103APO 1x 全画幅平场镜
* 103APO 0.6x 全画幅减焦镜
* 振旺(ZWO)的工控主机盒子ASIAIR Plus(或ASIAIR Mini)
* 振旺(ZWO)的彩色行星相机(以ASI662MC为例)
* 振旺(ZWO)的彩色深空冷冻相机(以ASI585MC-P为例)
* 振旺(ZWO)的OAG离轴导星器
### 高级摄影课
##### 配件选购
* 锐星(Askar)的107PHQ复消色差折射式望远镜
* 107PHQ/130PHQ/151PHQ 0.7x 通用减焦镜
* 信达(Sky-Watcher)的HEQ5 Pro赤道仪，或星特朗(Celestron)的AVX赤道仪
* 振旺(ZWO)的导星相机(以ASI174MINI为例)(可用任一行星相机替代使用)
* 振旺(ZWO)的彩色行星相机(以ASI585MC为例)
* 振旺(ZWO)的彩色深空冷冻相机(以ASI2600MC为例)
* 振旺(ZWO)的黑白行星相机(以ASI432MM为例)
* 振旺(ZWO)的黑白深空冷冻相机(以ASI294MM Pro为例)
* 振旺(ZWO)的电动滤镜轮(EFW)
* 夜湾(Wanderer)的相机旋转器(以WandererRatator R2 Mini为例)
* 滤镜(LRGBHSO)(以Antila为例)
* 导星镜
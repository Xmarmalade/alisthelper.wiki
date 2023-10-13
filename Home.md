欢迎访问 alisthelper 维基！

Alist Helper是一款使用Flutter开发的应用程序，旨在简化alist在电脑上的使用。它可以管理alist，让您轻松启动和停止alist程序。此外还提供了对于rclone的基本有限支持。

***

## 下载

您可以在[Releases](https://github.com/Xmarmalade/alisthelper/releases)获取对应您操作系统的二进制文件，推荐在较新的操作系统上使用。

## 使用方法

### 首次使用

首次使用会看到首次使用的界面，如下图所示:

![image](https://github.com/Xmarmalade/alisthelper/assets/16839488/0c29bfe3-4e7e-4942-b25b-6c41dda0c0dc)

由于alisthelper没有捆绑AList二进制文件，您需要添加你现有的AList二进制文件或是在alisthelper中配置：

1. 若您的设备**没有**alist，那么请选择自动安装：
![auto-install](https://github.com/Xmarmalade/alisthelper/assets/16839488/70c3ad7d-9d87-4dd9-859c-f6ad4c85879e)

> 选择对应的二进制文件，稍后即可安装完成。

> 您可以选择符合设备体系结构的二进制文件，对于Windows操作系统，您可以通过 `右键Windows徽标 -> 系统 -> 设备规格中的系统类型` 进行查看。
 
2. 若您的设备**有**AList，并且希望使用原来的配置时，那么请滑动至工作目录，点击选择：
![manual-install](https://github.com/Xmarmalade/alisthelper/assets/16839488/1d2e3393-3d74-4431-9d33-ca90c43c16d6)
> 您可以输入您已有AList的文件夹的路径或是点选选择目录

配置完成后，点击最下方的按钮，即可完成配置。

### 使用alist

![home](https://github.com/Xmarmalade/alisthelper/assets/16839488/9bb46db0-7756-4a56-a3e9-708968d88cb6)

在首页点击`启动`按钮，即可启动AList。

 - 若出现了类似于 “是否允许访问网络” 的对话框， 请点击允许，否则alist不能正常访问网络。

 - 若您是第一次使用AList，AList会初始化一个密码，您会在日志中看到类似于下面的输出内容：`INFO[YYYY-MM-DD HH:MM:SS] Successfully created the admin user and the initial password is: 12abCDef `
   - 这代表您的初始账户是admin 密码则是12abCDef（仅作示例使用，密码是随机生成的），请牢牢记住密码，丢失需要重置。

更多关于使用的内容，请参考[手动安装 | AList文档](https://alist.nn.ci/zh/guide/install/manual.html)

其他按钮说明：
1. 关闭：关闭alist。
2. 打开Web GUI：打开alist的网页控制面板。
3. 生成随机密码：v3.25.1新版更新了新的密码方式,获取方式也进行了更改，即无法查看原有密码。点击此按钮即可生成新的随机密码。
4. 版本信息：点击即可在日志输出中查看。

### 使用rclone挂载

alisthelper提供了rclone基本操作支持，允许你将alist提供的WebDAV作为网络驱动器使用，控制面板按钮的功能和alist类似

> [!NOTE]
> 关于AList的WebDAV服务，请查看[WebDAV | AList文档](https://alist.nn.ci/zh/guide/webdav.html) ；关于Rclone的详细内容，请参考[Rclone网站](https://rclone.org/)的文档。特别是[rclone mount](https://rclone.org/commands/rclone_mount/)

> [!WARNING]
> 请注意，由于各大网盘服务商的用户政策复杂性，频繁的文件操作可能违反某些服务商的用户政策，请在完全了解您的网盘服务商的用户政策后使用！

请先将rclone放置于AList同一目录下，长按设置中的AList工作目录即可打开对应的目录。

完成使用后，推荐在Web GUI中配置。


#### 配置

> [!NOTE]
> 演示使用的AList添加了一个路径为`root/example`的存储，添加了一个名称密码均为dav的有读写webdav权限的账号。

> [!IMPORTANT]
> 要在 Windows 上运行 rclone mount，您需要下载并安装[WinFsp](https://winfsp.dev/rel/)。WinFsp 是一个开源的 Windows 文件系统代理（Windows File System Proxy）。

要打开rclone Web GUI，可以使用`rclone rcd --rc-web-gui`；
alisthelper默认的rclone启动命令也是`rclone rcd --rc-web-gui`，在alisthelper挂载选项卡中点击启动即可打开，如下图所示：
![rclone-web-gui](https://github.com/Xmarmalade/alisthelper/assets/16839488/91069a32-a8e3-473f-ab9f-de69a5425f20)
点击Configs，进入配置模块，添加配置，在第一个选项卡中可以选择配置的名称和类型，这里用example作为名称（您可以自行选择）；类型选择WebDAV：
![image](https://github.com/Xmarmalade/alisthelper/assets/16839488/703ba9fc-02c1-48ad-a27d-383245fdaf00)
路径可输入`http://localhost:5244/dav`，名称可设置为AList，用户名密码输入先前已经添加的dav账号，如下图所示：
![image](https://github.com/Xmarmalade/alisthelper/assets/16839488/4a74583b-f31e-4bf3-81fd-339befcfad33)
此时可以看到添加了存储，如下图所示：
![image](https://github.com/Xmarmalade/alisthelper/assets/16839488/36a55013-5a04-451b-a1ab-47e303c85f54)

此时rclone配置已经创建完成，先关闭rclone，在设置中的Rclone启动参数列表中输入`rclone mount example:/ W:`，点击保存即可开始挂载。部分网盘需要特别的参数设置才能使用，您可以自行查找他们的挂载方法。









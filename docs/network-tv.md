# Turbo TV · 网络电视卡带

适用于支持 `video_open_stream` 的 Turbo8 开发版本。已安装的旧版本需要更新，旧的 Web 游戏需要再次导出。

## 观看与换台

1. 在 PLAYER 打开 Turbo TV，首台 DW English 会自动开始缓冲。方向键选择频道，A 收看，B 停止。触屏可点底部两侧选台，点画面收看。
2. 原版卡带的预设频道可以直接收看，包括 CCTV-4 美洲、大爱电视、CGTN Documentary 和 TV5MONDE Chefs。Big Buck Bunny 是点播样片。添加自定义地址或修改调台脚本后，桌面版首次连接相应域名时点 **CONNECT**。
3. 打开编辑器的 **RESOURCES → channels.json**。每个频道有显示名 `name`、类别 `kind` 和公开 HTTPS HLS 播放地址 `url`。填入播放清单地址，保存卡带并重新运行。频道选择逻辑在 **CODE → tuner.js**，画面布局在 **screen.js**。

## 各端播放条件

| 平台 | 播放条件 |
| --- | --- |
| macOS / Windows 桌面 | 应用自带对应架构的解码器，玩家直接打开卡带即可。支持 Apple Silicon、Intel Mac 和 Windows x64。支持含视频的明文 MPEG-TS HLS，可带复用音频。适配卡带的解码输出是 256×144、15 fps。单段最多 20 秒、8 MiB。 |
| Web 游戏导出 | 从 PUBLISH 导出 Web Game，将 ZIP 解压并通过 HTTP(S) 提供。支持 MSE 的浏览器使用导出包内的 hls.js，也可使用浏览器原生 HLS。流的播放清单和分片服务都要允许跨域读取，并使用浏览器可解码的格式。 |
| Android | 可在支持 HLS 的手机浏览器打开 Web 导出。独立游戏 APK 的 WebView 导出模板为使用流的游戏添加网络权限。原生 Turbo8 Android 编辑器暂未提供网络电视解码器。 |

源站、地区、网络和设备编解码能力都会影响可播放性。验收时区分有画面、有音轨、实际听感，以及具体的平台和浏览器。

## 在自己的卡带里使用

```js
function _init() {
    video_view(0, 0, 256, 144);
}

function _update() {
    if (btnp(4) && video_state().can_stream) {
        video_open_stream('https://dwamdstream102.akamaized.net/hls/live/2015525/dwstream102/index.m3u8');
    }
    if (btnp(5)) video_stop();
}
```

在卡带画布范围内调用 `video_view`。调用 `video_open_stream` 返回 true 表示请求已提交。用 `video_state().status` 显示缓冲、播放和错误，用 `video_state().error` 说明失败原因。再次调台可以重试。音量用 `video_volume(0..1)`。直播没有固定时长，也不提供进度条拖动。

## CODE 和 RESOURCES 的文件夹

普通卡带也有 **RESOURCES**。点 **IMPORT…** 可导入一个文件、多选文件或一整个文件夹。先选目标目录，或在导入窗口指定卡带内的目标路径。整目录导入会保留层级。选中文本资源可以编辑，图片可预览。

**CODE** 和 **RESOURCES** 的 **FOLDER** 工具栏都支持新建文件夹、重命名或移动文件夹，以及确认后删除整个子树。移动资源后检查脚本中引用旧路径的字符串。图片资源在 RESOURCES 中管理。

## English

Open Turbo TV in PLAYER to start the first station automatically. Use the arrows to browse, A to tune, and B to stop. Touch the lower corners to select a station and tap the picture to tune. Desktop opens the stock presets directly and asks before connecting to custom station hosts. Edit **RESOURCES → channels.json**, save, and run again. The tuner and screen are ordinary editable JavaScript files.

The macOS and Windows x64 builds include a decoder for clear multiplexed MPEG-TS HLS. Standalone Web exports include hls.js for MSE or use native HLS. Serve the extracted export over HTTP(S) and choose an HTTPS source with CORS-enabled playlists and segments. Android browsers and the standalone WebView depend on device codec support. The native Android editor reports streaming unavailable without a decoder.

In CODE and RESOURCES, use the FOLDER toolbar to create, rename, move or recursively delete a directory. In RESOURCES, IMPORT accepts single files, multiple files or a directory tree. Check script references after changing paths.

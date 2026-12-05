# music-library

> 个人音乐库（支持跨平台播放器）

------


## 0x00 前言

个人音乐库，提供「电音放映室」网页播放器，也可通过 Docker、MusicPlayer2 和 mStream 播放。

**禁止商用**！！！**禁止商用**！！！**禁止商用**！！！

**禁止商用**！！！**禁止商用**！！！**禁止商用**！！！

**禁止商用**！！！**禁止商用**！！！**禁止商用**！！！

> 如果希望自用，可以移步 Fork 这个纯净仓库 [Github Pages Music Player](https://github.com/EXP-Tools/github-pages-music-player)


## 0x10 前置准备

1. 把 MP3 文件放到 `custom` 分支的 `static/` 子目录
2. 执行 `python -m pip install -r ./py/requirements.txt` 安装必要依赖
3. 执行 `python ./py/fix_metadata.py` 自动修复音乐文件的元数据
4. 执行 `python ./py/gen_music_list.py` 生成带时间戳的歌单 `static/music_list_*.json`，同时更新 `js/player.js` 中的歌单地址
5. 执行 `python ./py/gen_login.py` 生成网页播放器的登录账密

> 本地快速测试： `python -m http.server 8000` 可以搭建简单的 web 服务，然后访问 http://127.0.0.1:8000/ 即可

## 0x20 GitHub Pages 在线播放器

[打开电音放映室](https://exp-res.github.io/music-library/)，使用现有账号登录。

- 按分类浏览曲库，或按歌名、歌手和专辑搜索。
- 支持播放队列、最近播放、收藏、随机播放、列表循环和单曲循环。收藏和播放记录保存在当前浏览器。
- 滚动歌曲列表时，搜索栏和曲库表头会吸顶，播放中的实时频谱保持可见。
- PC 端在右侧显示同步歌词。手机端可用底部播放器切歌、拖动进度和展开完整歌词。

**桌面端**

![PC 端滚动播放时的吸顶表头、实时频谱和右侧同步歌词](./images/player-desktop.png)

**手机端**

<img src="./images/player-mobile.png" width="360" alt="手机端滚动播放时的吸顶表头、实时频谱和底部播放器">

GitHub Pages 从 `master` 发布网页。音频、专辑封面和歌词保存在 `custom` 分支的 `static/` 下，由播放器直接读取。提交新的歌曲后，[歌单更新工作流](https://github.com/EXP-Res/music-library/blob/custom/.github/workflows/update_music_list.yml) 会生成索引，将歌单 JSON 和播放器的歌单地址同步到 `master`。

## 0x30 Docker 本地播放器

1. 本地安装 docker 和 docker-compose
2. 执行 [`bin/build.sh|ps1`](./bin/build.sh) 构建镜像
3. 执行 [`bin/run.sh|ps1`](./bin/run.sh) 运行容器环境
4. 访问 http://127.0.0.1:7080 ，填入登录账密即可

Docker 使用同一套网页播放器，界面见上方截图。


## 0x40 MusicPlayer2 播放器

1. 安装 [MusicPlayer2](https://github.com/zhongyang219/MusicPlayer2/wiki) 
2. 使用此软件加载 [`static`](./static/) 目录下的音乐文件

![](./images/02.jpg)

![](./images/03.jpg)

![](./images/04.jpg)

之所以推荐这款软件，是因为可以很方便修改音乐文件的元数据、下载歌词和专辑封面图片，然后直接提供给 GitHub Pages 或 Docker 播放器使用

> 更新元数据、歌词或封面后，需要重新生成带时间戳的歌单 `static/music_list_*.json`，同时更新 `js/player.js` 中的歌单地址


## 0x50 mStream 播放器

1. 本地安装 docker 和 docker-compose
2. 参考 [mstream-docker](https://github.com/lyy289065406/mstream-docker) 的指引部署
3. 访问 http://127.0.0.1:9000 ，填入登录账密
4. 在页面的 File Explore 加载 [`static`](./static/) 目录下的音乐文件

![](./images/05.jpg)

> mStream 适合在本地维护自定义歌单。


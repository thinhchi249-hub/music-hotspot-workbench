# 热点监控工作台

**大冰的小屋** · 面向音乐创作者的 Codex Skill

把热门音乐、短视频用歌、话题和可复拍作品整理成一份可按天切换的本地工作台。首屏先读今日精选，再展开来源、榜期和原帖证据。

## 安装使用

下载并解压 [music-hotspot-workbench.zip](music-hotspot-workbench.zip)，把解压后的 `music-hotspot-workbench` 文件夹复制到电脑上的 `.agents/skills`，再开启新的 Codex 对话。采集需要 Python 3.9 或更新版本、curl 和网络。

在 Codex 里输入：

> 用 $music-hotspot-workbench 跑一份今天的音乐热点日报，保存到当前项目。

需要每天自动采集时，可以在你自己的 Codex 对话里安排采集时间。日报完成后，用浏览器打开输出的「热点监控工作台.html」。

Skill 定义在解压后的 `SKILL.md`。来源与口径在 `references/sources.md`。

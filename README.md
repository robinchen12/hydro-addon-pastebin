# 代码分享

> pastebin 1.0.1 · HydroOJ 插件

代码分享 / 剪贴板

## 演示视频

> [观看中文配音介绍视频](https://github.com/robinchen12/hydro-addon-pastebin/releases/tag/video)（1280×720，约 1 分钟）

## 功能

- 代码分享 / 剪贴板

## 路由

`/paste/create`、`/paste/manage`、`/paste/detail/:id`

## 安装

```bash
# 1. 放进 Hydro 的 addons 目录
git clone https://github.com/robinchen12/hydro-addon-pastebin.git /root/.hydro/addons/pastebin

# 2. 登记到 /root/.hydro/addon.json 的 addons 数组
#    形如 "/root/.hydro/addons/pastebin"

# 3. 重启
pm2 restart hydrooj
```

## 配置

安装后在「控制面板 → 系统设置」中搜索 `pastebin` 对应的配置项。部分插件需要先安装同站点的其他插件（如宠物/课程依赖硬币系统），请按「功能」一节说明准备。

## 兼容

- HydroOJ 5.x Community
- Node.js 18+

## License

MIT，详见 [LICENSE](./LICENSE)

## 致谢

本项目基于 QLUOJ / 33OJ 社区插件 二次开发，原作品版权归原作者所有。

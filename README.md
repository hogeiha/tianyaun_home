# 凤栖凰城田源最终效果图 · VR 全景(静态网页版)

静态化的 VR 全景浏览网页,可直接部署到 GitHub Pages,用手机或电脑浏览器在线观看。
无需服务器、无需数据库,全部内容为纯静态文件。

## 功能

- 13 个全景场景(客厅、入户门厅、餐厨区、主卧、卫生间、儿童房、电竞房、阳台等)
- 底部场景缩略图栏:点击缩略图即可切换场景,支持上一个/下一个
- 点击画面中的文字标签(客厅视角 / 楼梯 / 餐厨区 / 卧室视角 / 露台视角等)弹出实景效果图
- 鼠标/手指拖拽旋转视角、滚轮/双指缩放
- VR 眼镜模式、陀螺仪、自动旋转、背景音乐、全屏

## 部署到 GitHub Pages(约 2 分钟)

1. 在 GitHub 新建一个**公开**仓库(如 `vr-tour`,注意:免费版 Pages 仅支持公开仓库)
2. 将本文件夹内**所有文件**上传到仓库根目录(可用网页端拖拽上传,或 git 推送)
3. 进入仓库 **Settings → Pages**
   - **Source**:`Deploy from a branch`
   - **Branch**:`main` → `/ (root)` → Save
4. 等待 1~2 分钟,访问:

   ```
   https://<你的用户名>.github.io/<仓库名>/
   ```

   手机、平板、电脑浏览器均可直接打开。

## 用 git 推送(可选)

```bash
git init
git add .
git commit -m "VR tour"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

## 目录结构

```
index.html          入口页面
tour.js             krpano 全景播放引擎
pano.xml            全景场景配置(13 个场景)
hotspot_data.js     热点实景图数据
skin/               播放器皮肤与界面
plugins/            播放器插件
pano/               全景图片(每场景 6 张立方体面 + 预览图)
hotspot/            热点标签图标
hotspot_img/        热点实景效果图
music/              背景音乐
```

## 说明

- 本页面为静态资源,已针对手机加载优化(全景图与实景图已压缩,总体积约 11 MB)
- 内容版权归原作者(建E网)所有,仅限获得授权的人员在授权范围内使用,请勿用于商业传播

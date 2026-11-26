# christmas-tree · v17.6

一个**单文件**圣诞树动画网页，纯原生 Canvas 2D 手写伪 3D 渲染，零外部依赖、零构建步骤，双击 `index.html` 就能看。

## 画面构成

- **7 条螺旋彩灯串**：1120 颗灯珠沿圆锥螺旋排布，带追逐流光与独立闪烁
- **松针粒子**：950 枚暗绿粒子填充锥体，形成树的体积感
- **42 颗彩色装饰球**：红 / 蓝 / 绿 / 粉 / 金，带高光与呼吸脉冲
- **星形树顶**：五角星 + 光晕 + 旋转射线
- **环境层**：星空、双层视差飘雪、地面暖光、暗角夜空

## 交互

| 操作 | 效果 |
| --- | --- |
| 拖动 | 水平旋转 / 垂直俯仰 |
| 滚轮 | 缩放（0.62× – 1.9×） |
| 单击 | 撒出一把光粒 |
| 双击 | 暂停 / 恢复自动旋转 |

## 本地运行

直接双击 `index.html`。若需通过 HTTP 访问：

```bash
python -m http.server 8080
# 浏览器打开 http://localhost:8080
```

## 部署到 GitHub Pages

1. 仓库 **Settings → Pages**
2. Source 选择 *Deploy from a branch*
3. Branch 选 `main`，目录选 `/ (root)`，保存
4. 约 1 分钟后访问 `https://<你的用户名>.github.io/christmas-tree-v17.6/`

## License

MIT

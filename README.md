# loonrules

个人自用的 Loon 插件仓库。

## 懂球帝纯净版

用于拦截懂球帝首页及开屏相关广告接口，适用于 iOS / iPadOS 上的 Loon。

- **插件文件：** [dongqiudi.plugin](./dongqiudi.plugin)
- **导入地址：** https://raw.githubusercontent.com/magical-messi10/loonrules/main/dongqiudi.plugin
- **作者：** [mm10](https://github.com/magical-messi10)

### 使用方法

在 Loon 的插件管理中添加上面的导入地址并启用；也可以在配置文件的 `[Plugin]` 部分加入：

```ini
https://raw.githubusercontent.com/magical-messi10/loonrules/main/dongqiudi.plugin, enabled=true
```

确保 Loon 的复写与 MitM 已开启，MitM 证书已安装并信任。插件声明的解密域名为：

```ini
ap.dongdianqiu.com, ap.dongqiudi.com
```

启用后，从后台划掉懂球帝，再重新打开查看效果。

### 规则说明

当前插件通过 URL 复写拒绝以下接口前缀：

| 域名 | 路径前缀 |
|---|---|
| `ap.dongdianqiu.com` | `/plat/v4` |
| `ap.dongqiudi.com` | `/plat/v` |

规则按接口前缀匹配，不保证覆盖所有广告；App 接口变化也可能影响效果。若出现页面加载或功能异常，可先停用此插件进行对照排查。

本插件为个人自用规则。

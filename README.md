# 光启云境

[全屋漫游](https://isjoen.github.io/home/) · [尺度实验](https://isjoen.github.io/home/scale/)

使用新版 Safari、Chrome 或 Edge 通过 HTTPS 访问。网页自动载入模型，无需输入密码。

## 商品试搭

打开[商品导入](https://isjoen.github.io/home/#products)，粘贴淘宝、天猫或京东商品链接后点「自动查询」。也可以直接查看[小佩 MAX 3](https://isjoen.github.io/home/#max3)和[阳台仓储间](https://isjoen.github.io/home/#storage)。选「更新已有家具」可沿用原来的位置与朝向。新增或替换后，可在户型图中调整位置和查看碰撞提示。

桌面 Chrome 或 Edge 的[商品采集扩展](https://isjoen.github.io/home/guangqi-shop-1.2.zip)目前只支持[原域名入口](https://joen.site/home/)，在 GitHub Pages 直连地址下不会启用。解压后在扩展管理页启用开发者模式，加载解压的文件夹，再刷新漫游。发起查询后，请在商城自己的页面完成登录或验证。扩展会等待最多 150 秒，将识别出的商品资料送回漫游。它不读取登录凭据，也不执行购买。

页面规格和标价以采集时可核对的信息为准。未确认的价格留空，同店推荐或海外参考价格不参与采购合计。模型缺少的结构细节按类别估算，不能直接用于施工。

## 访问范围

这是公开的 GitHub Pages 网站。漫游文件使用 AES-GCM 加密，网页随附自动解密所需的密钥。任何人都能查看和保存模型。

## 发布

Pages 使用 `main` 分支根目录。一起发布 `index.html` 和它引用的 `view-*.bin`，保留 `.nojekyll`。更新时同时发布页面链接的扩展压缩包，保留上一版的加密文件，供尚未刷新的旧页面加载。请勿在仓库中提交原始图纸、口令或未加密的模型。

## 本地数据

家具方案和采购记录由浏览器按网站分别保存。切换 joen.site 和 isjoen.github.io 时，两个地址的本地数据相互独立。更换设备或浏览器前，可以在采购清单里备份方案，再到新设备上导入。

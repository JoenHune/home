# 光启云境

[全屋漫游](https://joen.site/home/) · [尺度实验](https://joen.site/home/scale/)

使用新版 Safari、Chrome 或 Edge 通过 HTTPS 访问。网页自动载入模型，无需输入密码。

## 商品试搭

打开[商品导入](https://joen.site/home/#products)，粘贴淘宝、天猫或京东商品链接后点「自动查询」。也可以直接查看[小佩 MAX 3](https://joen.site/home/#max3)和[阳台仓储间](https://joen.site/home/#storage)。选「更新已有家具」可沿用原来的位置与朝向。新增或替换后，可在户型图中调整位置和查看碰撞提示。

小佩 MAX 3 的商品预览支持正面、斜侧、侧面和拖动旋转。已核实的商品和规格使用专用模型，旧方案中明确标注同款的初始家具也会自动识别。更换链接后，未核实的规格只显示通用模型。整机按商品规格图建模，入口参考 [PETKIT 官网](https://www.petkit.com/products/purobot-max-3-automatic-cat-litter-box)，外壳曲面和内部细节按照片拟合。

桌面 Chrome 或 Edge 的[商品采集扩展](https://joen.site/home/guangqi-shop-1.2.zip)仅在 `joen.site/home/` 下启用。解压后在扩展管理页启用开发者模式，加载解压的文件夹，再刷新漫游。发起查询后，请在商城自己的页面完成登录或验证。扩展会等待最多 150 秒，将识别出的商品资料送回漫游。它不读取登录凭据，也不执行购买。

页面规格和标价以采集时可核对的信息为准。未确认的价格留空，同店推荐或海外参考价格不参与采购合计。模型缺少的结构细节按类别估算，不能直接用于施工。

## 访问范围

这是公开的 GitHub Pages 网站。漫游文件使用 AES-GCM 加密，网页随附自动解密所需的密钥。任何人都能查看和保存模型。

## 发布

Pages 使用 `main` 分支根目录。一起发布 `index.html` 和它引用的 `view-*.bin`，保留 `.nojekyll`。更新时同时发布页面链接的扩展压缩包，保留上一版的加密文件，供尚未刷新的旧页面加载。请勿在仓库中提交原始图纸、口令或未加密的模型。

更新后，在[个人主页仓库](https://github.com/isJoen/joenhune.github.io/actions/workflows/deploy.yml)重新运行「Deploy to GitHub Pages」，同步 `joen.site/home/` 和 `joen.site/home/scale/`。备用的 [Pages 直连入口](https://isjoen.github.io/home/)由本仓库独立发布。

## 本地数据

家具方案和采购记录由浏览器按网站分别保存。切换 joen.site 和 isjoen.github.io 时，两个地址的本地数据相互独立。更换设备或浏览器前，可以在采购清单里备份方案，再到新设备上导入。

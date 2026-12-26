# 亲签门店 SLA 工作台

在线地址：https://lidesheng8.github.io/qinqian-sla-dashboard/

## 默认原始表
- `default-sign.xlsx` 是网站自带的默认原始表（当前为「续约池12.24(2).xlsx」，页面自动读取其「新签看」工作表）。
- 浏览器中尚未上传过自己新签表的访客，打开网站会自动加载 `default-sign.xlsx`。
- 访客上传新表后，数据只保存在各自浏览器 localStorage 中，不会被默认表覆盖。
- 如需替换网站的默认原始表：将新的 Excel 重命名为 `default-sign.xlsx` 替换本仓库同名文件并推送即可。

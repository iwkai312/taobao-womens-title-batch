# 安装与使用

## 安装

1. 下载 [taobao-womens-title-batch.skill.zip](./taobao-womens-title-batch.skill.zip)。
2. 解压出 `taobao-womens-title-batch` 文件夹。
3. 复制到 Codex Skills 目录：
   - Windows：`%USERPROFILE%\.codex\skills\taobao-womens-title-batch`
   - macOS/Linux：`~/.codex/skills/taobao-womens-title-batch`
4. 新建一个 Codex 任务后开始使用。

## 使用方式

给 Codex 提供一批淘宝商品 ID、生意参谋关键词表，以及可选的标题偏好或禁用词。Skill 会负责商品链接构造、逐条浏览器读取、页面类目识别、商品图片与基础信息提取、标题生成、校验和 CSV/XLSX 导出。

## 注意事项

- 实时读取依赖可用且已登录的浏览器会话，以及用户本人对淘宝页面的访问权限。
- 淘宝登录、验证码、反爬限制、地区限制或动态渲染可能影响读取。
- 类目优先采用网页声明的证据，不会只凭商品图片猜测。
- 仓库不包含私人词表、淘宝账号数据、Cookie 或原项目其他文件。
- 当前仓库尚未附加开源许可证；进一步转载、修改或再分发前请联系仓库所有者。

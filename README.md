# citycraft

根据产品内容与城市风格库，制作有清晰视觉方向、从导航到页脚完整的落地页。

完整执行规则见 [SKILL.md](SKILL.md)。

## 配置、依赖与使用边界

基础创作无需账号。可选本地预览需要 Python 3.10+；Windows 包装入口也复用 Python 实现。网页中的字体和 GSAP CDN 会产生外部请求，离线需求应使用本地资源。

复用用户已经选择的产品与风格。预览只在本机提供页面；结果必须来自当前会话提交。模板评价、价格和客户 Logo 不是真实业务证据。

使用示例：

```text
用 citycraft 给我的记账产品做首尔风格落地页，产品名为简账，保留手机优先布局。
```

## GitHub 安装

把 [仓库地址](https://github.com/oil-oil/citycraft) 交给 Agent，要求按 README 安装；也可运行：

```bash
npx skills add oil-oil/citycraft
```

安装后由宿主重新加载 Skill。
## 延伸阅读

关于品牌官网视觉方向与 AI 界面设计的拆解，可以参考 [Oil Book](https://book.oiloil.org/?utm_source=github&utm_medium=referral&utm_campaign=citycraft-readme)：

- [《怎样用 AI 做出有艺术感的官网：Oil Art Landing 实现思路分享》](https://book.oiloil.org/blog/oil-art-landing?utm_source=github&utm_medium=referral&utm_campaign=citycraft-readme)
- [《如何使用 AI 做出有高级感的设计》](https://book.oiloil.org/articles/ai-ui-design?utm_source=github&utm_medium=referral&utm_campaign=citycraft-readme)

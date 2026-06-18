# SKill

Amazon 广告运营 skill 合集，供 Claude Code / 支持 skill 的 AI 客户端使用。

## 文件

### `ca-glue-negative-keywords-V2.skill`

亚马逊广告搜索词报告否词标注 skill，专为 CA 胶（氰基丙烯酸酯）卖家设计。

**触发场景**：上传亚马逊搜索词报告（`.xlsx`），需要批量标注"否 / 不否 / 待人工"。

**支持的报表格式**：
- 文件命名如 `FIX*.xlsx`、`LMQ*.xlsx`
- Sheet 名如 `USSP`、`USSB`、`CASP`、`CASB`、`AUSP`、`AUSB`、`DESP`、`DESB` 等多站点格式

**标注规则**：
- 有订单的行：跳过（不否）
- 与 CA 胶不兼容的材质/用途词：否
- CA 胶兼容的场景词、品牌词：不否
- 边界模糊的词：待人工

**使用方式**：将此 skill 放入 Claude skill 目录，上传搜索词报告后直接说"帮我打否词标注"即可。

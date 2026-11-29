# 跨厂扭力夹的工装配对和磨损配额

hold 和 torque 均带 action、installation。成本是合成寿命格。turn 表实际电机转动，received 表工位已收物理工具。 detach 表示已卸下，未交回工位仍不可另领。clean 消耗寿命格，不重置寿命。

资料目录 inputs 包含 fixture.json。资料入口只检查文件和 JSON 外层格式。

## 本地运行

使用 Node.js 22 和 npm 安装锁定环境、检查资料并运行测试。

```sh
npm ci --ignore-scripts --no-audit --no-fund
node inspect-inputs.mjs
npm test
```

可向检查入口传入另一个资料目录。输出包含相对文件名及字节数，错误会附上文件名。

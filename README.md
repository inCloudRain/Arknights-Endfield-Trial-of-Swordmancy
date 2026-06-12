# Trial of Swordmancy Simulator & Solver

# 选剑演武模拟与求解器

A single-page local simulator and deterministic solver for **Trial of Swordmancy**, an event in **Arknights: Endfield**.
这是一个用于《明日方舟：终末地》活动 **“选剑演武 / Trial of Swordmancy”** 的本地单网页模拟与确定性求解器。

**[点此使用/Click here to use](https://incloudrain.github.io/Arknights-Endfield-Trial-of-Swordmancy/)**

## Features

## 功能特点

* Runs entirely in one local HTML file.

* 完全通过单个本地 HTML 文件运行。

* No server, installation, or network connection required.

* 无需服务器、无需安装依赖、无需联网。

* Uses deterministic dynamic programming, not Monte Carlo simulation.

* 使用确定性动态规划求解，而非蒙特卡洛随机模拟。

* Enumerates all possible draw outcomes and computes the optimal expected value.

* 枚举所有可能抽牌结果，并计算最优期望收益。

* Supports random draw, manual card draw, settlement, restart, multiplier selection, and multiplier locking.

* 支持随机抽牌、指定抽牌、结算、放弃重开、倍率选择与倍率锁定。

* Supports configuration import and export.

* 支持配置导入与导出。

## Usage

## 使用方式

Open `index.html` directly in a browser, or use the deployed [online page](https://incloudrain.github.io/Arknights-Endfield-Trial-of-Swordmancy/) if available.
直接用浏览器打开 `index.html`，或使用已部署的[在线页面](https://incloudrain.github.io/Arknights-Endfield-Trial-of-Swordmancy/)。

After changing the rule or deck configuration, click **Apply Configuration and Reset**.
修改规则或牌堆配置后，点击 **应用配置并重置**。

Click **Solve Current State** to compute the best action for the current state.
点击 **计算当前状态最佳行动** 来求解当前状态下的最佳行动。

Enable **Auto Solve After Draw** to automatically recompute the best action after each draw.
启用 **抽牌后自动运行求解** 后，每次抽牌后会自动重新计算最佳行动。

## Solver

## 求解器

The solver computes the maximum expected future reward from the current state.
求解器会计算从当前状态开始的最大期望后续收益。

The state includes the remaining deck, current remainder, drawn card count, multiplier state, lock state, remaining settlements, remaining doubles, and remaining restarts.
状态包括剩余牌堆、当前余数、已抽张数、倍率状态、锁定状态、剩余结算次数、剩余加倍次数和剩余放弃重开次数。

For a draw action, the solver enumerates every possible card that can be drawn and weights each next state by its exact probability.
对于抽牌行动，求解器会枚举所有可能抽到的牌，并按精确概率加权每个后继状态。

For settlement and restart actions, the deck is reset according to the configured initial deck.
对于结算和放弃重开行动，牌堆会按配置的初始牌堆重置。

## Disclaimer

## 免责声明

This is an unofficial fan-made tool for research and entertainment.
本项目是非官方玩家自制工具，仅用于研究和娱乐。

**Arknights: Endfield** and related content belong to their respective rights holders.
**《明日方舟：终末地》** 及相关内容版权归其权利方所有。

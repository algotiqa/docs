![Overview](image/logo-text.jpg)

## Introduction

**Algotiqa** is a platform specifically designed for algorithmic trading. The idea is to design a platform that helps
algo traders to:

- Write trading systems, using a simple IDE and leveraging a programming language specifically designed for trading
- Run them in a sandbox, taking data from a data provider and executing trades in a broker
- Monitor all activities, alerting traders when new issues arise
- Manage the portfolio, automatically selecting which systems should be activated and which ones should be deactivated

What you won't find here:
- All tools needed for a discretionary trader (like technical analysis, sketching on charts)

Even though the platform is designed to be generic, we will initially focus on **Futures trading**. Demand for other instrument types (*options*, *stocks*, *forex*, *crypto*) will be addressed later, when the platform will be mature and stable enough on Futures.

![](image/overview.png)

## Goals

Simply stated, the **Algotiqa** platform will try to address all pain points of current systems. Specifically:

- No need to manually rollover any contract. The platform will automatically roll contracts a few days before expiration
- No need for continuous contracts or custom futures. The platform will automatically build continuous contracts on the fly
- As a consequence of the previous bullet, no need to reload continuous contracts at every rollover
- Money (costs, point value) at broker level. This allows traders to use data from big contracts (like ES, NQ, CL, GC,
  ...) when trading micro instruments (like MES, MNQ, MCL, MGC, ...)
- No need to turn on/off trading systems. This can be done automatically specifying filters
- Robustness: a trading system's position must never go out of sync with the associated position in the broker
- The lack of easy programming languages specifically designed for trading
- Missing of deep monitoring tools and alerting systems
- Missing of a development environment focused at crafting trading systems


## Documentation

[Documentation pages, with tutorials and guides](https://algotiqa.github.io/)


## Demo server

There is a demo server [here](https://demo.algotiqa.com:8443/) that you can use to play with the platform. This server is populated with metrics of a few real trading systems, so you have something to watch. The credentials of the demo account are **demo** / **Algo$demo** . Please, use this account just to view the capabilities: don't modify or delete the content there (the account is read+write). 

If you want to experiment creating objects, you can create a new account. Custom accounts can be created directly from the login page.


## Current status

The platform is under active development and the implemented features can be seen from the screenshots below.

Currently, the platform can be used to:
- Periodically connect to an external trading system to collect metrics
- Analyze the collected metrics
- Monitor the profit and loss of all systems
- Connect to Tradestation™ to retrieve products and their data

What is under development (in this order):
- Portfolio management
- Tiq
- The IDE
- The trading engine


## License

In the spirit of open source software, all platform components will be free under the **Elastic License 2.0 (ELv2)**. We believe in the community and in collaboration, without which a platform like this won't be possible. 

* **For individuals and traders:** Usage is completely free for both personal and commercial purposes (including trading for personal profit).
* **For companies and competitors:** Offering this platform as a managed service (SaaS) or as a Cloud service to third parties is strictly prohibited.

For further details, please consult the [LICENSE](https://github.com/algotiqa/docs/blob/main/LICENSE.md) file in this repository.

## Contributing

For contributing guidelines, see [CONTRIBUTING](https://github.com/algotiqa/docs/blob/main/CONTRIBUTING.md)

## Screenshots

<details>
<summary><b>Home</b></summary>

![](screenshots/home.png)
</details>

<details>
<summary><b>Connections</b></summary>

![](screenshots/connections.png)

![](screenshots/connections-view.png)
</details>

<details>
<summary><b>Data products</b></summary>

![](screenshots/data-products-view.png)

![](screenshots/data-products-chart.png)
</details>

<details>
<summary><b>Broker products</b></summary>

![](screenshots/broker-products-view.png)
</details>

<details>
<summary><b>Trading systems dashboard</b></summary>

![](screenshots/trading-systems.png)
</details>

<details>
<summary><b>Performance metrics</b></summary>

![](screenshots/performance-equity.png)

![](screenshots/performance-rolling.png)

![](screenshots/performance-distribution.png)
</details>

<details>
<summary><b>Quality analysis</b></summary>

![](screenshots/quality-analysis.png)
</details>

<details>
<summary><b>Simulation</b></summary>

![](screenshots/simulation-equities.png)

![](screenshots/simulation-drawdown.png)
</details>

<details>
<summary><b>Trade analysis</b></summary>

![](screenshots/trade-analysis-equities.png)

![](screenshots/trade-analysis-run-ups.png)
</details>

<details>
<summary><b>Trading filters</b></summary>

![](screenshots/trading-filters.png)
</details>

<details>
<summary><b>Bias analysis</b></summary>

![](screenshots/bias-analysis.png)
</details>

<details>
<summary><b>Market analysis</b></summary>

![](screenshots/market-analysis.png)
</details>

<details>
<summary><b>Position sizing</b></summary>

![](screenshots/position-equity.png)

![](screenshots/position-drawdown.png)

![](screenshots/position-optimization.png)
</details>

<details>
<summary><b>Import / export</b></summary>

![](screenshots/import-export.png)
</details>

<details>
<summary><b>Accounts</b></summary>

![](screenshots/accounts-list.png)

![](screenshots/accounts-view.png)
</details>

<details>
<summary><b>Portfolios</b></summary>

![](screenshots/portfolios-list.png)

![](screenshots/portfolios-view.png)
</details>





<details>
<summary><b>Allocations</b></summary>

![](screenshots/allocations-list.png)

![](screenshots/allocations-view-health.png)

![](screenshots/allocations-view-filters.png)

![](screenshots/allocations-view-correlations.png)

![](screenshots/allocations-view-positions.png)
</details>

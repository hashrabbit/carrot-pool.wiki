**[HOME](https://github.com/hashrabbit/carrot-pool/wiki/Home) | [INSTALL](https://github.com/hashrabbit/carrot-pool/wiki/Carrot-Pool-Install) | [API](https://github.com/hashrabbit/carrot-pool/wiki/API) | [POOL CONFIG](https://github.com/hashrabbit/carrot-pool/wiki/Pool-Config) | [SERVER CONFIG](https://github.com/hashrabbit/carrot-pool/wiki/Server-Config) | [STRATUM](https://github.com/hashrabbit/carrot-pool/wiki/Stratum)**


---

## 🎬 Start
* [README](https://github.com/hashrabbit/carrot-pool/blob/main/README.md)

## 🪜 Step-by-Step Guide
* [Complete Guide to Mining Pools]()


## 🍿 Features

**Mining Pool**

- [X] **Address Authentication** | no user account/logins/registration
- [X] **Automated Payouts** | pool yield sent to multiple coin addresses
- [X] **Multiple Daemons** | redundant transaction builds
- [X] **PPLNT** | reward processed per valid timeshare submitted
- [X] **Shares & Payouts API** | transparent shares and payouts data using `/stats`
- [X] **Stratum v1** | [pool plugin](https://github.com/hashrabbit/carrot-pool-stratum) & worker protocol using JSON methods 
- [ ] **Web Frontend** | [carrot-pool-ui]() dashboard built on vue.js

**Stratum Protocol**
- [X] **Asicboost Support** | `version-rolling` `.multi_version` stratum mining method
- [X] **GetBlockTemplate** | standard mining protocol template
- [X] **GetMiningCandidate** | improves response time & handles huge volumes of txns
- [X] **IP Moderation** | auto ban IPs submitting invalid shares
- [X] **Miner ID** | allows miners to build up a reputation over time
- [X] **Share Limiter** | variable difficulty to optimize worker rigs

## 📌 Server Requirements

|   | 🔨 Testnet (Minimum) 	| 🦺 Mainnet (Recommended) |
|:------------	|:-------	|:-------
| **Processor** | `8 Core CPU` | `16 Core CPU` |
| **RAM** | `6GB RAM` & `10GB Swap` | `64GB RAM` & `64GB Swap` |
| **Hard Drive** | `500GB` | `3TB+` |
| **Internet** | `100Mbit+` (up/down) | `1Gbit+` (up/down) |


## 🥽 Credits
Maintained by [HashRabbit Dev Team](https://github.com/hashrabbit).

Thanks to [Zone117x](https://github.com/zone117x), [Blinkhash](https://github.com/blinkhash) and all NOMP contributors.
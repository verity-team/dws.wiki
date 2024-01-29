# The truth memes token backend

Hello :smile: the purpose of this write-up is to explain how and why the [truthmemes.io backend](https://github.com/verity-team/dws) was built.

This article is primarily for fellow software devs (who wish to build on top of it) or for devops engineers (who need to run / operate it).

All of the [truthmemes.io](https://truthmemes.io) software is open source. We are happy to contribute to the ecosystem and encourage others to use our code and build on top of it.

## Overview and purpose

The token backend has been written in [go](https://go.dev/) to facilitate the [`$TRUTH`](https://truthmemes.io) token sale. It is capable of tracking transactions to a configured ETH address and allocating tokens to the sending address accordingly.

The backend consists of the following components:

- `pulitzer`: pulls ETH prices from 6 exchanges on a 1-minute basis and stores them in the database
- `buck`: ETH blockchain crawler, detects `latest` and `finalized` transactions to a configured destination address and stores them in the database (re. `latest` and `finalized` please see this [explanation of ethereum committment levels](https://www.alchemy.com/overviews/ethereum-commitment-levels))
- `delphi`: serves the sales/transaction data from the database via a [REST API](https://app.swaggerhub.com/apis/MUHAREM_1/delphi/1.0.0)

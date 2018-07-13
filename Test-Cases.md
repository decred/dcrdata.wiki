In addition to the unit tests run via `go test`, there are several usage scenarios that should be tested for each proposed change:

* mainnet **fresh sync** in **lite mode**: Start dcrdata with an empty `datadir`.  Run for a few thousand blocks at a minimum.
* mainnet **fresh sync** in **full mode** (`--pg`): Start dcrdata with an empty `datadir` and new PostgreSQL database. Run for a few thousand blocks at a minimum.
* mainnet **sync to best block** in **lite mode**:  Start dcrdata with existing `datadir` and PostgreSQL database.  Allow it to sync and start the explorer listening without error.
* mainnet **sync to best block** in **full mode** (`--pg`):  Start dcrdata with existing `datadir` and PostgreSQL database.  Allow it to sync and start the explorer listening without error.
* All of the above on the current **testnet** (e.g. testnet2).
# Nix build (recommended)

Use the [Nix](https://nixos.org) build if:

1. You don't have Haskell development tools installed, but you do have Nix 
1. You would like to cross-compile a build for Windows, or run the tests under 
1. You would like to quickly grab a build of another branch from the Hydra cache, without needing to build it yourself.

> :bulb: Follow the instructions in
[iohk-nix/docs/nix.md](https://github.com/input-output-hk/iohk-nix/blob/master/docs/nix.md)
to install Nix and set up the IOHK binary cache.

To build the `cardano-explorer-api` for your current platform, use: 

```
nix-build -A scripts.<network>.explorer-api
```

To build the `cardano-submit-api` for your current platform, use:

```
nix-build -A scripts.<network>.submit-api
```

Where `<network>` can be `staging | testnet | mainnet`

If you have no local changes in your git repo, then this will download the build from the Hydra cache rather than building locally.

# Stack Build 

> :warning: Make sure you have the following system dependencies installed and available:
>
> - libsystemd-dev
> - libz-dev
> - libpq-dev
> - libssl-dev

Using [Haskell Stack](https://haskellstack.org/) to build the project: 

```
stack build
```

Alternatively, you can build only a subset of the available executables. In particular:

```
stack build cardano-explorer-api
stack build cardano-submit-api
```

for building the explorer API and the transaction submission API respectively. 

# Cabal Build

> :warning: Make sure you have the following system dependencies installed and available:
>
> - libsystemd-dev
> - libz-dev
> - libpq-dev
> - libssl-dev

Using [Cabal](https://www.haskell.org/cabal/) to build the project: 

```
cabal build
```
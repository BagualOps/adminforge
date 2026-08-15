# AdminForge

[![License: AGPL v3](https://img.shields.io/badge/License-AGPLv3-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![Runtime dependencies: none](https://img.shields.io/badge/runtime%20dependencies-none-brightgreen.svg)](pyproject.toml)
[![SBSeg 2026](https://img.shields.io/badge/SBSeg%202026-Sal%C3%A3o%20de%20Ferramentas-1D496B.svg)](https://github.com/BagualOps/adminforge-sbseg2026)

**Declarative privileged-identity management for Linux server fleets.**

AdminForge manages accounts, SSH keys, groups and sudo permissions across a fleet of Linux
servers from a single operator machine. You declare the access state the fleet should have,
preview the changes that would follow from it, and apply them over SSH. Every operation is
appended to a local history in which each entry carries a hash of the entry before it, so a
later edit to the record is detectable. Nothing is installed on the managed hosts: no agent,
no resident service, only SSH.

> This is the **active development** repository. The frozen version that backs the SBSeg 2026
> paper lives at [BagualOps/adminforge-sbseg2026](https://github.com/BagualOps/adminforge-sbseg2026)
> and is the one to use for reproducing the published experiments.

<p align="center"><img src="docs/img/architecture.png" alt="AdminForge architecture: the operator drives the CLI; Planner and Deployer carry changes to the managed hosts over SSH; the Auditor records and inspects; the Store keeps the declared state and history in local JSON files" width="72%"></p>

## Contents

- [Why](#why)
- [Requirements](#requirements)
- [Install](#install)
- [Quick start](#quick-start)
- [Commands](#commands)
- [Where the state lives](#where-the-state-lives)
- [Architecture](#architecture)
- [Tests](#tests)
- [Documentation](#documentation)
- [Paper](#paper)
- [Citing](#citing)
- [License](#license)

## Why

Access to a server fleet tends to be managed one host at a time: someone edits an
`authorized_keys` file over SSH, someone else adds a line to `/etc/sudoers.d/`, and after a
year nobody can say who can reach what. Configuration-management tools solve this, at the cost
of an agent or a full playbook run against every host just to answer whether anything is
pending.

AdminForge takes the declarative idea and keeps the answer local. The declared state is a set
of JSON files on the operator machine, so `preview` compares intent against the last applied
state without opening a single connection. Only `apply` and `audit` reach the hosts, and both
go over plain SSH.

## Requirements

| | |
|---|---|
| Operator machine | Linux, Python 3.11 or newer, an OpenSSH client (`ssh`, `ssh-keygen`, `ssh-keyscan`) |
| Managed hosts | SSH reachable, one service account with passwordless `sudo` and the operator's public key installed |
| Python packages | none at run time. `pytest` only to run the test suite, `argcomplete` only for shell completion |

## Install

There is nothing to install. AdminForge imports nothing outside the Python standard library,
so it runs straight from a clone with the system Python:

```bash
git clone https://github.com/BagualOps/adminforge.git
cd adminforge
python3 -m adminforge.cli.main --version
alias adminforge='python3 -m adminforge.cli.main'
```

For a real `adminforge` command on your `PATH`, install it in its own environment:

```bash
pipx install .
```

Do not use `pip install --break-system-packages`: it writes into the system Python, which
current distributions protect for a reason.

## Quick start

Before the first `apply`, each host needs one service account whose key AdminForge will use.
That bootstrap step is described in [`docs/QUICKSTART.md`](docs/QUICKSTART.md), along with the
option of reusing an account you already have.

```bash
# who exists, and their keys
adminforge user add --username alice --name "Alice Silva" --email alice@empresa.com
adminforge user key add --username alice --file ~/.ssh/alice.pub

# who they are grouped with
adminforge user-group create --name sysadmins
adminforge user-group add-member --group sysadmins --username alice

# what the fleet is
adminforge server add --hostname web-01 --ip 10.0.0.10 --auto
adminforge server-group create --name producao
adminforge server-group add-member --group producao --hostname web-01

# who reaches what
adminforge permission grant --user-group sysadmins --server-group producao --level sudo

# what would change, and then the change itself
adminforge preview
adminforge apply
```

`preview` is answered from local state and touches no host. `apply` asks for confirmation,
connects over SSH, and records the operation:

```
  OK   web-01    adicionar_chave    alice:SHA256:abc...
operacao: OP-0008
  status: SUCESSO
```

Afterwards, the history can be read back and its hash chain verified:

```bash
adminforge history list
adminforge history show --id OP-0008
adminforge history verify
```

## Commands

Every command carries its own `--help`, for example `adminforge permission grant --help`.

| Command | What it does |
|---|---|
| `user` | Register users, manage their lifecycle and their SSH keys |
| `user-group` | User groups |
| `server` | Server registration |
| `server-group` | Server groups |
| `permission` | Grant, revoke, list and show permissions |
| `sudo-profile` | Named sudo profiles, the allowed commands per role |
| `status` | Counts, pending changes, last operation, state of the history chain |
| `dump` | The full declared state |
| `preview` | The delta, without applying it |
| `apply` | Apply the delta to the servers over SSH |
| `history` | Query the operational history |
| `audit` | Read back what a host actually has, over SSH, read only |

## Where the state lives

The declared state and the history are JSON files under `./state/`, or under whatever
`$ADMINFORGE_STATE` points to. The directory is created with mode `0700` and its files with
`0600`. [`docs/CONFIG.md`](docs/CONFIG.md) lists every environment variable and the layout of
the directory.

## Architecture

One package per responsibility, over a single `domain.py` that holds the entities (users,
keys, servers, groups, grants):

| Package | Responsibility |
|---|---|
| `adminforge/cli/` | The command-line entry points |
| `adminforge/store/` | The declared state and the append-only history |
| `adminforge/planner/` | Diffs the declared state against what the hosts have |
| `adminforge/deployer/` | Applies a plan over SSH |
| `adminforge/auditor/` | Reads back what is installed and reports drift |

Each package sits behind an interface in `adminforge/interfaces/`, so a concern can be
replaced on its own. The reasoning behind the split is in
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Tests

```bash
python3 -m pytest tests/ -q
```

The suite runs offline and needs no Docker. The integration tests under `tests/integration/`
drive a local Docker fleet defined in [`infra/testlab/`](infra/testlab) and run only when
`ADMINFORGE_INTEGRATION=1` is set. Both, plus a check that the installed package declares no
runtime requirements, run on every push through
[`.github/workflows/test.yml`](.github/workflows/test.yml).

## Documentation

| File | What it covers |
|---|---|
| [`docs/QUICKSTART.md`](docs/QUICKSTART.md) | From the clone to the first `apply`, including the SSH bootstrap |
| [`docs/TOOL.md`](docs/TOOL.md) | Command reference |
| [`docs/USAGE.md`](docs/USAGE.md) | Cookbook, one recipe per use case |
| [`docs/ROTEIRO.md`](docs/ROTEIRO.md) | Operating guide for the daily routine |
| [`docs/CONFIG.md`](docs/CONFIG.md) | Environment variables and the state layout |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | The design decisions behind the module split |
| [`docs/SECURITY.md`](docs/SECURITY.md) | What runs where, what is trusted, what to watch |
| [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) | How to propose a change |

The files above are written in Portuguese; this README is the English entry point.

## Paper

AdminForge was published at SBSeg 2026, in the Salão de Ferramentas (the open-source tools
track of the Brazilian Symposium on Information and Computer System Security). The paper
reports a usability evaluation in which five experienced Linux administrators completed a
nine-task workflow without prior training, and a performance evaluation on a local Docker
fleet. A [demonstration video](https://youtu.be/6rs2qtIuMvs), in Portuguese, covers
installation and each command.

The frozen artifact that backs those results, with one command per claim and the reference
data, is [BagualOps/adminforge-sbseg2026](https://github.com/BagualOps/adminforge-sbseg2026).

## Citing

> Ribeiro, R. Q., Kapelinski, C. and Kreutz, D. (2026). AdminForge: Declarative
> Privileged-Identity Management for Linux Server Fleets. In *Anais do XXVI Simpósio
> Brasileiro de Segurança da Informação e de Sistemas Computacionais (SBSeg 2026)*, Salão
> de Ferramentas. Sociedade Brasileira de Computação (SBC).

```bibtex
@inproceedings{ribeiro2026adminforge,
  title     = {{AdminForge}: Declarative Privileged-Identity Management for {Linux} Server Fleets},
  author    = {Ribeiro, Rui de Quadros and Kapelinski, Cristhian and Kreutz, Diego},
  booktitle = {Anais do XXVI Simp\'osio Brasileiro de Seguran\c{c}a da Informa\c{c}\~ao e de
               Sistemas Computacionais (SBSeg 2026), Sal\~ao de Ferramentas},
  year      = {2026},
  publisher = {Sociedade Brasileira de Computa\c{c}\~ao (SBC)},
}
```

[`CITATION.cff`](CITATION.cff) carries the same reference in machine-readable form.

## License

[GNU AGPL-3.0-or-later](LICENSE).

# Project map and checks

[Home](Home) | [Getting started](Getting-Started) | [Project map](Project-Map) | [Sources and reuse](Sources-and-Reuse)

## Source layout

The following entries were present in the inspected source snapshot. Build caches, generated output and personal/private archive names are not advertised as product components.

| Location | Entry type |
| --- | --- |
| [.gitattributes](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/blob/75e001cfe6de39a1345b45e4af20474bba05ef07/.gitattributes) | Versioned file |
| [.gitignore](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/blob/75e001cfe6de39a1345b45e4af20474bba05ef07/.gitignore) | Versioned file |
| [Base Station Dealtivation](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/tree/75e001cfe6de39a1345b45e4af20474bba05ef07/Base%20Station%20Dealtivation) | Directory |
| [Cell Range Extension](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/tree/75e001cfe6de39a1345b45e4af20474bba05ef07/Cell%20Range%20Extension) | Directory |
| [LICENSE.txt](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/blob/75e001cfe6de39a1345b45e4af20474bba05ef07/LICENSE.txt) | Versioned file |
| [Massive MIMO](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/tree/75e001cfe6de39a1345b45e4af20474bba05ef07/Massive%20MIMO) | Directory |
| [Mobile and satellite radio communication systems.sln](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/blob/75e001cfe6de39a1345b45e4af20474bba05ef07/Mobile%20and%20satellite%20radio%20communication%20systems.sln) | Versioned file |
| [README.md](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/blob/75e001cfe6de39a1345b45e4af20474bba05ef07/README.md) | Versioned file |
| [docs](https://github.com/haribo841/Mobile-and-satellite-radio-communication-systems/tree/75e001cfe6de39a1345b45e4af20474bba05ef07/docs) | Directory |

## Checks and evidence

The renderer and regression tests check repeatable outputs and CLI behavior, not scientific completeness. The source guide documents the CRE association/rate inconsistency and the MVDR input that currently does not affect weights.

The repository documents these check commands:

~~~powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r docs/requirements-examples.txt
.\.venv\Scripts\python.exe docs/render_examples.py
.\.venv\Scripts\python.exe -m unittest discover -s docs -p "test_*.py" -v
~~~

This wiki publication verifies documentation structure and references. It does not rerun the entire application or claim that old source, installer packages, external datasets, model weights or credentials were validated.

## Boundaries

These simplified formulas do not include every propagation, scheduling or regulatory constraint. Plots are simulations, not measured antenna patterns or operational power-saving guarantees.

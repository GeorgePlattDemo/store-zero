# Scan-to-Build Store Zero

Sell the wood. Supply the work that makes it useful.

<a href="https://system-candidate-production.up.railway.app/"><kbd>▶ TRY IT IN THE SYSTEM APP (ANSWERED BY STORE ZERO)</kbd></a>

3D Solutions LLC · Greensboro, North Carolina

## What Store Zero is

What if a lumberyard could return an instant price for a defined job, including both the wood and the work it is equipped to perform?

Store Zero is the modeled reference yard. Its catalog, stock, registered machine capabilities, operating rates and limitations are declared independently of the customer application. The same customer definition can therefore be evaluated against a particular yard's own circumstances without redrawing the job.

G0 · Store Zero and [System](https://github.com/GeorgePlattDemo/new-system) form the stable reference pair demonstrating the information path described in the issued patents.

## What the yard answers

Which material? Which operations? How much work? What price?

Follow the two-brace specimen. One small change in what the customer wants produces a new material selection, operation plan and price.

| Reference case | 16-in SPF | 18-in SPF | 18-in SPF, varied spots |
| --- | ---: | ---: | ---: |
| Selected parent board | 60 in | 72 in | 72 in |
| Material | $2.61 | $3.13 | $3.13 |
| Modeled occupied seconds | 86.52 | 86.47 | 86.84 |
| Machine service | $6.01 | $6.00 | $6.03 |
| Whole-job price (Q) | $8.62 | $9.13 | $9.16 |

The [current digital manufacturing proof](PROJECT-1-CURRENT-DIGITAL-MANUFACTURING-PROOF.md) connects these results to the customer definition, selected material, 51 operation records, 22 modeled moves and virtual replay. The third case exercises independently varied spotting parameters in the Store evaluation.

A useful answer can also be a refusal:

| Status | Meaning |
| --- | --- |
| SUPPORTABLE | Declared material and capability can support the requirements. |
| UNRESOLVED | A necessary fact is missing. |
| UNAVAILABLE | The required supply is unavailable. |
| REFUSED | The request falls outside declared capability. |

No missing capability becomes a price simply because the customer asks for it.

## Two material classes, useful work

A modest machine does not have to do everything to be useful. Its registered limits make it possible to determine what it can do before moving the material.

| Reference cell | Supported work represented in software |
| --- | --- |
| [D-001: dimensional](STORE-ZERO-MASTER.md#62-dimensional-parameter-register) | Length cuts, bounded miters, declared milling profiles and shallow spotting. |
| [S-001: sheet](STORE-ZERO-MASTER.md#63-sheet-parameter-register) | Bounded routing, retained tabs, splits and declared panel-saw cuts. |

The respective registers contain the actual operation limits and constraints. They are not universal CNC machines. Reusable engineering sits upstream; the yard retains its authority over stock, services and execution.

<a id="three-connected-homes"></a>

## Ecosystem map

G0 establishes the deterministic reference. G1 extends it to the owner and independent yard. G2 examines the network and the yard's business case. These are evidence increments, not physical-readiness levels.

| Repository | Responsibility |
| --- | --- |
| [Program](https://github.com/GeorgePlattDemo/3d-solutions-program) | Establish the research questions, shared definitions and contracts. |
| G0 · [System](https://github.com/GeorgePlattDemo/new-system) | Turn customer choices into a confirmed definition. |
| G0 · [Store Zero](https://github.com/GeorgePlattDemo/store-zero) | Evaluate stock and operations, return a price and virtually replay the work. |
| G1 / G2 · [User-1](https://github.com/GeorgePlattDemo/user-1) | Keep the home record and disclose only the selected work. |
| G1 · [Store One](https://github.com/GeorgePlattDemo/store-one) | Answer independently under the yard's own terms. |
| G2 · [Store Two](https://github.com/GeorgePlattDemo/Store-2) | Compare professional yard offers and examine the fulfillment business case. |

System consumes the exact [inspected Store revision](https://github.com/GeorgePlattDemo/new-system/blob/main/src/system/store-candidate.ts); publishing documentation does not move that runtime pin.

## Explore the implementation

The [Store Zero Master](STORE-ZERO-MASTER.md) holds the detailed technical record. This reference pair follows [Program's document-led approach](https://github.com/GeorgePlattDemo/3d-solutions-program): changing code must preserve shared requirements, authority boundaries and reproducible verification.

| Inspect | Purpose |
| --- | --- |
| [Catalog](data/store-zero-catalog.json) | Declared stock and material prices. |
| [Manufacturing core](src/evaluation/engine/store-manufacturing-core.mjs) | Material selection, operations, time and pricing. |
| [Store request layer](src/requests/store-request.mjs) | The definition-to-evaluation boundary. |
| [Store Zero specification](docs/STORE-ZERO-SPECIFICATION.md) | Store-local requirements. |
| [Program definitions](https://github.com/GeorgePlattDemo/3d-solutions-program/blob/main/docs/DEFINITIONS.md) | Controlling common vocabulary. |
| [Commercial event contract](src/contracts/commercial-sequence.js) | Executable prerequisites, custody and simulated customer decisions. |
| [Verification](tests/) · [Acceptance](acceptance/) | Executable checks of the declared model. |

## Reference status and further reading

The two issued patents behind this architecture are preserved here: [US 9,720,401 B2](docs/patents/US9720401B2.pdf) and [US 10,768,609 B2](docs/patents/US10768609B2.pdf), with [SHA-256 identities](docs/patents/SHA256SUMS.txt). The [33-claim engineering comparison](STORE-ZERO-MASTER.md#2-invention-and-issued-patents) distinguishes the invention, software and remaining physical work.

The next engineering frontier is to reproduce the digital results in wood through a qualified, supervised machine trial. The [commissioning and evidence plan](STORE-ZERO-MASTER.md#68-proposed-physical-apparatus-and-commissioning) identifies what remains.

Store Zero uses reference inventory, budgetary prices and modeled machine times. No commercial transaction or physical machine release is established.

[Inspect the complete specimen](PROJECT-1-CURRENT-DIGITAL-MANUFACTURING-PROOF.md) and consider its requirements against your own yard's material and capabilities.

NO BLOOD ON WOOD.

<sub>Publication grants no patent license. Maintainers: [AGENTS.md](AGENTS.md). The [System predecessor definitions](https://github.com/GeorgePlattDemo/new-system/blob/d2686cd01a52fa1c14a8cc03eed220e63832a294/docs/DEFINITIONS.md) remain available for historical reference.</sub>

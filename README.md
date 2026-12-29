# Dev Duden - developer vocabulary dictionary

Dev Duden is a shareable vocabulary reference for developers. Each category folder holds themed Markdown files, and every entry uses the same format. It powers [dict.dev](https://dict.dev).

## Entry format

### term (alias, abbreviation)
**Meaning:** one or two precise sentences.
**Usage:** one short realistic sentence in quotes, the way an engineer says it.
**Related:** two to four related terms.
**Plain:** the meaning in plain English, in one or two short sentences.
**Simple:** one everyday example that makes it click.

Plain and Simple power the "Make it simpler" button on dict.dev.

## Contributing

Contributions are welcome. I'm happy to take pull requests that:

- add missing terms or whole new themed files
- fix wrong, outdated or unclear meanings and usage examples
- improve the Plain and Simple explanations
- improve related terms, aliases or abbreviations
- fill gaps in a category you know well

Read [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format and the checklist, then fork the repo and open a pull request.
Not sure where a term belongs, or don't want to write the entry yourself? [Open an issue](https://github.com/wydvoy/dev-duden/issues/new/choose) and suggest it.

Every entry appears on [dict.dev](https://dict.dev), so a merged pull request shows up on the site within a few hours.

## Categories

| Folder | Entries | Covers |
| --- | ---: | --- |
| global/ | 748 | debugging, testing, performance, incidents, CI/CD, architecture, interface design, correctness properties, work orchestration, software business and SaaS |
| game-development/ | 2408 | game design, combat, level design, genres, player slang, Unity, Unreal and Godot, browser games, Blender, VR and AR, publishing and marketing, AI-assisted development, game feel, player motivation, rendering, ray tracing and GI, lighting and shadow bugs, AA and upscalers, animation, physics, VFX, world building, environment art, netcode, optimization |
| kernel-driver/ | 592 | Windows and Linux kernel, IRQL, pool, bugchecks, verifier, signing, filtering, DMA |
| security-exploitation/ | 674 | vulnerability classes, memory corruption, mitigations, exploitation techniques, web exploitation, post-exploitation |
| reverse-engineering/ | 785 | disassembly, dynamic analysis, anti-analysis, hooking, patching, file formats, firmware RE |
| networking/ | 704 | transport, DNS, TLS, routing, VPN, DDoS, packet analysis |
| systems-infrastructure/ | 699 | Linux, containers, Kubernetes, cloud, observability, SRE, IaC |
| web-development/ | 934 | frontend, APIs, auth, browser and server security, caching, web performance |
| data-ai/ | 939 | training, inference, agents, RAG, evals, data engineering |
| embedded-hardware/ | 527 | firmware/RTOS, buses and JTAG, MCUs, secure boot, industrial IoT |
| mobile-development/ | 829 | Android, iOS, app analysis, stores, cross-platform |
| databases-data/ | 542 | SQL, query plans, transactions, sharding, storage engines, caching |
| compilers-toolchain/ | 886 | parsing, IR, codegen, linking, debug formats, runtimes, JIT, build systems |
| programming-languages/ | 588 | memory models, concurrency, type systems, error handling, metaprogramming, FFI, idioms |
| media-streaming/ | 714 | codecs, encoding, streaming protocols, DRM, WebRTC, delivery |
| desktop-applications/ | 917 | Windows/cross-platform/macOS frameworks, installers, auto-update, OS integration, desktop security |
| robotics/ | 715 | ROS, kinematics, SLAM, planning, control, sensors, autonomy safety |
| blockchain-web3/ | 580 | consensus, smart contracts, L2, MEV, wallets, DeFi, token standards |
| scientific-computing/ | 885 | HPC, numerical methods, simulation, linear algebra, schedulers, precision |
| detection-response/ | 591 | SOC/SIEM, detection engineering, threat intel, hunting, IR, forensics, SOAR |
| recompilation-porting/ | 508 | binary translation, decompilation-to-source, ABI/API mapping, graphics translation, porting strategy, asset conversion, equivalence testing |
| game-engine-architecture/ | 473 | engine layers, ECS, rendering backends, job systems, allocators, asset pipelines, plugins, editor tooling |
| console-development/ | 624 | devkits, platform SDKs, console OS, certification, platform graphics, store packaging, platform services, hardware budgets |

Total: 17,862 entries across 261 files in 23 categories.

## License

Dev Duden is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse and adapt the entries, including commercially, as long as you credit Dev Duden and link to the license. See [LICENSE](LICENSE).

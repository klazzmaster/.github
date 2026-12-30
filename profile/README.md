# Klazzmaster

Klazzmaster is a Minecraft mod and JAR malware scanner paired with public static analysis research on active JVM loaders, infostealers, RATs, and Malware-as-a-Service platforms.

- Scanner: [klazzmaster.com](https://klazzmaster.com)
- Research Blog: [klazzmaster.com/blog](https://klazzmaster.com/blog/)
- Documentation: [klazzmaster.com/docs](https://klazzmaster.com/docs/)
- Community: [Discord](https://discord.gg/kwyJybwg6p) | [Telegram Bot](https://t.me/klazzmasterbot)

## Published Malware Analyses

| Family | Key Techniques | Repository | Full Write-up |
| --- | --- | --- | --- |
| Curium | Fabric mod dropper, Solana memo dead-drop C2, native C++ RAT, Chromium ABE, Exodus stealer | [curium-malware-analysis](https://github.com/klazzmaster/curium-malware-analysis) | [Article](https://klazzmaster.com/blog/curium/) |
| NetSatan | Fabric mod dropper, custom native unpacker, Windows infostealer, Chromium ABE bypass | [netsatan-malware-analysis](https://github.com/klazzmaster/netsatan-malware-analysis) | [Article](https://klazzmaster.com/blog/netsatan/) |
| FunRAT | Fabric loader, TON EtherHiding, Discord worm, Java RAT, leaked Spring Boot backend | [funrat-malware-analysis](https://github.com/klazzmaster/funrat-malware-analysis) | [Article](https://klazzmaster.com/blog/funrat/) |
| SilentNet | Fabric dropper, Polygon C2, Nuitka stealer, Exodus hijack, hidden XMRig miner | [silentnet-malware-analysis](https://github.com/klazzmaster/silentnet-malware-analysis) | [Article](https://klazzmaster.com/blog/silentnet/) |
| WeedHack | Minecraft mod loader, DLL sideloading, Rust Windows RAT | [weedhack-malware-analysis](https://github.com/klazzmaster/weedhack-malware-analysis) | [Article](https://klazzmaster.com/blog/weedhack/) |
| VoidRAT | Fabric mod loader, dual-stage stealer, Windows RAT | [voidrat-malware-analysis](https://github.com/klazzmaster/voidrat-malware-analysis) | [Article](https://klazzmaster.com/blog/voidrat/) |
| Bombay | Fabric mod dropper, PowerShell stager, Chromium ABE bypass, WebSocket RAT | [bombay-malware-analysis](https://github.com/klazzmaster/bombay-malware-analysis) | [Article](https://klazzmaster.com/blog/bombay/) |
| Jevil RAT | Fabric loader, Polygon EtherHiding, Java 21 FFM staging, COM hijack | [jevil-malware-analysis](https://github.com/klazzmaster/jevil-malware-analysis) | [Article](https://klazzmaster.com/blog/jevil/) |

## Repository Layout

Each analysis repository separates human-readable research artifacts from raw binaries:

- `source/`: Deobfuscated, normalized, and reconstructed source code per stage
- `tools/`: Zero-network offline verification, decryption, and emulation scripts
- `iocs/`: Machine-readable SHA-256 and indicator exports (`hashes.csv`, `iocs.json`)
- `payloads/`: Password-protected (`infected`) sample archives plus `SHA256SUMS.txt`

Extract `payloads/` archives only inside an isolated virtual machine with no host folder mounts or live network access.

# Ether-C2: Research into Asymmetric Blockchain Command and Control

**Author:** LDaw7
**Status:** Academic Research Proof of Concept

## Disclaimer

This software is a proof-of-concept developed strictly for educational and research purposes. It simulates malicious Command and Control (C2) techniques to analyse the resilience of decentralised infrastructure against traditional takedown methods. This code must not be deployed on unauthorised networks or used for malicious activities.

## Abstract

This project, Ether-C2, explores the concept of "Uncensorable Command and Control" by leveraging the Ethereum blockchain as a Dead Drop Resolver. Unlike traditional malware that connects to a static IP address or domain name, this system broadcasts encrypted commands via zero-value blockchain transactions.

The primary research objective was to replicate and analyse the "EtherHiding" technique recently attributed to the North Korean threat cluster UNC5342. By embedding payloads in transaction metadata rather than smart contract storage, the infrastructure becomes immutable, decentralised, and highly resistant to standard foreclosure strategies employed by Blue Teams.

## 1. Introduction and Motivation

As a Cyber Security student graduating in Summer 2025, my research interests focus on Advanced Persistent Threat (APT) tactics and network evasion.

The inspiration for this project stems from the October 2025 threat intelligence report by Google/Mandiant regarding UNC5342. The report detailed a campaign utilising "EtherHiding"—a technique where attackers compromised WordPress sites to serve payloads fetched directly from the Binance Smart Chain and Ethereum.

I was particularly fascinated by the specific mechanic of "Dead Drop Resolving" described in the analysis of the JADESNOW malware. Rather than storing data in a smart contract (which is gas-intensive), the actors utilised the input data of transactions sent to arbitrary addresses. This project serves as a technical reproduction of that mechanism to better understand its efficacy and limitations from a defender's perspective.

## 2. Theoretical Background

### The "Gas" Problem in Blockchain C2
Storing data on the Ethereum blockchain is prohibitively expensive. The `SSTORE` opcode (used to save variables in a smart contract) costs 20,000 gas. For a C2 channel sending frequent commands, this is financially unsustainable.

### The Solution: Transaction Input Data
Every Ethereum transaction contains an optional field called `data` (or Input Data). This field is intended for smart contract function calls but can store arbitrary hexadecimal data. Critically, this data is permanently recorded in the block history but is significantly cheaper than contract storage.

Ether-C2 exploits this by sending 0 ETH transactions to a "Burn Address" (an address with no known private key). The C2 command is encrypted and placed in the `data` field. The malware implant then monitors the transaction history of that address to retrieve new instructions.

## 3. System Architecture

The system is composed of two distinct components operating asynchronously:

1.  **The Controller (Python):** Acts as the "Bot Herder." It encrypts shell commands using AES-256 and broadcasts them to the Sepolia testnet.
2.  **The Implant (C++):** A lightweight agent running on the target machine. It polls the Etherscan API to check for new transactions involved with the Dead Drop address.

This architecture creates an "Air Gap" between the attacker and the victim. There is no direct TCP connection between them, rendering standard firewall rules based on IP reputation ineffective.

## 4. Technical Implementation

### 4.1 The Controller
The controller is written in Python utilising the `web3.py` library. I chose Python for the controller due to its robust cryptographic libraries and ease of interaction with JSON-RPC endpoints.

* **Payload Structure:** The command is padded to 16 bytes and encrypted. A random 16-byte Initialisation Vector (IV) is prepended to the payload.
* **Gas Optimisation:** By sending raw transactions with `value: 0` and embedding the payload in `data`, the cost is minimised to the base transaction fee plus the byte cost of the calldata.

### 4.2 The Implant
The implant is engineered in C++ to simulate a realistic malware footprint.

* **WinInet API:** Instead of using heavy external libraries like `libcurl`, I utilised the native Windows Internet API (`WinInet`). This allows the binary to be statically linked and run without external dependencies, a common requirement for stealthy implants.
* **AES Decryption:** The project integrates `tiny-AES-c`, a minimal portable C library, to handle the decryption of the payloads on the victim machine.
* **Persistence:** The implant enters a polling loop, sleeping for a set interval before querying the blockchain again.

## 5. Usage Guide

### Prerequisites
* **Python 3.9+** with `web3` and `eth-account` installed.
* **MinGW/GCC** for compiling the C++ implant.
* **Infura/Alchemy API Key** for the controller to broadcast transactions.
* **Etherscan API Key** for the implant to read transactions.

### Building the Implant
Navigate to the `implant` directory and compile using GCC:
```bash
gcc implant.cpp aes.c -o implant.exe -lwininet -ws2_32
```

### Running the Simulation
1.  Edit `c2_controller.py` to include your Sepolia private key and Infura URL.
2.  Launch `implant.exe` on a Windows Virtual Machine. It will begin polling the hardcoded Dead Drop address.
3.  Run `c2_controller.py` on your host machine.
4.  Type a command (e.g., `calc.exe`). The script will broadcast the transaction.
5.  Wait for the next block to be mined (approx. 12 seconds). The implant will detect the new hash, decrypt the instruction, and execute the payload.

## 6. Critical Analysis and Future Work

Through building this project, I identified several key strengths and weaknesses in the technique:

### Strengths (Offensive)
* **Resilience:** Taking down the C2 requires taking down the Ethereum network or the Etherscan API, neither of which is feasible for a standard SOC team.
* **Anonymity:** The controller's IP address is never exposed to the victim, only to the RPC node (Infura).

### Weaknesses (Defensive)
* **Latency:** C2 commands are limited by the block time of the network (12 seconds on Ethereum). This makes it unsuitable for real-time interactive shells.
* **Cost:** Even with the input data optimisation, every command costs gas. On the mainnet, a sustained campaign would be expensive.
* **Public Ledger:** Because the blockchain is public, if the AES key is ever recovered from a captured binary, Blue Teams can decrypt the entire history of past commands.

### Future Improvements
If I were to extend this research, I would implement:
1.  **Round-Robin RPC Rotation:** To mitigate the risk of the Etherscan API key being blocked.
2.  **Asymmetric Cryptography:** Using ECC (Elliptic Curve Cryptography) so the implant only contains a public key, preventing defenders from decrypting past traffic even if they reverse engineer the binary.

## 7. Inspiration

1.  Google Threat Intelligence. (2025). *UNC5342 and EtherHiding: A New Era of Blockchain Malware*.
2.  Mandiant. (2025). *JADESNOW: Analysis of North Korean Dead Drop Resolvers*.# E2her

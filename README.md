# Offline Distributed UPI System

[![Java](https://img.shields.io/badge/Java-17+-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Maven](https://img.shields.io/badge/Maven-Build_Tool-C71A36?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org/)
[![H2](https://img.shields.io/badge/H2_Database-In--Memory-003F8C?style=for-the-badge&logo=h2&logoColor=white)](https://www.h2database.com/)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-UI_Engine-005F0F?style=for-the-badge&logo=thymeleaf&logoColor=white)](https://www.thymeleaf.org/)
[![Cryptography](https://img.shields.io/badge/RSA--OAEP_%2B_AES--GCM-Security-blueviolet?style=for-the-badge&logo=google-cloud-security&logoColor=white)](https://en.wikipedia.org/wiki/Authenticated_encryption)

> **Author:** [Rickarya Das](https://github.com/ridash2005)

A Spring Boot backend implementation demonstrating **offline UPI payments routed through a Bluetooth-style mesh network**. This system addresses the scenario where a user (e.g., in a basement with zero connectivity) needs to send a payment. The transaction is encrypted, broadcasted to nearby devices, and hops device-to-device until it reaches a "bridge node" with internet access to upload it for settlement.

This repository serves as the **server-side** of that system, including a software simulator of the mesh network for a complete end-to-end demonstration on a single laptop.

---

## 📌 Table of Contents

1. [What this demo proves](#-what-this-demo-proves)
2. [How to run it](#-how-to-run-it)
3. [The demo flow (step-by-step)](#-the-demo-flow-step-by-step)
4. [Architecture](#-architecture)
5. [Core Security: The Three Hard Problems](#-core-security-the-three-hard-problems)
6. [File-by-file walkthrough](#-file-by-file-walkthrough)
7. [API Reference](#-api-reference)
8. [Testing](#-testing)
9. [Production vs Demo](#-production-vs-demo)
10. [Honest Limitations](#-honest-limitations)
11. [Troubleshooting](#-troubleshooting)

---

## 📌 What this demo proves

The system demonstrates three primary technical guarantees working end-to-end:

1. **Secure Transit**: A payment can travel from sender to backend through untrusted intermediaries without any of them being able to read or tamper with it (via Hybrid RSA + AES-GCM encryption).
2. **Atomic Idempotency**: Even if the same payment reaches the backend simultaneously through multiple bridge nodes, it settles exactly once (via atomic compare-and-set on the ciphertext hash).
3. **Integrity & Freshness**: A tampered or replayed packet is rejected before it touches the ledger.

---

## 🚀 How to run it

### Prerequisites
- **JDK 17 or newer** installed and on PATH (or `JAVA_HOME` set).
- Check with: `java -version`

### Run on Windows
Open a terminal in the project folder and run:
```powershell
.\mvnw.cmd spring-boot:run
```

### Run on Linux/Mac
```bash
chmod +x mvnw
./mvnw spring-boot:run
```

### Open the Dashboard
Once you see `Started UpiMeshApplication in X.XXX seconds`, navigate to:
👉 **[http://localhost:8080](http://localhost:8080)**

---

## 🔄 The demo flow (step-by-step)

The dashboard provides buttons that walk through the full pipeline in the intended sequence:

### Step 1 — Compose a payment
Choose sender, receiver, amount, and PIN. Click **"📤 Inject into Mesh"**.
- **Backend Logic**: The server pretends to be the sender's phone, builds a `PaymentInstruction` with a unique nonce and timestamp, encrypts it with the server's RSA public key, wraps it in a `MeshPacket` (TTL 5), and hands it to `phone-alice`.

### Step 2 — Run gossip rounds
Click **"🔄 Run Gossip Round"**.
- **Mesh Logic**: Every device holding a packet broadcasts it to every other device within range. TTL decrements per hop. In a real system, this happens organically as people move.

### Step 3 — Bridge node walks outside
Click **"📡 Bridges Upload to Backend"**.
- `phone-bridge` (the only device with internet in the simulator) uploads its packets to `/api/bridge/ingest`.
- **Pipeline**: Hash ciphertext (`SHA-256`) -> Claim hash in idempotency cache -> Decrypt with RSA private key -> Verify freshness (signedAt within 24h) -> Single DB transaction (debit/credit).

### Step 4 — Demonstrate idempotency
Reset the mesh, inject a packet, and run gossip twice so multiple devices hold it. Click "Flush Bridges" or run the specialized test:
```powershell
.\mvnw.cmd test -Dtest=IdempotencyConcurrencyTest#singlePacketDeliveredByThreeBridgesSettlesExactlyOnce
```
This verifies that simultaneous deliveries settle exactly once.

---

## 🏗️ Architecture

```mermaid
graph TD
    subgraph "SENDER PHONE (offline)"
        A[PaymentInstruction] -- "RSA Public Key Encrypt" --> B[MeshPacket]
    end
    
    subgraph "MESH NETWORK"
        B -- "Bluetooth Gossip" --> C[Stranger 1]
        C -- "Hop" --> D[Stranger 2]
        D -- "Hop" --> E[Bridge Node]
    end

    subgraph "BACKEND (this project)"
        E -- "HTTPS POST" --> F[BridgeIngestionService]
        F -- "[1] SHA-256(ciphertext)" --> G[Idempotency Check]
        G -- "[2] putIfAbsent" --> H{Unique?}
        H -- "Yes" --> I[HybridCryptoService Decrypt]
        H -- "No" --> J[Drop Duplicate]
        I -- "[3] RSA-OAEP / AES-GCM" --> K[Freshness Check]
        K -- "[4] signedAt < 24h" --> L[SettlementService]
        L -- "[5] @Transactional DB" --> M[(Ledger & Accounts)]
    end
```

---

## 🔒 Core Security: The Three Hard Problems

### 1. Untrusted Intermediaries
**Problem**: How to stop strangers from reading or tampering with your transaction?
**Solution**: **Hybrid Encryption (RSA-OAEP + AES-GCM)**.
The standard scheme used by TLS:
1. Generate a fresh AES-256 key for the packet.
2. Encrypt JSON with **AES-256-GCM** (fast + authenticated).
3. Encrypt the AES key with **RSA-OAEP**.
4. Concatenate: `[RSA key][IV][AES Ciphertext + GCM Tag]`.
**Why GCM?** It's authenticated. If one bit is flipped, the tag won't verify, and the server rejects it.

### 2. The Duplicate-Storm
**Problem**: Multiple bridges upload the same packet at once.
**Solution**: **Atomic compare-and-set on ciphertext hash**.
The server computes `SHA-256(ciphertext)` and uses `ConcurrentHashMap.putIfAbsent(hash, now)`. Exactly one returns null (the winner); the rest return the existing entry and are dropped.
**Why hash the ciphertext?**
- `packetId` can be rewritten by malicious actors.
- Cleartext requires decryption first; hashing ciphertext dedupes *before* expensive CPU work.
- In production, this becomes Redis `SET key NX`.

### 3. Replay Attacks
**Problem**: Capturing a ciphertext and re-submitting it later.
**Solution**: **Nonces and Time-windows**.
- **Nonce**: Every legitimate payment (even identical ones) gets a unique UUID, ensuring different ciphertexts.
- **Freshness**: `signedAt` is checked against a 24-hour window.

---

## 📂 File-by-file walkthrough

| Path | Responsibility |
| :--- | :--- |
| **`UpiMeshApplication.java`** | Spring Boot main class. |
| **`model/Account.java`** | JPA entity with `@Version` for optimistic locking. |
| **`model/Transaction.java`** | Settled-tx ledger with unique index on `packetHash`. |
| **`model/MeshPacket.java`** | Wire format (opaque ciphertext). |
| **`model/PaymentInstruction.java`** | Decrypted payload. |
| **`crypto/HybridCryptoService.java`** | RSA-OAEP + AES-256-GCM logic. |
| **`crypto/ServerKeyHolder.java`** | Generates RSA-2048 keypair on startup. |
| **`service/MeshSimulatorService.java`** | Software gossip protocol simulator. |
| **`service/IdempotencyService.java`** | JVM-local "Redis SETNX" simulator. |
| **`service/SettlementService.java`** | `@Transactional` ledger updates. |
| **`service/BridgeIngestionService.java`** | The main processing pipeline. |

---

## 📋 API Reference

| Method | Path | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Interactive Dashboard HTML |
| `GET` | `/api/server-key` | Server's RSA Public Key (Base64) |
| `GET` | `/api/accounts` | All accounts and balances |
| `GET` | `/api/transactions` | Last 20 settled transactions |
| `GET` | `/api/mesh/state` | Current state of virtual devices |
| `POST` | `/api/bridge/ingest` | **Primary Endpoint** for bridge uploads |
| `POST` | `/api/demo/send` | Simulate sender encryption & injection |
| `POST` | `/api/mesh/gossip` | Run one round of mesh gossip |
| `POST` | `/api/mesh/flush` | Trigger bridges to upload held packets |
| `POST` | `/api/mesh/reset` | Clear mesh and idempotency cache |
| `GET` | `/h2-console` | In-memory DB browser (JDBC: `jdbc:h2:mem:upimesh`) |

---

## 🧪 Testing

Run all tests: `.\mvnw.cmd test`

- **`encryptDecryptRoundTrip`**: Checks hybrid crypto symmetry.
- **`tamperedCiphertextIsRejected`**: Verifies that bit-level tampering triggers a rejection.
- **`singlePacketDeliveredByThreeBridgesSettlesExactlyOnce`**: The headline test for atomic concurrency.

---

## 🏗️ Production vs Demo

| Feature | Demo Implementation | Production Standard |
| :--- | :--- | :--- |
| **Database** | H2 In-Memory | PostgreSQL / MySQL with replicas |
| **Idempotency** | `ConcurrentHashMap` | Redis with `SET NX EX` |
| **Key Storage** | Generated on startup | Hardware Security Module (HSM) |
| **Client** | `DemoService` Simulator | Native Android/iOS Kotlin implementation |
| **Mesh** | Software Simulator | Real BLE GATT or Wi-Fi Direct |
| **Settlement** | Internal Ledger | NPCI / Core Banking Integration |
| **Auth** | None | mTLS or signed bridge certificates |
| **Rate Limiting** | None | Per-node and per-sender velocity checks |

---

## ⚠️ Honest Limitations

1. **Fund Verification**: Receivers can't verify funds offline. Payments are IOUs until settled. *Real offline UPI (UPI Lite) solves this with pre-funded hardware wallets.*
2. **Double Spending**: A malicious sender can send the same offline balance to two different people; whichever hits the backend first wins.
3. **Bluetooth Realities**: Background BLE on mobile is heavily throttled and energy-intensive.
4. **Privacy & Liability**: Strangers carry encrypted packets. While unreadable, the metadata exists.

---

## 🛠️ Troubleshooting

- **`java: command not found`**: Install JDK 17+ (Adoptium/OpenJDK).
- **Port 8080 in use**: Change `server.port` in `application.properties`.
- **`mvnw.cmd` not recognized**: Prefix with `.\` on PowerShell.
- **First run hangs**: Maven is downloading dependencies (~100MB).

---

## 📝 License & Authorship

**Author:** [Rickarya Das](https://github.com/ridash2005)

*This project is open-source for educational and portfolio use.*

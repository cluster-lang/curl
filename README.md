# Cluster cURL: High-Performance Network Transfer Client

> [!IMPORTANT]
> **Project Status: Active Development**  
> This project is currently under active development. Developers, researchers, and AI agents are invited to explore the codebase, test native builds, and contribute! See [Contribution Guidelines & Zero-Dependency Rule](#-contribution-guidelines--zero-dependency-rule) below.

**Author:** zk-mohammad <zk-mohammad@proton.me>  
**Organization:** [cluster-lang](https://github.com/cluster-lang)  
**License:** Cluster Community & Fair-Source License (CCFL v1.0 / MIT-Conditional)  

A high-performance, lightweight command-line transfer tool and HTTP/HTTPS client implemented in pure Cluster with zero external runtime dependencies. Compiled directly to a standalone native binary via the Cluster LLVM `-O3` compiler pipeline.

---

## ⚡ Cluster v2 Status & Verified Results (Linux x86-64)

- **Borrow-Checked & Formatter-Clean:** Migrated `&req`, `&res`, `&opts` to Cluster v2 shared borrows (`0` `E4001` errors on `cl check` / `cl build`; `cl fmt --check` clean).
- **Dual Backend Verified:** Compiles cleanly via both `--llvm -O3` (`116,256` bytes) and `CL-IL` (`cl-il -O3 clilb host`).
- **Live HTTP Loopback Verified:** All 10 test phases pass under native `--llvm -O3` and `--asan`; local HTTP `GET` (`200 OK`) and JSON `POST` (`201 Created`) echo verified against `ThreadingHTTPServer`.

---

## 🛠️ Architecture & Modules

The transfer engine is organized into 5 pure Cluster modules under `src/`:

```
curl/
├── bin/
│   └── cluster-curl    # Standalone 116,256-byte native executable (LLVM -O3)
├── src/
│   ├── url.cl          # RFC 3986 URL Parser (scheme, host, port, path, query, userinfo)
│   ├── http.cl         # RFC 7230 HTTP Wire Protocol Serializer & RFC 4648 Base64 Auth
│   ├── response.cl     # HTTP Response Parser, Headers Map, and Chunked Body Decoding
│   ├── client.cl       # Core Transfer Engine (Native TCP sockets, TLS, Redirect Follower)
│   └── main.cl         # Full CLI Porcelain Driver matching standard cURL syntax
└── tests/
    └── test_curl.cl    # 10-Phase Automated Test Suite (LLVM -O3 & ASan clean)
```

---

## 🚀 Supported Commands & Flags

| Flag | Description | Example |
| :--- | :--- | :--- |
| `-X, --request <method>` | HTTP method (GET, POST, PUT, DELETE, PATCH, HEAD) | `cluster-curl -X POST http://api.local/v1` |
| `-H, --header <header>` | Custom request header | `cluster-curl -H "Accept: application/json" http://api.local/` |
| `-d, --data <data>` | Send HTTP POST data | `cluster-curl -d "key=val" http://api.local/submit` |
| `-i, --include` | Include HTTP response headers in output | `cluster-curl -i http://api.local/` |
| `-I, --head` | Fetch headers only (HEAD request) | `cluster-curl -I http://api.local/` |
| `-L, --location` | Follow HTTP 3xx redirects automatically | `cluster-curl -L http://redirect.me/` |
| `-o, --output <file>` | Save response body directly to file | `cluster-curl -o bundle.tar.gz http://cdn/dl` |
| `-u, --user <u:p>` | Server Basic Authentication credentials | `cluster-curl -u admin:secret http://api.local/` |
| `-v, --verbose` | Verbose diagnostic mode (`*`, `>`, `<`) | `cluster-curl -v http://api.local/` |
| `-s, --silent` | Suppress error messages | `cluster-curl -s http://api.local/` |
| `-w, --write-out <fmt>` | Formatted diagnostic output | `cluster-curl -w "%{http_code}\n" http://api.local/` |
| `-V, --version` | Display version information | `cluster-curl --version` |

---

## 🤝 Contribution Guidelines & Zero-Dependency Rule

The fundamental mission of **Cluster** is to eliminate external dependency bloat and provide a self-contained, high-performance ecosystem.

### Core Rules for Contributions:
1. **100% Pure Cluster (`.cl`):** All new features and protocols must be written purely in Cluster.
2. **Zero Foreign Dependencies:** Absolutely no external C/C++ third-party library dependencies, no external header packages, and no platform-locked runtimes.
3. **Compiler-Only Execution:** Every program must compile and run using **only the Cluster compiler (`cluster`)** with zero external tooling requirements.
4. **Universal Device Portability:** Code must compile natively across all devices and architectures (x86-64, ARM64, embedded) with consistent deterministic behavior.

---

## 🧪 Automated Test Suite

Run the full 10-phase automated test suite:
```bash
cl build tests/test_curl.cl --asan -o /tmp/test_curl && /tmp/test_curl
```

---

## 📜 License & Commercial Terms

This software is released under the **Cluster Community & Fair-Source License (CCFL v1.0 / MIT-Conditional)**:

- **100% Free for Independent & Research Use:**
  - Individual developers, students, educators, academic researchers, non-profits, and scientific research groups have full rights to inspect, test, run, compile, and contribute without any license fees (any modification or derivative reproduction strictly requires prior written permission, including for research).
- **Commercial Enterprise License Required:**
  - Commercial companies, startups, and for-profit businesses using Cluster cURL in commercial products, SaaS services, proprietary closed-source systems, or revenue-generating operations are required to purchase a commercial license.
  - Contact: **`zk-mohammad@proton.me`** (`mohammadzaid/(cluster)`).


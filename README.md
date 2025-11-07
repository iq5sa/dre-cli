# dre-cli — Domain Registry Expiry & Registrar Details (Zoho Site24 API)

`dre-cli` is a command-line tool that retrieves **domain registry details**, including:
- Registrar name
- Domain status
- Creation date
- Expiration date
- Days remaining before expiry
- DNS host reference info (from Zoho's registry lookup endpoint)

This tool is particularly useful when managing multiple domains or monitoring renewal timelines.

---

## ✨ Features

- Fetches **official registry expiration and status data**
- Converts timestamp values into readable **UTC ISO datetime**
- Parses Zoho's unusual JSON response format
- Supports:
  - `--json` → pretty print full JSON
  - `--raw` → unformatted raw output
- No external dependencies — **Python standard library only**
- Works on **macOS** + **Linux**

---

## 🛠 Installation

### 1. Save the script
```bash
nano dre
````

### 2. Make executable

```bash
chmod +x dre
```

### 3. Move into PATH

#### macOS (Intel):

```bash
sudo mv dre /usr/local/bin/dre
```

#### macOS (Apple Silicon):

```bash
sudo mv dre /opt/homebrew/bin/dre
```

#### Linux:

```bash
sudo mv dre /usr/bin/dre
```

---


## 🚀 Usage

### Basic Lookup

```bash
dre example.com
```

### Pretty JSON Output

```bash
dre example.com --json
```

### Raw Output

```bash
dre example.com --raw
```

### Specify Different Zoho Location ID (Default = 1)

```bash
dre example.com --location-id 1
```

---

## 🧾 Example Output

```
Domain Registry Details (Zoho)
--------------------------------
Registrar            : Name.com, Inc.
Status               : clientTransferProhibited
Availability         : 1

Dates (UTC)
  Created            : 2023-09-22T14:20:22Z
  Expires            : 2027-09-22T23:59:59Z
  Registrar Expires  : None
  Last Modified      : 2024-12-15T09:11:03Z
  Days Until Expiry  : 319

DNS Snapshot
  First DNS Server   : 2001:19f0:300:1704:0:0:0:6
  PARENT FQDN        : example.com
  PARENT IPv4        : [65.181.111.160]
  PARENT IPv6        : []
```

---

## 📄 License

MIT — Free to use, modify, or integrate into your internal tooling.

---
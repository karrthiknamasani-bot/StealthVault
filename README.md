# StealthVault

**Hybrid Cryptographic Steganography System combining Fernet Authenticated Encryption (AES-128-CBC + HMAC-SHA256) and RGB Least Significant Bit (LSB) Image Steganography.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Streamlit%20Cloud-FF4B4B?style=flat-square&logo=streamlit)](https://stealthvault-x36djzy6rnjwepuxgqz8eq.streamlit.app)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Cryptography](https://img.shields.io/badge/Encryption-Fernet%20(AES--128--CBC%20%2B%20HMAC)-2E7D32?style=flat-square)](https://cryptography.io/en/latest/fernet/)

---

## Overview

**StealthVault** is a Streamlit web application for covert text communication. Rather than embedding plaintext directly into image pixels—which leaves hidden payloads vulnerable to basic steganalysis—StealthVault applies a two-layer defense:

1. **Cryptographic Layer (`cryptography.fernet.Fernet`):** Encrypts and authenticates the plaintext message using a freshly generated 256-bit Fernet key (AES-128 in CBC mode with PKCS7 padding, authenticated with HMAC-SHA256).
2. **Steganographic Layer (RGB LSB Embedding via Pillow):** Converts the resulting URL-safe base64 ciphertext token plus a sentinel delimiter (`#####`) into a bit stream and embeds it into the least significant bits of the Red, Green, and Blue channels of a lossless RGB PNG image.

**Live Application:** [stealthvault-x36djzy6rnjwepuxgqz8eq.streamlit.app](https://stealthvault-x36djzy6rnjwepuxgqz8eq.streamlit.app)

---

## Problem Statement & Motivation

Standard encryption protects message confidentiality, but the presence of ciphertext still signals that secret communication is taking place. Conversely, pure LSB steganography hides the existence of a message, but anyone who suspects steganography can extract the raw LSBs and read the plaintext immediately.

StealthVault addresses both gaps by **encrypting first and embedding second**, ensuring that:
- Without the stego-analysis step, the cover image appears visually unchanged.
- Even if LSB bits are extracted, the payload remains an authenticated, encrypted Fernet token that cannot be read or forged without the secret key.

---

## Key Features

- **Authenticated Symmetric Encryption:** Generates a unique cryptographic key per message via `Fernet.generate_key()` and encrypts UTF-8 text into a tamper-evident token.
- **Format-Safe RGB Normalization:** Automatically converts uploaded cover images (`PNG`, `JPG`, `JPEG`) to `RGB` mode before bit-level embedding.
- **Lossless PNG Output:** Saves the stego image as `stego.png` so pixel LSBs are preserved without lossy compression artifacts.
- **Interactive Streamlit UI:** Dual-mode interface for **Encrypt & Hide** (with one-click stego image download and key display) and **Extract & Decrypt**.

---

## Technology Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Web UI** | Streamlit (`streamlit`) | Interactive upload, encryption/decryption controls, image preview, and download |
| **Cryptography** | `cryptography` (`Fernet`) | Key generation, AES-128-CBC encryption, HMAC-SHA256 authentication |
| **Image Processing** | Pillow (`PIL.Image`) | Image loading, `RGB` conversion, pixel-level LSB manipulation, PNG export |
| **Language** | Python 3.10+ | Core application and steganography logic |

---

## System Architecture & Workflow

```mermaid
flowchart LR
    subgraph Encrypt["Encrypt & Hide Workflow"]
        P["Plaintext Message"] --> K["Fernet.generate_key()"]
        K --> E["Fernet.encrypt()<br/>(AES-128-CBC + HMAC-SHA256)"]
        E --> D["Append Delimiter '#####'<br/>& Convert to 8-bit Binary"]
        I["Cover Image<br/>(PNG / JPG / JPEG)"] --> RGB["Convert to RGB<br/>(temp.png)"]
        RGB --> LSB["Embed Bits into R, G, B LSBs<br/>(channel = (channel & ~1) | bit)"]
        D --> LSB
        LSB --> S["Output Lossless<br/>stego.png"]
    end

    subgraph Decrypt["Extract & Decrypt Workflow"]
        SI["Uploaded Stego Image"] --> RGB2["Convert to RGB"]
        RGB2 --> EX["Read R, G, B LSBs<br/>Until '#####' Delimiter"]
        EX --> DEC["Fernet.decrypt(token, key)"]
        KEY["User Decryption Key"] --> DEC
        DEC --> OUT["Recovered Plaintext"]
    end
```

---

## Technical Implementation Details

### 1. Cryptographic Pipeline ([`main.py`](main.py))
- `generate_key()` generates a URL-safe base64-encoded 32-byte Fernet key (`128-bit` AES key + `128-bit` HMAC-SHA256 signing key).
- `encrypt_message(message, key)` encodes the string to UTF-8 bytes and returns a Fernet token containing version, timestamp, IV, ciphertext, and HMAC signature.
- `decrypt_message(encrypted_message, key)` verifies the HMAC signature and decrypts the token; any key mismatch or bit corruption raises `cryptography.fernet.InvalidToken`.

### 2. LSB Steganography & Capacity ([`main.py`](main.py))
- Each pixel in an `RGB` image stores 3 channels (`R`, `G`, `B`), providing **3 bits of payload capacity per pixel**:
  $$\text{Maximum Payload (bytes)} = \left\lfloor \frac{\text{width} \times \text{height} \times 3}{8} \right\rfloor - |\text{DELIMITER}|$$
- `encode_image(image_path, data)` converts each byte of the Fernet token and the 5-character sentinel `DELIMITER = "#####"` into 8-bit binary strings, then replaces the least significant bit of each channel using `(channel & ~1) | bit`.
- `decode_image(image_path)` scans pixels row-by-row (`y` outer loop, `x` inner loop), extracts `r & 1`, `g & 1`, `b & 1`, groups bits into 8-bit bytes, and stops when the decoded string ends with `#####`.

### 3. Streamlit Interface ([`app.py`](app.py))
- Provides two modes via `st.selectbox`: **Encrypt & Hide** and **Extract & Decrypt**.
- Converts uploaded images to `RGB` and writes intermediate files (`temp.png`, `stego.png`) in the working directory for encoding/decoding and download.

---

## Project Directory Structure

```text
StealthVault/
├── app.py               # Streamlit web interface (Encrypt & Hide / Extract & Decrypt)
├── main.py              # Fernet encryption/decryption & RGB LSB encode/decode functions
├── requirements.txt     # Python dependencies (streamlit, pillow, cryptography)
├── .gitignore           # Ignores Python caches, virtualenvs, and generated PNGs
└── README.md            # Project documentation
```

---

## Installation & Local Setup

### Prerequisites
- Python 3.10 or higher
- `pip`

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/karrthiknamasani-bot/StealthVault.git
cd StealthVault

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
# source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the Streamlit application
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`.

---

## Usage Example

1. **Encrypt & Hide:**
   - Select **Encrypt & Hide**.
   - Enter your secret message and upload a cover image (`PNG`, `JPG`, or `JPEG`).
   - Click **Encrypt & Embed**.
   - Download `stego.png` and securely copy the displayed Fernet decryption key.
2. **Extract & Decrypt:**
   - Select **Extract & Decrypt**.
   - Upload the **lossless `stego.png`** file (do not re-save or send over channels that apply JPEG recompression).
   - Paste the Fernet key and click **Extract & Decrypt**.

---

## Security Considerations & Known Limitations

- **Lossless Format Requirement for Extraction:** Although the cover image during encryption can be JPEG/PNG, the generated `stego.png` **must remain lossless PNG**. Re-encoding `stego.png` as JPEG (or sending it through messaging apps that compress images) alters pixel values and destroys the embedded LSBs.
- **No Key Recovery:** Keys are generated ephemerally per encryption and are never stored on disk or in a database. Losing the Fernet key makes the hidden message unrecoverable.
- **Image Capacity Check:** `encode_image` currently assumes the cover image has enough pixels (`width * height * 3 >= total_bits`). Very small cover images paired with long messages may truncate the payload.
- **Shared Working Files:** `app.py` writes `temp.png` and `stego.png` to the working directory; under concurrent multi-user traffic, per-session temporary files (`tempfile`) are recommended.
- **Automated Tests:** No unit test suite is currently included in the repository.

---

## Future Enhancements

- Add explicit pixel-capacity validation in `encode_image` before embedding.
- Replace fixed `temp.png`/`stego.png` paths with `io.BytesIO` buffers or `tempfile.NamedTemporaryFile` for thread/session safety.
- Restrict the extraction uploader to lossless formats (`png`) and add `pytest` unit tests for round-trip encryption/LSB embedding.

---

## Author

**N. Gagan Karthik**  
GitHub: [@karrthiknamasani-bot](https://github.com/karrthiknamasani-bot) · Email: [karthiknamasani@gmail.com](mailto:karthiknamasani@gmail.com)

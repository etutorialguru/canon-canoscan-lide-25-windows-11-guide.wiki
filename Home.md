# Canon CanoScan LiDE 25 on Windows 11 (64-Bit) — Complete Setup Guide

Welcome to the complete setup and configuration guide for running the legacy **Canon CanoScan LiDE 25** (and similar 2005–2008 LiDE models) on **Windows 11 (64-bit)** for free.

> **Why this guide exists:** Canon retired official driver updates for the LiDE 25 after Windows 7, and Windows 11's built-in *Windows Fax and Scan* fails with `"No scanners were detected"` because it ignores legacy TWAIN drivers. This walkthrough restores full scanning—including **Canon's original ScanGear preview-and-crop window** and **searchable OCR PDFs**.

> **Prefer everything on a single scrollable page?** View the **[Single-Page README Guide](../)** on the main repository page.

![Canon CanoScan LiDE 25 working on Windows 11 25H2 with NAPS2 and Device Manager](../blob/main/canoscan-lide-25-windows-11-naps2-working.png?raw=true)

---

## Guide Navigation
* **Page 1 (Current):** Official Downloads & Windows 11 Driver Installation
* **Page 2:** [NAPS2 Setup & ScanGear Settings](NAPS2-Setup-and-ScanGear-Settings)
* **Page 3:** [Dual Profiles, OCR & PDF Compression](OCR-Profiles-and-PDF-Compression)


---

## 1. Official Download Links

> **Note:** Driver installers are linked directly from Canon's official support portal rather than hosted in this repository.

| Software | Purpose | Official Download Link |
| :--- | :--- | :--- |
| **Canon LiDE 25 Driver** (`lide25vst6411011aen.exe`) | Legacy Windows 7 (x64) TWAIN & ScanGear CS driver (Ver. 11.0.1.1a) | [Canon Support – LiDE 25 Driver](https://in.canon) |
| **NAPS2** (*Not Another PDF Scanner 2*) | Free, open-source scanning app with TWAIN, Native UI, & Tesseract OCR | [NAPS2 Official Download](https://naps2.com) |
| **7-Zip** *(Optional)* | Needed to perform the two-step `.exe` extraction | [7-Zip Official Download](https://7-zip.org) |

---

## 2. Step-by-Step Windows 11 Driver Installation

### Phase A: Two-Step Extraction of the Canon Driver
Do **not** double-click the downloaded `.exe` directly, as Windows 11 often blocks the legacy setup wizard.

1. **Unplug the scanner** from your Windows 11 PC before starting.
2. Download `lide25vst6411011aen.exe` from [Canon Support](https://in.canon).
3. **First Extraction:** Right-click `lide25vst6411011aen.exe` and extract it into a folder using **7-Zip** or **WinRAR**. Inside that folder, you will find two files:
   * `SetupSG.exe`
   * `README.TXT`
4. **Second Extraction (Crucial Step):** Right-click `SetupSG.exe` and extract it again into its own subfolder (e.g., `SetupSG\`). This inner folder contains the actual driver files—including **`CNQL25.INF`**—required by Windows 11.

### Phase B: Install via Device Manager
1. Flip the LiDE 25 upside down and verify the physical **lock switch** on the bottom is in the **unlocked** position.
2. Plug the scanner directly into a USB port on your PC (avoid unpowered USB hubs).
3. Press **`Win + X`** and open **Device Manager**.
4. Look under **Other devices** or **Imaging devices** for **CanoScan LiDE 25** (often marked with a yellow warning icon).
5. Right-click **CanoScan LiDE 25** → **Update driver** → **Browse my computer for drivers**.
6. Click **Browse**, select the **inner folder extracted from `SetupSG.exe`**, check **Include subfolders**, and click **Next**.
   * *(Alternative: Open that inner folder, right-click `CNQL25.INF`, and click **Install**.)*

### Phase C: Fix the Windows TWAIN Environment Path
To prevent TWAIN communication errors when scanning:

1. Press the **Windows Key**, type `Environment Variables`, and select **Edit the system environment variables**.
2. Click **Environment Variables...** at the bottom right.
3. Under **System variables**, select **`Path`** and click **Edit...**.
4. Click **New**, paste the exact path below, click **OK** on all windows, and **restart your PC**:
   ```text
   C:\Windows\twain_32\CNQL25
   ```

---

**Next Step →** [Page 2: NAPS2 Setup & ScanGear Settings](NAPS2-Setup-and-ScanGear-Settings)

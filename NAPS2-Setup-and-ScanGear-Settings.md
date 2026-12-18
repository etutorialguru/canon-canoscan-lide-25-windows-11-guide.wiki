# NAPS2 Setup & Best ScanGear Settings

---

## Guide Navigation
* **Page 1:** Official Downloads & Windows 11 Driver Installation(NAPS2-Setup-and-ScanGear-Settings)
* **Page 2(Current):** [NAPS2 Setup & ScanGear Settings]
* **Page 3:** [Dual Profiles, OCR & PDF Compression](OCR-Profiles-and-PDF-Compression)

---
Because Windows 11's built-in *Windows Fax and Scan* app only recognizes newer WIA drivers, we use **NAPS2 (Not Another PDF Scanner 2)** to connect directly to Canon's TWAIN driver and bring back Canon's original preview-and-crop interface.

---

## 1. Connect NAPS2 & Restore Canon's Preview/Crop Window

1. Download and install **NAPS2** from [https://naps2.com](https://naps2.com) (choose the Windows 64-bit `.exe` installer).
2. Open **NAPS2** and click **Profiles** → **New** on the top toolbar.
3. Under **Driver**, select **TWAIN Driver**.
4. Click **Choose device**, select **CanoScan LiDE 25**, and click **OK**.
5. Check the box labeled **`Use native UI`** (located right below the device selection), then click **OK** to save.
6. Click **Scan** on the main NAPS2 toolbar. Canon's classic **ScanGear CS** window will pop up, letting you:
   * Click **Preview** for a fast low-resolution pass.
   * Drag the selection frame tightly around your photo or document to remove white borders.
   * Click **Scan** for your final high-resolution capture.

> **Alternative Post-Scan Cropping:** If you ever scan without `Use native UI` checked, you can still crop inside NAPS2 by selecting a scanned page and clicking **Image → Crop** on the top toolbar.

---

## 2. Best ScanGear Settings by Document Type

When Canon's **ScanGear CS** window opens, match **Color Mode** and **Output Resolution** to what you are scanning before clicking **Scan**:

| Document Type | Color Mode | Resolution | Why It Works Best |
| :--- | :--- | :--- | :--- |
| **Standard Text / Bills / Contracts** | Grayscale | **300 DPI** | Produces crisp characters for accurate OCR without bloated color data. |
| **Small Print / Faint Receipts** | Grayscale | **400 DPI** | Captures fine serifs and faded thermal ink so Tesseract OCR reads cleanly. |
| **Clean Black & White Forms** | Black and White | **300 DPI** | Creates the smallest possible files (often under 100 KB per page). |
| **Color Documents / IDs / Certificates** | Color | **200–300 DPI** | Preserves stamps, signatures, and photo details without excessive file bloat. |
| **Photographs (Archiving / Printing)** | Color | **600 DPI** | High visual detail for photos; avoid 600 DPI for multi-page text PDFs. |

> **Speed & File Size Tip:** Scanning plain text at 600 DPI slows down the LiDE 25 carriage significantly and increases file size 4x with virtually no improvement in OCR text recognition. Always crop tightly in ScanGear's **Preview** window to eliminate wasted white space.

---

**← Previous:** [Page 1: Driver Installation](Home) &nbsp;|&nbsp; **Next Step →** [Page 3: Dual Profiles, OCR & PDF Compression](OCR-Profiles-and-PDF-Compression)

---
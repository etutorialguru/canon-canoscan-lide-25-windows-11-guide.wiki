# Dual Profiles, Searchable OCR & PDF Compression

---

## Guide Navigation
* **Page 1:** [Official Downloads & Windows 11 Driver Installation](NAPS2-Setup-and-ScanGear-Settings)
* **Page 2:** [NAPS2 Setup & ScanGear Settings](NAPS2-Setup-and-ScanGear-Settings)
* **Page 3(Current):** Dual Profiles, OCR & PDF Compression

---

Once NAPS2 and ScanGear are working, you can automate your workflow by creating separate profiles for documents vs. photos, enabling searchable OCR text, and shrinking oversized PDFs.

---

## 1. Set Up Separate Profiles (Text/OCR vs. High-Res Photos)

Creating two dedicated profiles in NAPS2 (**Profiles → New** / **Copy**) eliminates the need to adjust compression sliders or OCR rules every time you switch between paperwork and photographs:

| Setting | Profile 1: `LiDE 25 - Text & OCR` | Profile 2: `LiDE 25 - High-Res Photos` |
| :--- | :--- | :--- |
| **Driver & Device** | `TWAIN Driver` → `CanoScan LiDE 25` | `TWAIN Driver` → `CanoScan LiDE 25` |
| **Use Native UI** | Checked *(opens ScanGear for cropping)* | Checked *(opens ScanGear for framing)* |
| **Advanced → Image Quality** | Uncheck *Maximum quality*; set slider to **`75`** | Check *Maximum quality (large files)* or set **`95–100`** |
| **Recommended ScanGear Mode** | Grayscale @ 300 DPI *(or B&W @ 300 DPI)* | Color @ 600 DPI |
| **OCR Behavior** | Enabled *(Run OCR automatically after scanning)* | Disabled *(uncheck OCR before saving photos)* |
| **Export Format** | **Save PDF** *(Searchable multi-page PDF)* | **Save Images** *(JPEG or lossless PNG/TIFF)* |

* **Quick Setup:** Create `LiDE 25 - Text & OCR` first, open **Advanced** to uncheck *Maximum quality* and set the slider to **75**, and click **OK**. Then select that profile, click **Copy**, rename it to `LiDE 25 - High-Res Photos`, open **Advanced**, check **Maximum quality (large files)**, and click **OK**.
* **Switching Profiles:** Click the small **dropdown arrow next to the Scan button** on the main toolbar anytime to switch between profiles.

---

## 2. Enable Searchable OCR PDFs

1. Click the **OCR** button on NAPS2's top toolbar.
2. Check **Make PDFs searchable using OCR**.
3. Click **Get more languages**, check **English** (and any regional languages you need, such as **Hindi** or **Punjabi**), and click **Download**.
4. Set **OCR Language** to your chosen language and **OCR Mode** to **Best**.
5. *(Optional)* Check **Run OCR automatically after scanning**, then click **OK**.

---

## 3. Compress Already-Scanned PDFs in NAPS2

You can shrink oversized PDFs directly inside NAPS2 without rescanning the physical pages:

1. Open **NAPS2** and click **Import** (or drag and drop your existing PDF directly into the workspace).
2. Press **`Ctrl + A`** to select all pages, then choose one of the following methods:
   * **For Color / Grayscale PDFs:** Click **Image → Compress** on the top menu, lower **Max DPI** to `150` or `200`, set **Quality** to `65–75`, and click **OK**.
   * **For Plain Black & White Text:** Click **Image → Black & White**, adjust the threshold slider until letters are sharp, and click **OK**. Before saving, click the **dropdown arrow next to Save PDF → PDF Settings** and check **Allow JBIG2 compression**.
3. Click **Save PDF** and save under a new filename (e.g., `Document_Compressed.pdf`).

---

## 4. Bonus NAPS2 Productivity Tweaks

* **Timed Batch Scanning:** Click **Batch Scan** on the top toolbar and set a 5–8 second delay to scan multi-page documents on the flatbed without clicking *Scan* on your PC for every page.
* **Dynamic Filenames:** Under **Save PDF → PDF Settings**, use placeholders like `Scan_$(YYYY)-$(MM)-$(DD)_$(nnn)` for automatic date-stamped filenames.
* **Auto-Deskew:** Select crooked scans and click **Image → Rotate → Deskew** to straighten text lines automatically and boost OCR accuracy.
* **PDF Password Encryption:** Under **Save PDF → PDF Settings**, enable password protection to encrypt sensitive financial, legal, or ID scans.
* **Backup Your Profiles:** Copy `config.xml` from `%APPDATA%\NAPS2` to back up all your custom profiles and settings.

---

**← Previous:** [Page 2: NAPS2 Setup & ScanGear Settings](NAPS2-Setup-and-ScanGear-Settings) &nbsp;|&nbsp; **Back to Start:** [Page 1: Driver Installation](Home)



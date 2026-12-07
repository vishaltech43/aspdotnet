# Docquill — Invoice & Receipt Extraction

A React + TypeScript frontend for uploading **Invoices** and **Receipts**, extracting structured data with **Azure AI Document Intelligence**, reviewing highlighted fields side by side, and exporting the results.

---

## Extraction Flow

```text
1. Select Document Type (Invoice / Receipt) & Upload File
                      │
                      ▼
2. Live Processing (Received → Stored → Extraction → Completed)
                      │
                      ▼
3. Split-Pane Review (PDF/Image Highlights + Fields, Items & JSON)
                      │
                      ▼
4. Edit (Optional) & Export (CSV / JSON)
```

---

## Flow Walkthrough & Screenshots

### 1. Select Document Type & Upload
Select **Invoice** or **Receipt**, then drag & drop or browse files (`PDF`, `JPG`, `PNG`, `BMP`, `TIFF`, `HEIF`).

![Select Document Type and Upload](docs/screenshots/upload-ui-1.png)

---

### 2. Review Selected File & Live Extraction Progress
Confirm the selected file and track the 4-step pipeline (`Document Received` → `Securely Stored` → `Information Extraction` → `Completed`).

![Review Selected Document and Extraction Progress](docs/screenshots/upload-ui-2.png)

---

### 3. Extraction Completed & Recent Activity
Once processing finishes, open the document directly from the progress card or the **Recent Activity** list.

![Extraction Completed](docs/screenshots/upload-ui-3.png)

---

### 4. All Documents List
Search, filter by status or date range, and manage all extracted documents in one workspace.

![All Documents List](docs/screenshots/Doc-list-page.png)

---

### 5. Split-Pane Extraction Review (`All Highlights` + `Fields`)
View all extracted bounding regions highlighted with **Smart Colors** alongside the **Fields** tab (with confidence scores, inline **Edit**, **Copy**, **Export CSV**, and **Export JSON**).

![Split-Pane Extraction Review with All Highlights](docs/screenshots/open-a-doc.png)

---

### 6. Focused Field Highlighting (`Selected Only`)
Click any extracted field card (such as **Amount Due**) to highlight its exact location on the document.

![Focused Field Highlighting](docs/screenshots/open-a-doc2.png)

---

### 7. Line Items Extraction (`Items` Tab)
Inspect structured line items (`Description`, `Qty`, `Unit Price`, `Amount`, and confidence) synced with the corresponding row on the document.

![Extracted Line Items](docs/screenshots/open-a-doc-lineitem.png)

---

### 8. Inline Field Editing & Original Comparison
Edit any extracted field or line item inline—showing the **Edited** badge, strikethrough **Original Extracted** value, one-click **Restore**, and the original region highlighted on the PDF.

![Inline Field Editing and Restore](docs/screenshots/Edit%20field.png)

---

### 9. Original JSON Payload Inspector (`JSON` Tab)
Search, copy, or download the raw Azure Document Intelligence JSON output.

![Original JSON Payload Inspector](docs/screenshots/open-a-doc-json.png)

---

### 10. Edited JSON Diff & Export (`Edited JSON`)
Switch between **Original JSON** and **Edited JSON** to inspect highlighted changes (`isEdited`, `originalValue`), **Restore All**, or export via **Export CSV** / **Export JSON**.

![Edited JSON Diff and Export](docs/screenshots/Edited-json.png)

---

### 11. Document Actions Bar (Download CSV/JSON, Restore All & Delete)
Use the top action bar to download extracted data (**Export CSV** / **Export JSON**), revert all edits with **Restore All**, or delete the document.

![Document Actions Bar - Export and Restore All](docs/screenshots/Document-top-tab.png)

---

### 12. Validation Results & Error Detection (`Needs Review`)
When required fields are missing or validation rules fail, the **Validation Results** panel flags the document as **Needs Review** and lists each rule error clearly.

![Validation Results and Missing Field Errors](docs/screenshots/Error.png)

---

## Core Extraction Features

- **Document Types**:
  - **Invoice (`prebuilt-invoice`)** — Vendor, customer, invoice ID, dates, subtotal, tax, total, and line items.
  - **Receipt (`prebuilt-receipt`)** — Merchant, transaction date, totals, tax, and purchased items.
- **Supported Files**: `PDF`, `JPG`, `JPEG`, `PNG`, `BMP`, `TIFF`, `HEIF` (configurable size limit via `VITE_MAX_FILE_MB`).
- **Interactive Preview**: Bidirectional sync between extracted fields/line items and bounding-box highlights (`Selected Only` / `All Highlights` + `Smart Colors`).
- **Validation & Editing**: Flags missing required fields and rule errors (`Needs Review`), supports inline field/line-item editing with restore-to-original, plus one-click **Export CSV** and **Export JSON**.

---

## Quick Start

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure `.env`**
   ```env
   VITE_USE_MOCK=true
   VITE_API_URL=http://localhost:5000
   VITE_MAX_FILE_MB=10
   ```
   - Set `VITE_USE_MOCK=true` to run with simulated extraction in the browser.
   - Set `VITE_USE_MOCK=false` and set `VITE_API_URL` to connect to your backend API.

3. **Run the app**
   ```bash
   npm run dev
   ```

4. **Build for production**
   ```bash
   npm run build
   ```

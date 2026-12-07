# Docquill — Intelligent Document Extraction & Review

A React 18 + TypeScript + Vite + Tailwind CSS application for **automated document data extraction, visual verification, validation, and export**, powered by **Azure AI Document Intelligence** through a custom backend API.

---

## Table of Contents

1. [Extraction Overview](#1-extraction-overview)
2. [Screenshots](#2-screenshots)
3. [Extraction Pipeline & Architecture](#3-extraction-pipeline--architecture)
4. [Core Extraction Features](#4-core-extraction-features)
   - [Supported Models & File Formats](#supported-models--file-formats)
   - [Field & Line-Item Parsing](#field--line-item-parsing)
   - [Interactive Bounding-Box Viewer](#interactive-bounding-box-viewer)
   - [Validation & Math Checks](#validation--math-checks)
   - [Human-in-the-Loop Editing & Versioning](#human-in-the-loop-editing--versioning)
   - [CSV & JSON Export](#csv--json-export)
5. [Getting Started](#5-getting-started)
   - [Running in Mock Mode](#running-in-mock-mode)
   - [Connecting to the Live Backend API](#connecting-to-the-live-backend-api)
6. [Backend API Contract](#6-backend-api-contract)
7. [Project Structure](#7-project-structure)
8. [Build & Verification](#8-build--verification)

---

## 1. Extraction Overview

Docquill streamlines the end-to-end document extraction lifecycle:

1. **Upload & Model Selection** — Upload invoices, receipts, or multi-page documents with client-side format, size, and duplicate checks.
2. **Asynchronous AI Extraction** — Documents are analyzed via Azure AI Document Intelligence (`prebuilt-invoice`, `prebuilt-receipt`, `prebuilt-layout`, `prebuilt-read`) while the UI polls every `2.5s` across `Uploaded` → `Processing` → `Completed` / `NeedsReview` / `Failed`.
3. **Visual Split-Pane Review** — Inspect the original PDF/image alongside extracted **Fields**, **Line Items**, **Raw/Edited JSON**, and **Tables**.
4. **Polygon Highlighting** — Click or hover any extracted field or line item to highlight its exact normalized bounding polygon on the document page.
5. **Validation & Inline Correction** — Review automated validation rules (`Error` / `Warning`), edit extracted values inline with original-value diffs, and export clean **CSV** or **JSON** payloads.

---

## 2. Screenshots

> Replace the placeholder paths below with your captured screenshots (recommended folder: `docs/screenshots/`).

### 2.1 Document Upload & Extraction Queue
*Shows model selection (`Invoice` / `Receipt`), drag-and-drop staging, validation checks, and live extraction status polling.*

<!-- Add your screenshot to docs/screenshots/upload-extraction.png -->
![Document Upload and Extraction Queue](docs/screenshots/upload-extraction.png)

---

### 2.2 Split-Pane Extraction Review & Bounding-Box Highlights
*Shows the PDF/image viewer on the left with interactive polygon highlights synced to the extracted `Fields` panel on the right.*

<!-- Add your screenshot to docs/screenshots/extraction-review-highlights.png -->
![Split-Pane Extraction Review and Highlights](docs/screenshots/extraction-review-highlights.png)

---

### 2.3 Line Items & Tables Extraction
*Shows structured line-item cards (`Description`, `Qty`, `Unit Price`, `Amount`, confidence score) and extracted table grids.*

<!-- Add your screenshot to docs/screenshots/line-items-tables.png -->
![Extracted Line Items and Tables](docs/screenshots/line-items-tables.png)

---

### 2.4 Validation Rules & Inline Field Editing
*Shows validation error/warning banners, field-level error badges, inline editing, and original vs. edited value comparison.*

<!-- Add your screenshot to docs/screenshots/validation-inline-editing.png -->
![Validation Checks and Inline Editing](docs/screenshots/validation-inline-editing.png)

---

### 2.5 JSON Payload View & Export
*Shows the live JSON inspector (`Original` vs. `Edited` payload with `azurePayload`) and CSV/JSON export actions.*

<!-- Add your screenshot to docs/screenshots/json-export.png -->
![JSON Viewer and Export](docs/screenshots/json-export.png)

---

## 3. Extraction Pipeline & Architecture

The browser **never** communicates directly with Azure AI Document Intelligence (no Azure keys or SDKs live in the frontend). All uploads, analysis jobs, and extracted payloads flow through the backend API:

```text
  [ User Browser ]
         │
         │  POST /api/documents/upload (multipart/form-data: files, modelId, userId)
         ▼
  [ Backend API ] ───────────────► [ Storage / Queue ]
         │                                  │
         │                                  ▼
         │                   [ Azure AI Document Intelligence ]
         │                   (prebuilt-invoice / receipt / layout / read)
         │                                  │
         │                                  ▼
         │                    [ Extracted JSON + Validation Issues ]
         │                                  │
  [ User Browser ] ◄────────────────────────┘
  • Polls GET /api/documents & GET /api/documents/{id} every 2.5s
  • Fetches GET /api/documents/{id}/json & /file for split-pane review
```

---

## 4. Core Extraction Features

### Supported Models & File Formats

| Model ID | Label | Extracted Output | Supported Formats |
| :--- | :--- | :--- | :--- |
| `prebuilt-invoice` | Invoice | Vendor, customer, invoice ID/date, subtotal, tax, total, line items | PDF, JPG, JPEG, PNG, BMP, TIFF, HEIF |
| `prebuilt-receipt` | Receipt | Merchant, transaction date, totals, tax, purchased items | PDF, JPG, JPEG, PNG, BMP, TIFF, HEIF |
| `prebuilt-layout` | Layout | Text blocks, tables, layout structure | PDF, DOCX, DOC, PPTX, XLS, XLSX, Images |
| `prebuilt-read` | Read | Full OCR text and page content | PDF, DOCX, DOC, PPTX, XLS, XLSX, Images |

- **Upload Guards** (`src/pages/Documents.tsx`):
  - Requires selecting a document type (`Invoice` or `Receipt`) before upload.
  - Enforces per-file size limits via `VITE_MAX_FILE_MB` (default `4` MB).
  - Prevents duplicate filenames within the active user's workspace.
  - Displays a configurable free-tier page limit notice (`VITE_PAGE_LIMIT_NOTE`) when a document exceeds 2 pages.

---

### Field & Line-Item Parsing

Handled in `src/services/documentService.ts` (`parseExtractedFields`):

- **Fields**: Reads `analyzeResult.documents[0].fields` (or top-level `fields`), formats camelCase keys into readable labels, extracts currency objects (`amount` + `symbol`), strings, numbers, and confidence scores (`0–1` rendered as percentages).
- **Line Items**: Parses `Items` arrays into structured `LineItem` objects (`description`, `quantity`, `unitPrice`, `amount`, `confidence`) and mirrors them in both the **Fields** and **Items** tabs.
- **Bounding Box Normalization** (`extractBoundingBox` & `resolveLineItemBoundingBox`):
  - Converts Azure `boundingRegions` polygons into normalized `[0, 1]` coordinates relative to page width/height.
  - Resolves individual line-item row highlights using a 3-step fallback:
    1. Child property `boundingRegions` (`Description`, `Amount`, `UnitPrice`, `Quantity`, etc.)
    2. Matching OCR `pages[].lines` by description text and grouping same-row polygons on the Y-axis
    3. Row-band clustering across parent `Items.boundingRegions`

---

### Interactive Bounding-Box Viewer

Implemented in `src/components/common/DocumentViewer.tsx`:

- Renders multi-page PDFs via `react-pdf` (`pdfjs-dist`) and image files with responsive scaling and fullscreen mode.
- **Bidirectional Sync**:
  - Clicking or hovering a field/line item highlights its exact SVG polygon on the document and automatically navigates to the corresponding page.
  - Clicking a highlighted box on the document selects and scrolls to the matching card in the **Fields** or **Items** tab.
- **Highlight Modes & Themes**:
  - Toggle highlights on/off or switch between **selected-only** and **show all highlights**.
  - Choose from 4 persisted themes (`amber`, `semantic`, `indigo`, `emerald`), where `semantic` color-codes totals (emerald), taxes (amber), line items (indigo), dates/terms (cyan), and vendors/customers (purple).

---

### Validation & Math Checks

Implemented in `src/pages/DocumentReview.tsx`:

- **Backend Validation Panel**: Displays `validationIssues` (`ruleCode`, `severity`: `Error` | `Warning`, `fieldName`, `message`) sorted with errors first, along with an overall summary badge (`Passed`, `Passed with warnings`, or `Needs review`).
- **Field-Level Indicators**: Fields linked to validation issues display inline `Error` or `Warning` badges, colored borders, and detailed rule messages.
- **Live Invoice Math Check**: Automatically evaluates `SubTotal + TotalTax == InvoiceTotal` (within `$0.01` tolerance) as fields are reviewed or edited.

---

### Human-in-the-Loop Editing & Versioning

- **Inline Editing**: Edit any extracted field (via **Edit** button or double-click) or multi-column line item (`Description`, `Quantity`, `Unit Price`, `Amount`).
- **Original vs. Edited Tracking**:
  - Edited fields display an `Edited` badge alongside the original extracted value (`Original Extracted`) with a strikethrough comparison.
  - Supports **Restore** on individual fields and **Restore All** to revert all changes back to the baseline extraction.
  - Persists edits to `localStorage` and syncs via `PUT /api/documents/{id}/fields` when running against a live backend.

---

### CSV & JSON Export

Available from the top bar of the Document Review page (`src/pages/DocumentReview.tsx`):

- **Export CSV** (`<filename>-fields.csv`): Exports all extracted fields (`Field Key`, `Field Label`, `Value`, `Confidence`, `Page`) followed by extracted line items (`Description`, `Quantity`, `Unit Price`, `Amount`, `Confidence`).
- **Export JSON** (`<filename>-original.json` or `<filename>-edited.json`): Exports the structured document payload including metadata, `isEdited` flags, `originalValue` diffs, `fields`, `lineItems`, `text`, `tables`, and the updated `azurePayload`.

---

## 5. Getting Started

### Prerequisites

- **Node.js** 18+ and **npm**

### Install Dependencies

```bash
npm install
```

### Environment Variables

Configure `.env` (see `.env.example`):

```env
# Set to 'true' for client-side mock mode, or 'false' for live backend API
VITE_USE_MOCK=true

# Base URL of the backend API
VITE_API_URL=http://localhost:5000

# Max file upload size in MB (Azure free tier = 4 MB, standard tier = 500 MB)
VITE_MAX_FILE_MB=4

# Optional notice shown for documents exceeding 2 pages on Azure free tier
VITE_PAGE_LIMIT_NOTE=""
```

### Running in Mock Mode

With `VITE_USE_MOCK=true`, Docquill runs entirely in the browser using `localStorage` persistence and simulated extraction lifecycles (`Uploaded` → `Processing` → `Completed`):

```bash
npm run dev
```

### Connecting to the Live Backend API

1. Set `VITE_USE_MOCK=false` and `VITE_API_URL` in `.env` to point to your backend server (e.g., `http://localhost:5025`).
2. Ensure CORS is enabled on the backend for the frontend origin (e.g., `http://localhost:5173`).
3. Start the dev server:
   ```bash
   npm run dev
   ```

---

## 6. Backend API Contract

When `VITE_USE_MOCK=false`, `src/services/documentService.ts` expects the following endpoints:

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/documents` | List document summaries (supports `?userId=` / `X-User-Id`) |
| `POST` | `/api/documents/upload` | Upload file(s) (`files`, `modelId`, `userId`) and start extraction |
| `GET` | `/api/documents/{id}` | Retrieve document metadata, status, and `validationIssues` |
| `GET` | `/api/documents/{id}/json` | Retrieve raw Azure Document Intelligence JSON payload |
| `GET` | `/api/documents/{id}/file` | Stream original PDF or image for the document previewer |
| `POST` | `/api/documents/{id}/extract` | Re-run extraction on an existing or failed document |
| `PUT` | `/api/documents/{id}/fields` | Persist human-reviewed field edits |
| `DELETE` | `/api/documents/{id}` | Permanently delete a document and its artifacts |

---

## 7. Project Structure

```text
src/
├── components/
│   ├── common/
│   │   ├── DocumentViewer.tsx      # PDF/image previewer + SVG bounding-box overlays
│   │   ├── JsonCodeViewer.tsx      # Formatted JSON viewer for extraction payloads
│   │   ├── Badge.tsx               # Status badges (Completed, NeedsReview, Failed, etc.)
│   │   └── ...
│   ├── landing/                    # Landing page preview & sections
│   └── layout/                     # AppLayout, Navbar, Sidebar
├── context/
│   ├── AuthContext.tsx             # User session management
│   └── ToastContext.tsx            # Notification toasts
├── mocks/
│   └── documentMockData.ts         # Sample documents & mock extraction generator
├── models/
│   └── documentModels.ts           # TypeScript interfaces (DocumentDetail, ExtractedField, LineItem, ValidationIssue, BoundingBox)
├── pages/
│   ├── Documents.tsx               # Upload dropzone, model selector, validation, & activity queue
│   ├── AllDocuments.tsx            # Searchable/filterable document table
│   ├── DocumentReview.tsx          # Split-pane extraction review, validation, editing, & CSV/JSON export
│   ├── Login.tsx                   # Authentication & product landing view
│   └── Settings.tsx                # Application preferences
└── services/
    └── documentService.ts          # API client, mock mode engine, field/line-item & bounding-box parser
```

---

## 8. Build & Verification

Run TypeScript type-checking and create a production bundle:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

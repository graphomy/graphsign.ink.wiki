# Visual Document Editor & Field Placement (FR-008 & FR-009)

The **Visual Document Editor** provides an interactive multi-page canvas where document authors place signature elements, text inputs, dates, and selection fields with recipient assignment, validation rules, and simulation preview.

---

## 🎨 Canvas Architecture & Navigation Controls

* **Multi-Page Layout**: Renders contract pages sequentially with clear visual page breaks and page numbers.
* **Canvas Controls**:
  * **Zoom In / Zoom Out**: Smooth zoom stepping from 50% to 200%.
  * **Fit to Width / Reset Zoom**: Auto-centers and scales page to viewport width.
  * **Left-Hand Thumbnail Drawer**: Visual sidebar displaying rendered page thumbnails for instant navigation across multi-page contracts.
* **Normalized Coordinate System**: Coordinates are stored as percentage offsets (`x%`, `y%`, `width%`, `height%`, `pageNumber`) ensuring responsive rendering across high-DPI monitors, tablets, and mobile screens.

---

## 🛠️ Field Palette & Supported Field Types

| Icon | Field Type | Purpose | Validation Options |
| :--: | :--- | :--- | :--- |
| ✍️ | **SIGNATURE** | Primary legal electronic signature | Required toggle |
| 🔤 | **INITIALS** | Signer initials for margins and terms | Required toggle |
| 📝 | **TEXT** | Single-line or multi-line text input | Required, min/max length, custom regex |
| 📅 | **DATE** | Date signed or specified date picker | Date formats (`DD-MON-YYYY`, `MM/DD/YYYY`) |
| ✉️ | **EMAIL** | Email address input | RFC 5322 regex validation |
| 🏢 | **COMPANY** | Organization name or designation | Required toggle |
| ☑️ | **CHECKBOX** | Acknowledgment checkbox | Required toggle |
| 🔘 | **RADIO** | Single selection among mutually exclusive choices | Choice list options |
| 🔽 | **DROPDOWN** | Select from option menu | Choice list options |

---

## 👥 Recipient Assignment & Visual Color Coding

* Authors configure recipients (*Signer 1*, *Signer 2*, *Approver*, *Viewer*).
* Every placed field is bound to a specific recipient.
* **Color Coding**: Each recipient is automatically assigned a distinct high-contrast color badge and canvas border highlighting, making multi-party contracts intuitive to inspect at a glance.

---

## ⚙️ Field Validation & Property Inspector

Clicking any field on the canvas opens the right-hand Property Inspector:

* **Label & Placeholder**: User-friendly prompt and instructional text.
* **Required Constraint**: Toggles mandatory completion before the signer can submit.
* **Validation Rules**:
  * `email`: Enforces valid RFC 5322 email syntax.
  * `number`: Enforces numeric digits and range bounds (min/max).
  * `regex`: Custom regular expression pattern with friendly error message.

---

## 👁️ Signer Simulation (Preview Mode)

* Authors can toggle between **Edit Mode** and **Preview Mode** at any time.
* The **Recipient Switcher** allows authors to test the perspective of each signer.
* Interactive simulation verifies field tab ordering, dropdown menus, and validation rules before the envelope is dispatched.

---

## 🔌 API Endpoints for Fields & Recipients

### 1. Fetch Fields & Recipients

```http
GET /api/v1/agreements/:id/fields
Authorization: Bearer <jwt-token>
```

### 2. Save Fields & Recipients

```http
PUT /api/v1/agreements/:id/fields
Authorization: Bearer <jwt-token>
Content-Type: application/json

{
  "fields": [
    {
      "id": "fld_sig_1",
      "type": "SIGNATURE",
      "pageNumber": 1,
      "x": 12.5,
      "y": 80.2,
      "width": 25.0,
      "height": 6.5,
      "label": "Authorized Representative Signature",
      "recipientId": "recip_1",
      "isRequired": true
    },
    {
      "id": "fld_date_1",
      "type": "DATE",
      "pageNumber": 1,
      "x": 40.0,
      "y": 80.2,
      "width": 20.0,
      "height": 6.5,
      "label": "Date Signed",
      "recipientId": "recip_1",
      "isRequired": true
    }
  ],
  "recipients": [
    {
      "id": "recip_1",
      "name": "Jane Doe",
      "email": "jane@acme.com",
      "role": "signer",
      "routingOrder": 1,
      "color": "#2563EB"
    }
  ]
}
```\n
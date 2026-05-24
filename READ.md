
> **Note**: `calendar.html` is not strictly required – you can replace the link with your own implementation or keep it as a placeholder.

---

## 🚀 Getting Started

### 1. Clone or download
Save all `.html` files in a single folder.

### 2. Open the application
Simply open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari).  
No server or build step is needed.

### 3. Create an account
- Click **Register** and choose **Investor** or **Entrepreneur**.
- Password strength meter helps you create a secure password.
- After registration, log in with your email and password.

### 4. Use demo accounts (pre‑loaded)
If you prefer to test immediately, use these built‑in accounts:

| Role         | Email                     | Password |
|--------------|---------------------------|----------|
| Investor     | `investor@nexus.com`      | `pass123` |
| Entrepreneur | `entrepreneur@nexus.com`  | `pass123` |

> The first time you open the application, demo users, wallets, meetings, and documents are automatically created.

### 5. Two‑Factor Authentication (Mock)
After login, you will be prompted for a 6‑digit code.  
Use **`123456`** to proceed.

---

## 👥 Role‑Based Workflows

### Investor
- **Dashboard** – View wallet balance, upcoming meetings, pending requests (sent by you).
- **Schedule a Meeting** – Click “Schedule New Meeting”, enter entrepreneur email, date/time, title.
- **Send Funding** – Select an entrepreneur, enter amount, and transfer (wallet balance updates).
- **Review Documents** – Go to Documents page to see all uploaded documents and sign them.
- **Join Video Call** – From any accepted meeting, click “Join Call”.

### Entrepreneur
- **Dashboard** – See wallet balance, upcoming meetings, and **Investor Meeting Requests**.
- **Respond to Requests** – Accept or decline incoming meeting requests. Accepted ones move to “Upcoming Meetings”.
- **Upload Documents** – Go to Documents page, upload PDF/images.
- **Sign Documents** – Draw signature and sign the current draft document.
- **Join Video Call** – From accepted meetings, use the “Join Call” button.

---

## 🔧 Core Modules Explained

### Authentication (`login.html`)
- Registration with role selection.
- Password strength indicator.
- Mock 2FA (code `123456`).
- Redirect to role‑specific dashboard after login.

### Meeting System (`meetings.html` & dashboards)
- Investor sends a meeting request (stored in `nexus_meetings`).
- Entrepreneur sees pending requests with **Accept**/**Decline**.
- Accepted meetings appear in “Upcoming Meetings” with a join button.

### Video Call (`video.html`)
- Uses `getUserMedia()` for camera/mic.
- Simulates a remote video stream.
- Controls: mute audio, toggle video, screen share, end call.
- Call timer and ESC key to end.
- Redirects to the correct dashboard after the call.

### Document Chamber (`documents.html`)
- Upload files (entrepreneur only).
- Signature pad (canvas) – draw with mouse/finger.
- Change document status: Draft ↔ In Review ↔ Signed.
- Investors can sign any document using the per‑document “Sign” button.

### Wallet & Payments (`payments.html`)
- View current balance (from `nexus_wallet`).
- Deposit / withdraw / transfer to other users.
- **Funding Deal** (Investor only) – send money to an entrepreneur.
- Transaction history table.

### Data Persistence
All data is stored in `localStorage` under these keys:

| Key                  | Description                         |
|----------------------|-------------------------------------|
| `nexus_session`      | Logged‑in user object               |
| `nexus_users`        | Array of all registered users       |
| `nexus_wallet`       | Object mapping user ID → balance     |
| `nexus_meetings`     | Array of meeting objects            |
| `nexus_documents`    | Array of document objects           |
| `nexus_transactions` | Array of payment/funding transactions |

---

## 🧪 Testing the Workflow

1. **Register two accounts** – one Investor, one Entrepreneur.
2. **Login as Investor** → Schedule a meeting with the Entrepreneur’s email.
3. **Login as Entrepreneur** → Accept the meeting request.
4. **Login as Investor** again → The meeting is now in “Upcoming Meetings”. Join the call.
5. **Entrepreneur uploads a document** (Documents page) and signs it.
6. **Investor reviews and signs** the same document.
7. **Investor sends funding** via the Payments page → Entrepreneur’s wallet increases.

---

## 🎨 Customisation

- **Tailwind CSS** – Modify colours, spacing, and components by editing the classes in the HTML files.
- **Mock data initialisation** – Edit the `initMockData()` functions inside each dashboard to change the demo meetings, documents, or wallets.
- **Add real backend** – Replace `localStorage` calls with API endpoints (e.g., fetch/axios).

---

## ❓ Troubleshooting

| Issue                                  | Solution                                                                 |
|----------------------------------------|--------------------------------------------------------------------------|
| “No upcoming meetings” / “No pending requests” | The demo data may have been cleared. Log out, clear localStorage, and reload. The app will recreate mock data automatically. |
| Video call camera/mic not working      | Ensure you have granted browser permissions. Refresh and allow access.   |
| Signature pad not drawing correctly    | Check that `signature_pad` library loaded. The canvas size adjusts automatically. |
| Logout redirects to `login.html`       | It now redirects to `index.html` (landing page). Update if you prefer a different page. |

---

## 📄 License

This project is **open source** and free to use, modify, and distribute.

---

##  Acknowledgements

- [Tailwind CSS](https://tailwindcss.com/)
- [Font Awesome](https://fontawesome.com/)
- [Signature Pad](https://github.com/szimek/signature_pad)
- [Flatpickr](https://flatpickr.js.org/) (used in meeting modals)

---

## 📬 Contact

For questions or contributions, please open an issue on the project repository or contact the development team.

**Enjoy using Nexus Platform!**

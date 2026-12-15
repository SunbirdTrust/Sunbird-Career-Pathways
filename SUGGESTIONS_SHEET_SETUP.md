# 💬 Visitor Suggestions & Feedback → Google Sheet Setup Guide

The **Suggestions & Feedback** section in [`index.html`](index.html) and [`google-sites-embed.html`](google-sites-embed.html) is ready to send visitor submissions directly into a Google Sheet via a free **Google Apps Script Web App**.

---

## Step 1: Create or Open Your Google Sheet

1. Go to [sheets.google.com](https://sheets.google.com) and create a new spreadsheet (or open your existing Pathfinder spreadsheet).
2. You do **not** need to create columns manually — the script below automatically creates a **`Suggestions`** tab with formatted headers on the first submission.

Columns logged automatically:
`Timestamp` | `Submission Type` | `Related Section` | `Topic / Title` | `Reference URL` | `Details / Feedback` | `Visitor Role` | `Visitor Name` | `Contact (Email / Phone)` | `Source Page` | `Status`

---

## Step 2: Add the Google Apps Script

1. In your Google Sheet, click **Extensions** → **Apps Script**.
2. Delete any placeholder code in `Code.gs` and paste the following script:

```javascript
const SHEET_NAME = 'Suggestions';

const HEADERS = [
  'Timestamp',
  'Submission Type',
  'Related Section',
  'Topic / Title',
  'Reference URL',
  'Details / Feedback',
  'Visitor Role',
  'Visitor Name',
  'Contact (Email / Phone)',
  'Source Page',
  'Status'
];

// Optional: Set an email address below if you want an email alert on every new submission
const NOTIFY_EMAIL = '';

function sanitizeCell(value, maxLen) {
  const cleaned = String(value || '')
    .replace(/[\u0000-\u0008\u000B\u000C\u000E-\u001F]/g, '')
    .trim()
    .slice(0, maxLen || 1000);

  // Prevent Google Sheets formula injection when opening untrusted visitor text
  if (/^[=+\-@\t\r]/.test(cleaned)) {
    return "'" + cleaned;
  }
  return cleaned;
}

function sanitizeUrl(value) {
  const raw = String(value || '').trim().slice(0, 500);
  if (!raw) return '';
  if (!/^https?:\/\//i.test(raw)) return '';
  return sanitizeCell(raw, 500);
}

function jsonResponse(obj) {
  return ContentService
    .createTextOutput(JSON.stringify(obj))
    .setMimeType(ContentService.MimeType.JSON);
}

function doGet() {
  return jsonResponse({
    ok: true,
    service: 'Pathfinder Suggestions & Feedback Endpoint'
  });
}

function doPost(e) {
  try {
    let payload = {};
    if (e && e.postData && e.postData.contents) {
      payload = JSON.parse(e.postData.contents);
    } else if (e && e.parameter) {
      payload = e.parameter;
    }

    // Silently ignore automated bots that fill the hidden honeypot field
    if (String(payload.website_hp || '').trim() !== '') {
      return jsonResponse({ ok: true, ignored: true });
    }

    const type = sanitizeCell(payload.type || 'Suggest Addition', 60);
    const section = sanitizeCell(payload.section || 'General / Entire Portal', 80);
    const topic = sanitizeCell(payload.topic, 160);
    const url = sanitizeUrl(payload.url);
    const details = sanitizeCell(payload.details, 2000);
    const role = sanitizeCell(payload.role || 'Student', 60);
    const name = sanitizeCell(payload.name, 100);
    const contact = sanitizeCell(payload.contact, 120);
    const sourcePage = sanitizeCell(payload.sourcePage, 300);

    if (topic.replace(/^'/, '').length < 3) {
      return jsonResponse({ ok: false, error: 'Topic / title is too short.' });
    }
    if (details.replace(/^'/, '').length < 10) {
      return jsonResponse({ ok: false, error: 'Details must be at least 10 characters.' });
    }

    const lock = LockService.getScriptLock();
    lock.waitLock(10000);
    try {
      const ss = SpreadsheetApp.getActiveSpreadsheet();
      let sheet = ss.getSheetByName(SHEET_NAME);
      if (!sheet) {
        sheet = ss.insertSheet(SHEET_NAME);
      }
      if (sheet.getLastRow() === 0) {
        sheet.appendRow(HEADERS);
        sheet.getRange(1, 1, 1, HEADERS.length)
          .setFontWeight('bold')
          .setBackground('#1e3a8a')
          .setFontColor('#ffffff');
        sheet.setFrozenRows(1);
      }

      sheet.appendRow([
        new Date(),
        type,
        section,
        topic,
        url,
        details,
        role,
        name,
        contact,
        sourcePage,
        'Pending Review'
      ]);
    } finally {
      lock.releaseLock();
    }

    if (NOTIFY_EMAIL) {
      MailApp.sendEmail({
        to: NOTIFY_EMAIL,
        subject: '[Pathfinder Suggestion] ' + type + ': ' + topic,
        body:
          'Section: ' + section + '\n' +
          'Topic: ' + topic + '\n' +
          'Link: ' + (url || 'N/A') + '\n' +
          'Role: ' + role + '\n' +
          'Name: ' + (name || 'Anonymous') + '\n' +
          'Contact: ' + (contact || 'N/A') + '\n\n' +
          'Details:\n' + details
      });
    }

    return jsonResponse({ ok: true, message: 'Suggestion recorded successfully.' });
  } catch (err) {
    return jsonResponse({
      ok: false,
      error: err && err.message ? err.message : 'Unable to save submission.'
    });
  }
}
```

3. Click **Save** (💾) and give the project a name (e.g., `Pathfinder Suggestions Receiver`).

---

## Step 3: Deploy as a Web App

1. Click **Deploy** (top right) → **New deployment**.
2. Click the gear icon (⚙️) next to *Select type* and choose **Web app**.
3. Set:
   - **Description:** `Pathfinder Visitor Suggestions v1`
   - **Execute as:** `Me`
   - **Who has access:** `Anyone` *(required so public visitors on your website can submit without signing in to Google)*
4. Click **Deploy**.
5. Click **Authorize access**, select your Google account, and if you see *"Google hasn't verified this app"*, click **Advanced** → **Go to ... (unsafe)** → **Allow**.
6. Copy the **Web app URL** (it starts with `https://script.google.com/macros/s/` and ends with `/exec`).

> **Quick check:** Paste that `/exec` URL into a new browser tab. You should see `{"ok":true,"service":"Pathfinder Suggestions & Feedback Endpoint"}`.

---

## Step 4: Connect the URL to Your Website Files

1. Open [`index.html`](index.html) and find `SUGGESTION_SHEET_SCRIPT_URL`:
   ```javascript
   const SUGGESTION_SHEET_SCRIPT_URL = 'https://script.google.com/macros/s/YOUR_DEPLOYMENT_ID/exec';
   ```
2. Paste the same `/exec` URL into [`google-sites-embed.html`](google-sites-embed.html) if you also use direct Google Sites HTML embedding.
3. Save and push to GitHub (or re-paste [`google-sites-embed.html`](google-sites-embed.html) into Google Sites).

Once `SUGGESTION_SHEET_SCRIPT_URL` is non-empty, the admin setup notice disappears automatically and visitors can submit directly to your `Suggestions` sheet tab.

---

## Maintenance Notes

- **Editing the Apps Script later:** If you change `Code.gs` later, go to **Deploy → Manage deployments → Edit (pencil icon) → Version: New version → Deploy** so your `/exec` URL serves the updated script.
- **Reviewing entries:** All rows arrive with Status = `Pending Review`. After verifying official links and details, update the status to `Approved` and add the approved content to the portal (or post an announcement in your Notices Google Sheet).

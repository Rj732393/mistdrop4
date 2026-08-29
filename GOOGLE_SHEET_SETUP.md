# Google Sheet se Enquiry Form Connect Karna

## Step 1 — Sheet banayein
Google Sheets me nayi sheet banayein, pehli row me ye headers dalein:

```
Timestamp | Name | BusinessName | BusinessType | BottleType | Phone | Email | Quantity | City | Message
```

(Contact page ke liye: Timestamp | Name | BusinessType | Phone | Email | Message)

## Step 2 — Apps Script add karein
Sheet me: **Extensions → Apps Script**. Purana code hata kar ye paste karein:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var data = JSON.parse(e.postData.contents);

  sheet.appendRow([
    new Date(),
    data.Name || "",
    data.BusinessName || "",
    data.BusinessType || "",
    data.BottleType || "",
    data.Phone || "",
    data.Email || "",
    data.Quantity || "",
    data.City || "",
    data.Message || ""
  ]);

  return ContentService.createTextOutput(JSON.stringify({ status: "success" }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

## Step 3 — Deploy karein
1. Top-right **Deploy → New deployment**
2. Type: **Web app**
3. Execute as: **Me**
4. Who has access: **Anyone**
5. **Deploy** dabayein, permissions allow karein
6. Jo URL milega (ending `/exec`) usko copy karein

## Step 4 — Website me paste karein
`catalog.html` aur `contact.html` dono me, bottom `<script>` me ye line dhundhein:

```javascript
const SHEET_WEBHOOK_URL = "PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE";
```

Isme apna copied URL paste kar dein. Save karein — ab dono forms ki entries seedhe aapki Google Sheet me aayengi.

**Note:** Contact page ka form Sheet me alag columns bhejta hai (BusinessName/BottleType/Quantity/City missing honge) — agar chahein to same sheet use kar sakte hain, missing columns khaali rahenge, ya alag sheet/tab bana sakte hain.

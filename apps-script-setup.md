# Google Apps Script Setup for Email Signups

## Steps

1. Open the spreadsheet: https://docs.google.com/spreadsheets/d/17c_CWNY4C9zOuq0ALtiN7UjSof3AA1NaY2d8hW2HeoY/edit
2. Go to **Extensions → Apps Script**
3. Delete any existing code and paste the code below
4. Click **Deploy → New deployment**
5. Type = **Web app**
6. Execute as = **Me**
7. Who has access = **Anyone**
8. Click **Deploy** → Authorize when prompted
9. Copy the Web App URL and send it to Dave

## Code to paste:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName('Signups');
  var email = e.parameter.email;
  var timestamp = new Date().toISOString();
  sheet.appendRow([email, timestamp]);
  return ContentService.createTextOutput(JSON.stringify({status: 'ok'}))
    .setMimeType(ContentService.MimeType.JSON);
}

function doGet(e) {
  return doPost(e);
}
```

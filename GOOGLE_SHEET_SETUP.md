# Google Sheet Setup for "Download the App" Form

## Step 1: Create a Google Sheet
1. Go to https://sheets.google.com and create a new spreadsheet
2. Name it "Brivia Club App Requests"
3. In the first row, add these headers:
   - A1: `Timestamp`
   - B1: `Name`
   - C1: `Mobile`
   - D1: `Email`
   - E1: `Source`

## Step 2: Open Apps Script
1. In your Google Sheet, go to **Extensions > Apps Script**
2. Delete any existing code and paste the following:

```javascript
const SHEET_NAME = 'Sheet1'; // Change if your sheet tab has a different name

function doPost(e) {
  try {
    const sheet = SpreadsheetApp.getActiveSpreadsheet().getSheetByName(SHEET_NAME);
    if (!sheet) throw new Error('Sheet not found: ' + SHEET_NAME);

    let data = {};
    if (e && e.postData && e.postData.contents) {
      const params = e.postData.contents.split('&')
        .map(p => p.split('='))
        .reduce((acc, [k, v]) => {
          // Replace + with space, then decode
          acc[decodeURIComponent(k)] = decodeURIComponent((v || '').replace(/\+/g, ' '));
          return acc;
        }, {});
      data = params;
    }

    const row = [
      data.submittedAt || new Date().toISOString(),
      data.name || '',
      data.mobile || '',
      data.email || '',
      data.source || 'Website'
    ];

    sheet.appendRow(row);
    return ContentService.createTextOutput(JSON.stringify({ result: 'success' }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (error) {
    return ContentService.createTextOutput(JSON.stringify({ result: 'error', error: error.toString() }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}

function doGet(e) {
  return ContentService.createTextOutput('Brivia Club Form Endpoint');
}
```

3. Click the **Save** button (💾) and name the project "Brivia Form Handler"

## Step 3: Deploy as Web App
1. Click the **Deploy** button (▶️) > **New deployment**
2. Click the gear icon ⚙️ next to "Select type" > **Web app**
3. Fill in:
   - **Description**: `Form endpoint for app requests`
   - **Execute as**: `Me` (your email)
   - **Who has access**: `Anyone` (important!)
4. Click **Deploy**
5. Copy the **Web app URL** (looks like: `https://script.google.com/macros/s/AKfycbx.../exec`)

## Step 4: Update the Website
1. Open `the-brivia-club-3.html`
2. Find this line (around line 1728):
   ```javascript
   const GOOGLE_SCRIPT_ENDPOINT = 'YOUR_GOOGLE_SCRIPT_WEBAPP_URL_HERE';
   ```
3. Replace `YOUR_GOOGLE_SCRIPT_WEBAPP_URL_HERE` with your actual Web app URL
4. Save the file

## Step 5: Test
1. Open the website in a browser
2. Click any "Download the App" button
3. Fill out the form and submit
4. Check your Google Sheet - the data should appear as a new row

## Troubleshooting
- If data doesn't appear, check the browser console (F12) for errors
- Make sure the Apps Script is deployed with "Anyone" access
- The first submission might require authorization - check your email for a Google authorization request
- If you see "Authorization is required" in the sheet, run `doPost` manually from Apps Script once to authorize

## Alternative: Quick Form Options
If you don't want to use Google Apps Script, you can also use:
- **Formspree**: https://formspree.io/ (free tier: 50 submissions/month)
- **Netlify Forms**: If hosting on Netlify, just add `netlify` attribute to the form
- **Google Forms**: Create a Google Form and embed its iframe in the modal

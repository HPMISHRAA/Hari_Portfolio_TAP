# Gmail Integration Guide for Portfolio Contact Form

To make your contact form send submissions directly to your Gmail, you have two primary options. Choose the one that best fits your needs:

---

## ─── Option 1: Web3Forms or Formspree (Easiest / Setup in 2 Mins) ───
These are third-party form-to-email services. They provide a backend endpoint so you don't have to write server-side code.

### Using Web3Forms (Recommended: 100% Free & Unlimited submissions)
1. Go to [Web3Forms](https://web3forms.com/) and enter your Gmail address to receive an Access Key.
2. Open your Gmail inbox and copy the access key sent to you.
3. Update your `index.html` form structure to include your access key.
   - Since Web3Forms uses a `access_key` field, add this hidden input inside your `<form>` tag:
     ```html
     <input type="hidden" name="access_key" value="YOUR_ACCESS_KEY_HERE">
     ```
   - Update the form `action` and `handleSubmit` javascript:
     - Form Action: Change `https://formspree.io/f/xqeynbll` to `https://api.web3forms.com/submit`.

### Using Formspree (Free up to 50 submissions/month)
1. Go to [Formspree](https://formspree.io/) and sign up with your Gmail.
2. Create a new form (e.g. named "Portfolio Contact").
3. Copy the Form ID (looks like `xqeynbll` or similar).
4. Update the `action` attribute of your form in `index.html` (around Line 543):
   ```html
   <form class="contact-form" id="cf" action="https://formspree.io/f/YOUR_FORM_ID" method="POST" onsubmit="handleSubmit(event)">
   ```

---

## ─── Option 2: Google Apps Script (100% Free, Custom & Unlimited) ───
This method uses a free micro-server hosted directly on your Google Drive. It handles form submissions and emails them directly using your personal Gmail account.

### Step 1: Create the Google Apps Script
1. Go to [Google Apps Script Dashboard](https://script.google.com/).
2. Click **New Project** and rename it to `Portfolio Mailer`.
3. Delete any default code in `Code.gs` and paste the following script:
   ```javascript
   function doPost(e) {
     try {
       // Parse the incoming JSON payload
       var data = JSON.parse(e.postData.contents);
       
       var name = data.name || "No Name Provided";
       var email = data.email || "No Email Provided";
       var subject = data.subject || "No Subject Provided";
       var message = data.message || "No Message Provided";
       
       // Configure the email details
       var myEmail = Session.getActiveUser().getEmail(); // Sends to your own Gmail address
       var emailSubject = "Portfolio Contact: " + subject;
       var emailBody = "You received a new message from your portfolio site:\n\n" +
                       "Name: " + name + "\n" +
                       "Email: " + email + "\n" +
                       "Subject: " + subject + "\n\n" +
                       "Message:\n" + message;
                       
       // Send the email
       MailApp.sendEmail({
         to: myEmail,
         subject: emailSubject,
         body: emailBody,
         replyTo: email
       });
       
       // Return successful response
       return ContentService.createTextOutput(JSON.stringify({ "result": "success" }))
         .setMimeType(ContentService.MimeType.JSON);
         
     } catch (error) {
       // Return failure response
       return ContentService.createTextOutput(JSON.stringify({ "result": "error", "error": error.toString() }))
         .setMimeType(ContentService.MimeType.JSON);
     }
   }
   ```

### Step 2: Deploy the Script as a Web App
1. At the top right of the editor, click **Deploy** > **New deployment**.
2. Click the gear icon next to "Select type" and select **Web app**.
3. Configure the settings:
   - **Description**: `Portfolio Contact Endpoint`
   - **Execute as**: `Me (your-email@gmail.com)`
   - **Who has access**: `Anyone` (Crucial so your portfolio website can submit to it).
4. Click **Deploy**.
5. Google will ask you to **Authorize Access**. Click *Authorize Access*, choose your Google account, click *Advanced* (at the bottom), and then click *Go to Portfolio Mailer (unsafe)*. Grant the permissions.
6. Copy the **Web App URL** provided under "URL" (it starts with `https://script.google.com/macros/s/...`).

### Step 3: Link it to your Website
1. Open your `index.html` file.
2. Locate the `<form>` tag around line 543 and replace the `action` attribute with your Web App URL:
   ```html
   <form class="contact-form" id="cf" action="YOUR_GOOGLE_WEB_APP_URL_HERE" method="POST" onsubmit="handleSubmit(event)">
   ```

---

## How to Test the Integration
1. Refresh your local portfolio page in the browser (e.g. `http://localhost:3030`).
2. Fill out the contact form with a test message and click **Send Message**.
3. Check your Gmail inbox. You should receive a formatted email containing the details immediately.

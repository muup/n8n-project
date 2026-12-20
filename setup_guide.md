# Non-Technical Guide: SHA/NHIF Claims Pre-Check System

Welcome! This guide will help you set up and run the automated **SHA/NHIF Claims Pre-Check** system on your machine. Don't worry if you've never touched code or run a terminal before—we will walk through every step together!

---

## What is this system?

In Kenyan hospitals, billing staff often manually check claim forms against rules to avoid rejections (e.g., patient caps, missing referral letter codes, or missing pre-authorizations). 
This project automates that check:
1. You fill out a claim form in a web browser.
2. The form sends details to **n8n** (your automation server running on your computer).
3. **n8n** runs basic checks, and then sends the details to **Gemini AI** along with a reference list of SHA benefits rules.
4. **Gemini** returns a structured assessment (Approved or Flagged + Rejection Reason + suggested Actionable Fix).
5. If flagged, the system simulates sending an SMS notification to the billing officer to fix the details before submitting.
6. The audit status is logged into a database (a Mock Google Sheet).

---

## Step 1: Start your n8n Automation Server

We have installed n8n directly in the project folder on your Desktop (`c:\Users\user\Desktop\n8n project`). 

To start it:
1. Open the **Command Prompt** or **PowerShell** on your computer.
2. Change directory to your folder:
   ```cmd
   cd "C:\Users\user\Desktop\n8n project"
   ```
3. Run this command to start the server:
   ```cmd
   npx n8n start
   ```
4. Keep this terminal window open. In a few seconds, you will see a message saying:
   `n8n ready. Opened in browser: http://localhost:5678`
5. Open your web browser (Chrome, Edge, etc.) and go to: **`http://localhost:5678`**
6. If this is your first time starting n8n, it will ask you to create an account. Choose any email and password (this is completely private and runs only on your computer).

---

## Step 2: Import the Pre-Built Workflow

We have generated a pre-configured workflow file called `sha_claims_workflow.json` inside your project folder. You do not need to configure any nodes manually!

1. In the n8n editor interface, click the **three dots** in the top-right corner of the screen.
2. Select **Import from File**.
3. Select the file: `C:\Users\user\Desktop\n8n project\sha_claims_workflow.json`
4. The workflow layout will instantly appear on your screen!
5. Click the green **Save** button in the top right.

---

## Step 3: Get a Free Gemini API Key

To let the AI audit claims against the rules, we need a free API Key from Google AI Studio.

1. Go to: **[Google AI Studio API Keys](https://aistudio.google.com/app/apikey)** (log in with your standard Google account).
2. Click **Create API Key**.
3. Copy the long string of letters and numbers (this is your private key).
4. **Where to paste it:**
   - In the n8n canvas, double-click the node labeled **Gemini Auditor** (this is an HTTP Request node).
   - In the **URL** box, you will see `...generateContent?key=YOUR_API_KEY_HERE`.
   - Delete `YOUR_API_KEY_HERE` and paste your key there instead.
   - Click the back arrow in n8n to close the node.
   - Save the workflow again.

---

## Step 4: Link your Frontend Form to n8n

Now we need to let n8n receive claims from the web browser dashboard form.

1. Double-click the first node in your workflow called **Webhook Trigger**.
2. Make sure the HTTP Method is set to `POST` and Path is `sha-precheck`.
3. In the Webhook settings, copy the **Test URL** or **Production URL** (usually `http://localhost:5678/webhook/sha-precheck` or `http://localhost:5678/webhook-test/sha-precheck`).
4. Click **Listen for Test Event** on the webhook node.
5. Open the folder `C:\Users\user\Desktop\sha sha` and double-click `index.html` to open your beautiful claims dashboard.
6. Submit a test claim from the browser form. You will see the webhook node light up in green as it receives the details!

---

## Step 5: Test the Demo Presets

We have set up 5 common healthcare billing scenarios in the browser form's **Demo Presets** modal. Open the form, click **Load Demo Presets**, select a case, and hit **Run Pre-Check**:

1.  **Malaria Outpatient (Approve Case)**
    *   *Claim:* Outpatient consult + Malaria test at Level 2 dispensary. Cost: KES 1,200.
    *   *Result:* Approved. In compliance with the OUT-02 rule (under KES 2,000 cap).
2.  **Outpatient Referral Mismatch (Flag Case)**
    *   *Claim:* Outpatient consult at Level 4 Hospital. Cost: KES 1,800. No referral code.
    *   *Result:* FLAGGED. Fails Rule OUT-01: high-level facility visits require a referral letter code starting with `REF-`.
    *   *Suggested Fix:* Attach a valid referral letter ID from a Level 2 or 3 clinic.
3.  **Haemodialysis Over Frequency Cap (Flag Case)**
    *   *Claim:* Patient's 3rd dialysis session this week at Level 4 Hospital. Cost: KES 9,500.
    *   *Result:* FLAGGED. Fails Rule REN-01: SHA caps dialysis at 2 sessions per week.
    *   *Suggested Fix:* Submit a clinical variance waiver for emergency dialysis to the medical board.
4.  **Specialist Consult Missing Pre-Auth (Flag Case)**
    *   *Claim:* Specialist consultation at Level 5 Hospital. Cost: KES 4,000. No Pre-Auth code.
    *   *Result:* FLAGGED. Fails Rule SPEC-01: Specialist consultation requires a pre-auth code starting with `AUTH-`.
    *   *Suggested Fix:* Request pre-auth on the SHA Portal and obtain an approved code.
5.  **Normal Delivery Care (Approve Case)**
    *   *Claim:* Normal delivery at Level 3 facility. Cost: KES 9,000.
    *   *Result:* Approved. Under the maternity package cap for Level 3 facilities.

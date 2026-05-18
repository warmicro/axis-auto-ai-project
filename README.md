# 🎯 Vapi Cold Calling Automation — Full Spoon-Fed Tutorial (2025)

> **You will end up with:** A Google Sheet where you fill in 5 columns (business name, industry, owner, phone, pain points), click **one button** in n8n, and your Vapi agent automatically calls every lead. As each call happens, the AI itself writes back the **status, call notes, meeting time, and date** into the sheet.
>
> **Total cost: $0** (Vapi gives you free credits, n8n is self-hosted free on Railway's $5 free trial credit which lasts for months at this volume, Google Sheets is free.)

---

## 📦 Stack (locked in for you)

| Layer | Tool | Why |
|---|---|---|
| Voice agent | **Vapi** | You already built this |
| Lead database | **Google Sheets** | Free API, dead simple |
| Automation glue | **n8n (self-hosted on Railway)** | 100% free, unlimited calls, no monthly limits |
| Trigger | **Manual button** ("Execute Workflow" in n8n) | You control when batches start |
| Calendar | **Sheet column only** (no real calendar) | Simplest — AI logs the agreed time, you add to your calendar yourself |

---

## 🗺️ The Big Picture (read this once, it'll save you confusion)

```
┌──────────────────┐
│ 1. Google Sheet  │  ← You fill rows here
│  (your leads)    │
└────────┬─────────┘
         │
         │  You click "Execute Workflow" in n8n
         ▼
┌──────────────────┐
│ 2. n8n Workflow  │  ← Reads pending leads → loops one by one
│  "Start Caller"  │
└────────┬─────────┘
         │
         │  HTTP POST to api.vapi.ai/call
         │  (sends phone number + variables: owner_name, business_name, etc.)
         ▼
┌──────────────────┐
│ 3. Vapi          │  ← Makes the actual phone call
│  (your agent)    │     Uses {{owner_name}} etc. in the script
└────────┬─────────┘
         │
         │  During the call, the AI agent calls its tools:
         │   - update_call_status  (writes status + notes)
         │   - book_meeting        (writes meeting date/time)
         │   - end_call_tool       (hangs up)
         │
         │  Each tool sends a webhook to n8n
         ▼
┌──────────────────┐
│ 4. n8n Webhook   │  ← Receives the tool call from Vapi
│  Workflows (x2)  │     Updates the correct row in Google Sheet
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ ✅ Sheet updated │
└──────────────────┘
```

So you'll end up building **3 separate n8n workflows**:

1. **`Start Caller`** — reads the sheet, triggers Vapi calls (manual button)
2. **`Webhook: update_call_status`** — receives status + notes from Vapi, writes to sheet
3. **`Webhook: book_meeting`** — receives meeting time from Vapi, writes to sheet

(`end_call_tool` is built into Vapi natively — it just hangs up. No webhook needed unless you want to log the hangup reason, which we do via `update_call_status` anyway.)

---

# 📋 PART 1 — Set Up Your Google Sheet

### Step 1.1 — Create the sheet
1. Go to https://sheets.google.com → **Blank spreadsheet**
2. Rename it: **`Cold Call Leads`**
3. Rename the tab at the bottom (default "Sheet1") to **`Leads`** (right-click tab → Rename). This matters — n8n will look for this exact name.

### Step 1.2 — Add the exact column headers (Row 1)
Copy this **exactly** into row 1 (one per cell, A1 through J1):

| A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|
| `business_name` | `industry` | `owner_name` | `phone_number` | `pain_points` | `status` | `call_notes` | `meeting_booked` | `date` | `call_id` |

⚠️ **Critical rules:**
- Use **lowercase with underscores** exactly as shown. n8n is case-sensitive.
- Don't add spaces. `business_name` not `Business Name`.
- Column **J (`call_id`)** is new — it stores the Vapi call ID so the AI tools can find the right row to update. **Don't skip it.**

### Step 1.3 — Add a test row (row 2)
Fill in only A–E for testing. Use **YOUR OWN phone number** for the first test so you receive the call.

| business_name | industry | owner_name | phone_number | pain_points |
|---|---|---|---|---|
| Acme Plumbing | Plumbing | John Smith | +14155551234 | losing leads to voicemail, no after-hours coverage |

⚠️ Phone number **must** be in E.164 format: `+` then country code then number, no spaces or dashes. `+14155551234` ✅, `(415) 555-1234` ❌.

Leave columns F–J **empty** — the AI will fill them.

---

# 🚂 PART 2 — Deploy n8n FREE on Railway (5 minutes)

Railway gives every new account a **$5 free trial credit** that doesn't expire until used. n8n at this scale uses about $0.10–$0.30/month of compute, so the $5 lasts you many months. After the trial expires, you'd pay ~$5/month — but for testing, it's effectively free.

> **Why not n8n Cloud?** Their free tier is gone (2025). Self-hosting on Railway is the cheapest legit way.

### Step 2.1 — Sign up
1. Go to https://railway.com
2. Click **Login** → sign in with GitHub (create a free GitHub account if you don't have one — takes 30 seconds at github.com)

### Step 2.2 — Deploy n8n with one click
1. Open this template: https://railway.com/template/n8n
2. Click **Deploy Now**
3. Authorize Railway to use GitHub when prompted
4. Click **Deploy** again to confirm
5. Wait ~2 minutes. You'll see services spinning up (n8n, Postgres). Watch them turn green.

### Step 2.3 — Get your public URL
1. In Railway, click the **n8n** service (the box with the n8n logo)
2. Go to the **Settings** tab
3. Scroll to **Networking** → click **Generate Domain**
4. Railway gives you a URL like: `https://n8n-production-abcd.up.railway.app`
5. **Copy this URL.** Save it somewhere. This is your n8n instance.

### Step 2.4 — First login
1. Open your URL in a browser
2. n8n asks you to create an **owner account** — fill email/password (remember these!)
3. Skip the survey screens
4. Accept the free community license key (sent to your email — paste it under Settings → Usage and plan later)
5. You're now in the n8n dashboard ✅

---

# 🔑 PART 3 — Connect Google Sheets to n8n

### Step 3.1 — Create Google credentials in n8n
1. In n8n, top-left click **Credentials** (key icon in sidebar)
2. Click **Add Credential** → search **`Google Sheets OAuth2 API`** → select it
3. n8n shows a screen with **OAuth Redirect URL** at the top — copy it. It looks like: `https://n8n-production-abcd.up.railway.app/rest/oauth2-credential/callback`

### Step 3.2 — Create a Google Cloud OAuth app (one-time, ~5 min)
This is the annoying part but you only do it once.

1. Go to https://console.cloud.google.com
2. Top bar → click the project dropdown → **New Project** → name it `n8n-vapi` → **Create**
3. Make sure the new project is selected (top bar)
4. Left menu → **APIs & Services** → **Library**
5. Search **`Google Sheets API`** → click it → **Enable**
6. Search **`Google Drive API`** → click it → **Enable** (n8n needs this to list your sheets)
7. Left menu → **APIs & Services** → **OAuth consent screen**
   - User Type: **External** → Create
   - App name: `n8n` | User support email: your email | Developer email: your email → **Save and Continue**
   - Scopes screen → **Save and Continue** (skip)
   - Test users → click **+ Add Users** → add your own Gmail → **Save and Continue**
   - Back to dashboard
8. Left menu → **APIs & Services** → **Credentials**
9. Click **+ Create Credentials** → **OAuth client ID**
   - Application type: **Web application**
   - Name: `n8n`
   - **Authorized redirect URIs** → click **+ Add URI** → paste the **OAuth Redirect URL** you copied from n8n in step 3.1
   - **Create**
10. A popup shows your **Client ID** and **Client Secret** — copy both

### Step 3.3 — Finish n8n credential
1. Back in n8n's credential screen
2. Paste the **Client ID** and **Client Secret**
3. Click **Sign in with Google** → pick your Google account → "Continue" through the "unverified app" warning (it's your own app) → **Allow**
4. You'll see ✅ **Account connected**
5. Name the credential `Google Sheets - Cold Calls` → **Save**

Done. n8n can now read/write your Google Sheets.

---

# 📞 PART 4 — Get Your Vapi API Credentials

You'll need 3 things from Vapi:

### Step 4.1 — Your Vapi API Key
1. Log in to https://dashboard.vapi.ai
2. Bottom-left → click your **org name** → **Vapi API Keys** (or go to **Settings → API Keys**)
3. Copy your **Private Key** (starts with something like `xxxxxxxx-xxxx-...`)
4. Save it in a notepad labeled `VAPI_API_KEY`

### Step 4.2 — Your Assistant ID
1. Vapi dashboard → **Assistants** → click your cold-calling assistant
2. Top of the page, under the assistant name, you'll see the ID. Click the copy icon.
3. Save as `ASSISTANT_ID`

### Step 4.3 — Your Phone Number ID
1. Vapi dashboard → **Phone Numbers** → click your number
2. Copy the **Phone Number ID** (NOT the actual phone number — the ID is a UUID)
3. Save as `PHONE_NUMBER_ID`

---

# 🛠️ PART 5 — Fix Your Vapi Tools (Critical!)

Your existing tools probably point to nothing useful. We need to repoint them to n8n webhooks. We'll create the webhook URLs in n8n first, then paste them into Vapi.

### Step 5.1 — Build the two webhook workflows in n8n FIRST

We need to create the n8n webhooks before we can give their URLs to Vapi.

#### 5.1.A — Workflow: `Webhook: update_call_status`

1. In n8n, top-right click **+ Create Workflow**
2. Rename it (top of screen) to: `Webhook: update_call_status`
3. Click the **+** in the canvas → search **`Webhook`** → add the **Webhook** node
4. In the Webhook node settings:
   - **HTTP Method:** `POST`
   - **Path:** `update-call-status`
   - **Respond:** `Using 'Respond to Webhook' Node`
   - Click **Listen for test event** later — for now just save
5. Below the node, you'll see **Test URL** and **Production URL**. Copy the **Production URL** — looks like:
   `https://n8n-production-abcd.up.railway.app/webhook/update-call-status`
   Save it as `URL_UPDATE_STATUS`.

6. Add a **Code** node (search "Code") connected after the Webhook node. We need this to extract the data from Vapi's nested payload format.
   - **Mode:** Run Once for All Items
   - **Language:** JavaScript
   - **Code:** paste this:

```javascript
// Vapi sends tool calls in a nested format. Extract what we need.
const body = $input.first().json.body || $input.first().json;
const toolCall = body.message?.toolCallList?.[0] || body.message?.toolCalls?.[0];
const args = toolCall?.arguments || toolCall?.function?.arguments || {};
const callId = body.message?.call?.id || 'unknown';

return [{
  json: {
    call_id: callId,
    status: args.status || '',
    call_notes: args.call_notes || args.notes || '',
    tool_call_id: toolCall?.id || ''
  }
}];
```

7. Add a **Google Sheets** node after the Code node:
   - **Credential:** select `Google Sheets - Cold Calls`
   - **Resource:** `Sheet Within Document`
   - **Operation:** `Update`
   - **Document:** click the dropdown → pick `Cold Call Leads`
   - **Sheet:** pick `Leads`
   - **Mapping Column Mode:** `Map Each Column Manually`
   - **Column to match on:** `call_id`
   - **Value of Column to Match On:** click the gear → drag `call_id` from the left panel, OR type `={{ $json.call_id }}`
   - **Values to Send:**
     - `status` → `={{ $json.status }}`
     - `call_notes` → `={{ $json.call_notes }}`
     - `date` → `={{ $now.format('yyyy-MM-dd') }}`

8. Add a **Respond to Webhook** node at the end:
   - **Respond With:** `JSON`
   - **Response Body:**
   ```json
   {
     "results": [
       {
         "toolCallId": "{{ $('Code').item.json.tool_call_id }}",
         "result": "Status updated successfully"
       }
     ]
   }
   ```
   ⚠️ Vapi **requires** this exact response shape with `toolCallId` and `result`, otherwise it thinks the tool failed.

9. Top right → **Save** → toggle **Active** to ON (the switch at the very top right). The webhook is now live at the Production URL.

#### 5.1.B — Workflow: `Webhook: book_meeting`

Repeat the same pattern:

1. Create new workflow: `Webhook: book_meeting`
2. **Webhook** node:
   - Method: `POST`
   - Path: `book-meeting`
   - Respond: `Using 'Respond to Webhook' Node`
3. Copy the Production URL → save as `URL_BOOK_MEETING`
4. **Code** node:

```javascript
const body = $input.first().json.body || $input.first().json;
const toolCall = body.message?.toolCallList?.[0] || body.message?.toolCalls?.[0];
const args = toolCall?.arguments || toolCall?.function?.arguments || {};
const callId = body.message?.call?.id || 'unknown';

return [{
  json: {
    call_id: callId,
    meeting_booked: args.meeting_time || args.time || args.datetime || '',
    tool_call_id: toolCall?.id || ''
  }
}];
```

5. **Google Sheets** node:
   - Same credential, document, sheet
   - Operation: **Update**
   - Match column: `call_id` → `={{ $json.call_id }}`
   - Values to send:
     - `meeting_booked` → `={{ $json.meeting_booked }}`
     - `status` → `success`

6. **Respond to Webhook** node:
```json
{
  "results": [
    {
      "toolCallId": "{{ $('Code').item.json.tool_call_id }}",
      "result": "Meeting booked successfully"
    }
  ]
}
```

7. **Save** → toggle **Active** ON.

### Step 5.2 — Update your Vapi tools to point at these webhooks

1. In Vapi dashboard → **Tools** → click your **`update_call_status`** tool
2. **Server URL** field → paste `URL_UPDATE_STATUS` (the n8n webhook URL)
3. **Function Parameters** — make sure these exist:

```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": ["failed", "busy", "voicemail", "success", "rejected"],
      "description": "The outcome of the call"
    },
    "call_notes": {
      "type": "string",
      "description": "Brief summary of what happened on the call, key objections, prospect's response"
    }
  },
  "required": ["status", "call_notes"]
}
```

4. **Save**

5. Now click your **`book_meeting`** tool
6. **Server URL** → paste `URL_BOOK_MEETING`
7. **Function Parameters:**

```json
{
  "type": "object",
  "properties": {
    "meeting_time": {
      "type": "string",
      "description": "The agreed meeting date and time in ISO 8601 format, e.g. 2025-04-15T14:30:00"
    }
  },
  "required": ["meeting_time"]
}
```

8. **Save**

9. **`end_call_tool`** — this is Vapi's built-in `endCall` tool, no server URL needed. Just make sure it's attached to your assistant. Done.

### Step 5.3 — Make sure all 3 tools are attached to your assistant

1. Vapi → **Assistants** → your assistant → **Tools** tab
2. Confirm all 3 tools (`end_call_tool`, `update_call_status`, `book_meeting`) are toggled ON / selected
3. **Publish** the assistant if there's a publish button

### Step 5.4 — Confirm your assistant uses the variables

In your assistant's **System Prompt** / **First Message**, your variables should be referenced like this:

```
Hi, this is Alex calling for {{owner_name}} from {{business_name}}. 
I noticed {{business_name}} is in the {{industry}} industry, and I work with 
companies like yours that struggle with {{pain_points}}...
```

Variables use **double curly braces**: `{{owner_name}}`. They're case-sensitive and must match exactly what we pass from n8n in Part 6.

---

# 🚀 PART 6 — Build the Main Caller Workflow (the "button")

This is the workflow you click to start a calling batch.

### Step 6.1 — Create the workflow
1. n8n → **+ Create Workflow** → name it `Start Caller`

### Step 6.2 — Add the trigger
1. Click **+** → search **`Manual Trigger`** → add **When clicking 'Execute workflow'**
   - This is your "button". When you click Execute, this fires.

### Step 6.3 — Read the Google Sheet
1. Add a **Google Sheets** node after the trigger
   - Credential: `Google Sheets - Cold Calls`
   - Resource: `Sheet Within Document`
   - Operation: **Get Row(s) in Sheet**
   - Document: `Cold Call Leads`
   - Sheet: `Leads`
   - **Filters:** click **Add Filter**
     - Column: `status`
     - Value: leave **empty** (this means "rows where status hasn't been set yet")
   - **Combine Filters:** AND

   This returns only leads that haven't been called yet.

### Step 6.4 — Loop through each lead
1. Add a **Loop Over Items** node (also called "SplitInBatches")
   - Batch Size: `1`
   
   This makes Vapi fire calls one at a time so you don't burn through credits hitting voicemail on 50 numbers at once.

### Step 6.5 — Trigger the Vapi call (HTTP Request node)
1. After the loop, add an **HTTP Request** node
2. Configure:
   - **Method:** `POST`
   - **URL:** `https://api.vapi.ai/call`
   - **Authentication:** `Generic Credential Type` → `Header Auth`
     - Click **Create New Credential**
     - Name: `Authorization`
     - Value: `Bearer YOUR_VAPI_API_KEY` (literally the word "Bearer", a space, then your key from Step 4.1)
     - Save credential as `Vapi Auth`
   - **Send Headers:** ON
     - Add header: Name `Content-Type`, Value `application/json`
   - **Send Body:** ON
   - **Body Content Type:** `JSON`
   - **Specify Body:** `Using JSON`
   - **JSON:** paste this exactly:

```json
{
  "assistantId": "YOUR_ASSISTANT_ID",
  "phoneNumberId": "YOUR_PHONE_NUMBER_ID",
  "customer": {
    "number": "{{ $json.phone_number }}",
    "name": "{{ $json.owner_name }}"
  },
  "assistantOverrides": {
    "variableValues": {
      "owner_name": "{{ $json.owner_name }}",
      "business_name": "{{ $json.business_name }}",
      "industry": "{{ $json.industry }}",
      "pain_points": "{{ $json.pain_points }}"
    }
  }
}
```

⚠️ **Replace** `YOUR_ASSISTANT_ID` and `YOUR_PHONE_NUMBER_ID` with the actual IDs from Part 4. Do **not** wrap them in `{{ }}` — they are static.

### Step 6.6 — Write the Vapi call ID back to the sheet
This is the magic that lets Vapi's tools find the right row later.

1. Add a **Google Sheets** node after the HTTP Request
   - Credential: `Google Sheets - Cold Calls`
   - Operation: **Update**
   - Document: `Cold Call Leads`, Sheet: `Leads`
   - **Column to match on:** `phone_number`
   - **Value:** `={{ $('Loop Over Items').item.json.phone_number }}`
   - Values to send:
     - `call_id` → `={{ $json.id }}` (this is the Vapi call ID returned from the API)
     - `status` → `dialing` (so we don't call this row again if we re-run the workflow)

### Step 6.7 — Add a wait so we don't hammer Vapi
1. Add a **Wait** node
   - Time: `30` seconds
   
   Cold calls average 30–60 sec; this gives breathing room. Increase to 90s if you're calling many numbers.

### Step 6.8 — Loop back
1. Connect the **Wait** node back into the **Loop Over Items** node (the second input "loop"). This sends it back to fetch the next lead.

### Step 6.9 — Save & test
1. **Save** the workflow
2. Make sure your test row in the sheet has YOUR phone number
3. Click **Execute Workflow**
4. Your phone should ring within ~10 seconds 📞

---

# ✅ PART 7 — End-to-End Test Checklist

Before doing anything else, run this exact test:

### Test 1 — Variables work
- [ ] Click **Execute Workflow** in `Start Caller`
- [ ] Phone rings
- [ ] AI greets you with **your name** and **your business name** (proves variables passed correctly)

If it says "Hi {{owner_name}}" literally — your variable names don't match between the sheet, the n8n JSON body, and the Vapi prompt. Fix the spelling.

### Test 2 — Status writes back
- [ ] During the call, say "I'm not interested, please don't call me again, goodbye"
- [ ] Hang up
- [ ] Within 10 seconds, your sheet row should show:
  - `status` = `rejected`
  - `call_notes` = some AI-written summary
  - `date` = today's date

If nothing updates: open the `Webhook: update_call_status` workflow → **Executions** tab (left sidebar). You'll see what arrived. Most common issue: tool not attached to assistant, or server URL wrong.

### Test 3 — Meeting booking works
- [ ] Re-add a fresh test row, execute workflow again
- [ ] When AI offers a meeting, say "Yes, Tuesday at 2pm next week sounds great"
- [ ] After call ends, sheet should show:
  - `meeting_booked` filled with a date/time
  - `status` = `success`

---

# 🔥 PART 8 — Going Live (Real Lead Batches)

Once tests pass:

1. **Add real leads** to the sheet — fill columns A–E only. Leave F–J empty.
2. Open `Start Caller` workflow → **Execute Workflow**
3. Watch the Executions tab to see calls firing

### Recommended limits (free tier safety)
- **Vapi free credits:** ~$10 worth = roughly 60–100 minutes of calls. Cold calls average 30–90 sec each.
- **Don't run more than 50 leads per batch** until you've added a payment method to Vapi
- **Increase the Wait node to 60s** if calls keep overlapping

### Re-running safely
The `Start Caller` workflow only picks up rows where `status` is empty. Already-called rows won't get called again. To re-call a row, just clear its `status` cell.

---

# 🐛 PART 9 — Troubleshooting (the stuff that WILL go wrong)

### "The phone never rings"
Look at the HTTP Request node's output in n8n. If you see a red error:
- **401 Unauthorized** → Vapi API key is wrong. Re-check Part 4.1. Make sure it's `Bearer ` then key (with a space).
- **400 Bad Request** with "phone number invalid" → not in E.164 format. Fix the sheet cell.
- **400 Bad Request** with "assistant not found" → wrong `assistantId`.

### "Sheet doesn't update after the call"
- Open the webhook workflow → **Executions** tab → click the latest execution → see what data Vapi sent
- If executions list is empty: your tool's Server URL in Vapi is wrong. Re-paste it.
- If execution exists but Sheet step failed: the `call_id` doesn't match anything in the sheet. Confirm Step 6.6 ran successfully (the workflow that writes call_id to the sheet right after triggering the call).

### "AI says 'undefined' or '{{owner_name}}' literally on the call"
- Variable name mismatch. The variable name in your Vapi prompt **must** match exactly what's in the `variableValues` JSON (case-sensitive). 
- Don't put spaces inside the curly braces: `{{owner_name}}` ✅ not `{{ owner_name }}` ❌

### "Tool call returns 'tool failed' on the Vapi call logs"
- Your `Respond to Webhook` node JSON is wrong. Vapi requires this **exact** shape:
```json
{ "results": [{ "toolCallId": "...", "result": "..." }] }
```
- Check that `toolCallId` (capital I, capital d) matches what Vapi sent.

### "Railway says my n8n is sleeping"
- Free trial Railway services don't sleep. If you exceed $5 credit, add a card — n8n at this volume costs <$5/month so it's near-free.

### "Where do I see the actual call recording / transcript?"
- Vapi dashboard → **Calls** → click any call → full audio + transcript + tool call logs. This is your debugging gold mine.

---

# 🎁 PART 10 — Bonus Improvements (when you're ready)

These are optional upgrades:

1. **Auto-trigger on new row:** Replace the Manual Trigger with a **Google Sheets Trigger** node set to "Row Added" → polls every minute. Add a lead → it gets called.

2. **End-of-day summary:** Add a Schedule Trigger → Read sheet → Filter rows where `date = today` → Send yourself a summary email/Slack with stats (calls made, meetings booked, conversion %).

3. **Voicemail detection logging:** In your `update_call_status` tool's prompt, instruct the AI to call it with `status: "voicemail"` *before* using `end_call_tool` when it hears voicemail. Then Slack-notify you so you can manually call back.

4. **Retry logic for "busy" / "failed":** Add a second workflow that runs nightly: filters rows where `status IN ('busy', 'failed')` → clears the status → next day's run will retry them.

---

# 📂 File Index

In this workspace folder you'll find:

- `README.md` — this tutorial
- `n8n-workflow-start-caller.json` — importable n8n workflow for Part 6
- `n8n-workflow-update-call-status.json` — importable webhook workflow for Part 5.1.A
- `n8n-workflow-book-meeting.json` — importable webhook workflow for Part 5.1.B
- `vapi-tool-update-call-status.json` — Vapi tool config (paste into Vapi if creating from API)
- `vapi-tool-book-meeting.json` — Vapi tool config

**To import an n8n workflow:** In n8n, top-right "..." menu → **Import from File** → pick the JSON. Then update credentials and IDs.

---

## You're done 🎉

If you followed every step, you now have a working closed-loop AI cold caller that:
1. Reads leads from your sheet
2. Calls them with personalized scripts
3. Writes back the outcome, notes, and meeting time — automatically.

Run a small batch (5 leads) first. Iterate on the Vapi prompt as you listen to the recordings. Scale up.

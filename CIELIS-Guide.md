# CIELIS: Step-by-Step Guide

**C**onnected **I**ntelligence for **E**mail, **L**inks \& **I**dentity **S**ecurity

CIELIS tells you, in plain language, whether a website, link or email is safe. It gives a **1 to 5 star rating** straight away, then sharpens it with live scans.

It has two parts:

* **The extension** lives in your browser (the part you see).
* **The checker** is a small program that runs on your computer and does the live scans.

Follow the parts in order. Parts 1 to 4 take about 10 minutes, one time only.

\---

## Part 1. What you need

* \[ ] A browser: Chrome, Edge, Opera, Brave, Firefox or Safari
* \[ ] **Python 3.9 or newer.** Check by opening a terminal (see the box below) and typing `python --version` (Windows) or `python3 --version` (Mac). If you get an error, download Python from python.org and install it. On Windows, tick **"Add Python to PATH"** during install.
* \[ ] The file **CIELIS.zip**

> \*\*How to open a terminal.\*\*
> Windows: press the Windows key, type `PowerShell`, press Enter.
> Mac: press Cmd + Space, type `Terminal`, press Enter.

\---

## Part 2. Unzip CIELIS

1. Right-click **CIELIS.zip** and choose **Extract All** (Windows) or double-click it (Mac).
2. Move the new **CIELIS** folder somewhere permanent, such as Documents. The browser reads the extension from this folder, so don't delete or move it later.

You should see these folders inside: `extension`, `backend`, `data`, `tests`, `tools`.

\---

## Part 3. Start the checker (the live scanner)

**Step 1.** In your terminal, go into the backend folder. Replace the path with where you put CIELIS.

* Windows: `cd $HOME\\Documents\\CIELIS\\backend`
* Mac: `cd \~/Documents/CIELIS/backend`

**Step 2.** Create a private workspace for it (one time only).

* Windows: `py -m venv .venv`
* Mac: `python3 -m venv .venv`

**Step 3.** Switch it on.

* Windows: `.venv\\Scripts\\activate`
* Mac: `source .venv/bin/activate`

  You will see `(.venv)` at the start of the line. On Windows, if PowerShell refuses, run `Set-ExecutionPolicy -Scope Process Bypass` and repeat this step.

**Step 4.** Install what it needs (one time only): `pip install -r requirements.txt`

**Step 5.** Start it: `python app.py`

**Step 6.** Check it works. Open this address in your browser: **http://127.0.0.1:8787/health**
You should see a short message containing `"ok": true`.

> \*\*Keep this terminal window open\*\* while you browse. Closing it stops the live scans (the extension still gives basic ratings without it). To stop it on purpose, press \*\*Ctrl + C\*\*.
>
> \*\*Next time\*\*, you only need Steps 1, 3 and 5.

\---

## Part 4. Add free keys for malware scanning (recommended)

Without keys, CIELIS still checks website age, security certificates, mail setup and a live phishing list. Free keys add three more scanning engines. Each takes a few minutes to get:

|Service|Where to get a free key|Name to use|
|-|-|-|
|VirusTotal|Create a free account at virustotal.com, then open your profile to find your API key|`VT\_API\_KEY`|
|Google Safe Browsing|Google Cloud Console: enable the **Safe Browsing API** and create an API key|`GSB\_API\_KEY`|
|URLhaus|Sign in at auth.abuse.ch to get your **Auth-Key**|`URLHAUS\_AUTH\_KEY`|

To use a key, type this in the terminal **before Step 5 of Part 3** (stop the checker with Ctrl + C first if it is running), then run `python app.py` again.

* Windows: `$env:VT\_API\_KEY="paste-your-key-here"`
* Mac: `export VT\_API\_KEY="paste-your-key-here"`

Repeat for each key you have. You can skip any of them.

\---

## Part 5. Install the extension

Pick your browser.

### Chrome, Edge, Opera or Brave

1. Type this in the address bar and press Enter: `chrome://extensions` (Edge: `edge://extensions`, Opera: `opera://extensions`).
2. Switch on **Developer mode** (a toggle, top right or left side).
3. Click **Load unpacked**.
4. Choose the **extension** folder inside CIELIS (the one that contains `manifest.json`) and confirm.
5. CIELIS now appears in the list.

### Firefox (version 128 or newer)

1. Type `about:debugging` in the address bar and press Enter.
2. Click **This Firefox**, then **Load Temporary Add-on**.
3. Open the **extension** folder and choose the file **manifest.json**.

> Firefox removes temporary add-ons when you close it, so repeat these steps next time. A permanent install needs the add-on to be signed through Mozilla's store.

### Safari (Mac only)

1. Install **Xcode** from the App Store (free).
2. In Terminal, run: `xcrun safari-web-extension-converter /path/to/CIELIS/extension`
3. Xcode opens a project. Press the **Run** button.
4. In Safari, open **Settings, then Extensions**, and tick **CIELIS**.

\---

## Part 6. First-time setup (1 minute)

1. **Pin the icon.** Click the puzzle-piece icon in your browser toolbar, then the pin next to CIELIS, so you can always see it.
2. Click the CIELIS icon, then the **gear** (top right).
3. Leave the checker address as `http://127.0.0.1:8787` and click **Test connection**.
4. You should see **"Connected."** and a count of how many scanning services have keys. If not, see Part 9.
5. Click **Save**.

You're ready. Nothing else to set up.

\---

## Part 7. Everyday use

### Check a website

1. Open any website.
2. Look at the **toolbar icon**: it shows the stars (for example `4★`) in a color.
3. Click the icon for details:

   * **Safety tab:** why it got that rating and which live scans ran.
   * **Site data tab:** what the site can see or collect (cookies, trackers, forms that ask for passwords or card numbers).

If a site is **Dangerous (1 star)**, a full-screen warning covers it. Choose **Take me to safety**. A **Risky (2 stars)** site shows a warning bar at the top.

### Check an email (automatic)

1. Open an email in **Gmail, Outlook (web) or Yahoo Mail**.
2. A small **rating card** appears in the top-right corner within a second. Click its header to open or close the details.
3. **Links in the email that look risky get a red outline.** Avoid them.
4. Click the CIELIS icon: it opens on the **Email tab** and shows the full report for that email: sender, wording, attachments and every link.
5. The card hides itself with the **×** button, for that email only.

There is nothing to paste or click for this.

### Click a link or an email address

* A **safe** link opens straight away.
* A **risky** link is stopped with a plain-language reason. Choose **Go back** (best) or open it anyway if you are sure.
* In webmail, every link to another website is checked before it opens.

### Check an address by typing it

1. Click the CIELIS icon and open the **Email** tab.
2. Type an address in the box, for example `support@paypa1.com`.
3. The rating appears as you type. Live results follow by themselves.

### Check a link before clicking it

1. Click the CIELIS icon, **Safety** tab.
2. Paste the link in **Check a link before you click** and press **Check**.

### Deep-check a suspicious email (optional)

This adds the sender-verification results that aren't visible on screen.

1. In Gmail, open the email, click the three dots, choose **Show original**. In Outlook choose **View message source**.
2. Copy everything shown.
3. In CIELIS, **Email** tab, open **Scan a full email with its technical details**, paste it, and press **Scan email**.

\---

## Part 8. What the stars mean

|Stars|Label|What to do|
|-|-|-|
|★★★★★|**Very safe**|A recognised official site or strong proof of safety.|
|★★★★|**Looks safe**|No warning signs found. Normal care applies.|
|★★★|**Be careful**|Something looks odd. Don't enter passwords or payment details until you're sure.|
|★★|**Risky**|Several warning signs. Do not enter any details.|
|★|**Dangerous**|Matches known scams or malware. Leave.|

An unknown site with no warning signs gets 4 stars, never 5. Not finding a problem is not proof of safety.

**You will also get pop-up alerts** when a page tries to use your **location, camera, microphone, screen, clipboard or notifications**, or tries to fingerprint your device. You can turn these off in the gear menu.

\---

## Part 9. If something doesn't work

|Problem|Fix|
|-|-|
|"Could not reach the checker"|The checker isn't running. Do Part 3 (Steps 1, 3, 5) and keep that window open.|
|`python` is not recognised|Install Python (Part 1) and tick "Add Python to PATH". On Mac use `python3`.|
|`pip` or `activate` fails on Windows|Run `Set-ExecutionPolicy -Scope Process Bypass`, then try again.|
|Live scan list says **Not set up**|That service has no key yet. Add one in Part 4, or ignore it.|
|No stars on the toolbar|Browser pages (like the settings page) aren't rated. Open a normal website.|
|No rating card in my email|Make sure an email is open (not the inbox list). Only Gmail, Outlook web and Yahoo show the card. Proton Mail and Zoho still get link and address protection.|
|A safe site shows a warning|Click the icon to read the reason. You can open it anyway. If it keeps happening on a site you trust, switch **Live scans** off in the gear menu to see if the checker was the cause.|
|Firefox lost the extension|It removes temporary add-ons on close. Redo the Firefox steps in Part 5.|

\---

## Part 10. Your privacy

* CIELIS has **no accounts, no ads and no tracking**, and keeps no history of what you browse.
* When you simply read an email, its **text, subject and recipients never leave your device**.
* Only the **website name** goes to your own checker, never what's after a `?` in a link, form entries or page content. For emails, only the sender's domain and up to six linked domains are looked up.
* The checker runs **on your computer** and keeps results in memory for 30 minutes only.

## What CIELIS cannot do

* It was tested against copies of Gmail's layout, not live Gmail, Outlook or Yahoo accounts. If a provider redesigns its page, the email card may stop appearing until CIELIS is updated. Link and address protection keeps working.
* It can't see inside desktop mail apps (Outlook desktop, Apple Mail, Thunderbird).
* It can't confirm a particular mailbox exists.
* No tool catches every scam. A brand-new scam nobody has reported yet can look fine.

\---

## For developers

```
extension/   the browser extension (popup, background, content, page monitor, scoring)
backend/     Python checker (app.py, checks.py)
data/        brand, tracker and risky-pattern lists (edit, then run python tools/build\_data.py)
tools/       build\_data.py, make\_icons.py
tests/       unit tests, shared vectors, end-to-end browser test with mock webmail
```

```bash
node --test tests/scoring.test.js          # rating engine
python -m unittest discover -s tests       # checker server (network mocked)
python tests/e2e/run\_chrome\_e2e.py         # real Chrome with mock webmail pages
```

To protect the checker when used from other devices, run it behind HTTPS, set `CIELIS\_TOKEN`, and enter the same value as **Access key** in the extension's settings. Your own blocked domains go in `backend/blocklist.txt`.


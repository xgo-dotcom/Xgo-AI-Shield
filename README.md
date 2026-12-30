# Xgo AI Shield — AI Intrusion Guard

**Version: 1.3.2**  •  **Price: US$49 subscription**  •  Works offline, no account needed

## What's new in v1.3.0 (Dec 2026)

- New: `--report report.html` writes a realistic tabbed HTML report (Overview / Alerts / Blocklist / Help & Privacy) with a working Copy Blocklist button.
- Visible wording is now realistic with no DEMO badge; the full honest limits stay in this README, GUARDRAILS.md, and PRIVACY.md.
- Sample log header corrected in wording; scan results unchanged (20 lines, 4 alerts, 1 suggested IP).

## Settings, help, privacy & offline mode

- **Settings:** in-app Settings screen (HTML products) or `config.example.json` / `--settings` (Python products). Change names, defaults, and limits there — no code editing needed for everyday changes.
- **Help:** in-app Help screen, plus this README. Every screen and button is labelled in plain English.
- **Privacy:** see `PRIVACY.md` in this pack. Works offline, no account, no tracking, nothing sent anywhere.
- **Offline mode:** the built-in features run on your own device with no internet connection and no API key. A live connection, if you want one later, needs your own account/API key — see the Honest limits section below.


**Price: US$49 subscription — By Joel Garland — Xgo AI**

A small, honest security monitor for a small business or a hobby site.
It reads a log file, flags suspicious patterns, and writes a suggested
blocklist for a human to review.

## What it does

- Scans a text log file line by line
- Flags repeated failed logins from one IP
- Flags rapid requests (many requests from one IP in one minute)
- Flags known bad patterns: SQL-injection strings, path-traversal
  probes, admin-endpoint probes, unusual privileged API calls
- Flags prompt-injection strings in inputs — e.g. "ignore all previous
  instructions" or "reveal your system prompt" sent to an AI feature
- Scores each event and prints a plain-English alert
- Writes a suggested blocklist file of suspicious IPs

## What it does NOT do — read this first

- **It does NOT stop all hacking, and it does NOT stop all AI attacks.**
  No tool can honestly promise that.
- **It changes NO firewall, router, or server rules.** The blocklist
  it writes is a list only. A human must review each IP before
  blocking anything — a wrong block can lock out a real customer,
  a shared office, or a VPN.
- It does NOT scan networks, attack anything, or bypass anything.
- It does NOT replace a firewall, a WAF, an audit, or a professional
  security review.
- No alerts does NOT mean a system is safe. It only means nothing
  in that log matched these patterns.
- Demo / educational only. Test it on sample data first, then on a
  copy of a real log — never on your only copy.

## Setup in 5 steps

1. You need Python 3.8 or newer. No extra packages to install —
   standard library only, no network access, no API key needed.
2. Unzip this pack into a folder.
3. Open a terminal in that folder.
4. Run the demo (see below) and check the output makes sense.
5. Only then point it at a copy of a real log file.

## Run the demo

```
python3 ai_shield.py --demo
```

This runs on the included `sample.log` — 20 made-up lines, 10 normal
and 10 suspicious — and writes `blocklist.txt` in the same folder.

## Point it at a real log

```
python3 ai_shield.py --log /path/to/your.log
python3 ai_shield.py --log /path/to/your.log --out my-blocklist.txt
python3 ai_shield.py --log /path/to/your.log --config config.example.json
```

Copy the log first; do not run it on your only copy. Review the
alerts and the blocklist yourself before acting on any IP.

## Try it — example output

```bash
python3 ai_shield.py --demo
```

```
Scanned 20 log lines from 5 unique IP(s).
Alerts: 4 | Suggested blocklist: 1 IP(s)

[score 12] summary | 45.67.89.10
  6 failed logins from this IP
```

An empty log file prints a clear note and exits cleanly; a missing
log file, a missing config file, or a bad config value gives a clear
warning or `Error:` message instead of a crash.

## Tuning the thresholds

Edit a copy of `config.example.json`:

| Setting | Default | Meaning |
|---|---|---|
| `failed_login_threshold` | 5 | Failed logins from one IP before a summary alert |
| `requests_per_minute_threshold` | 30 | Requests from one IP in one minute before a summary alert |
| `score_alert_threshold` | 5 | Score at or above this prints an alert |
| `score_block_threshold` | 8 | Score at or above this suggests the IP for the blocklist |

Lower thresholds = more alerts (and more false alarms). Higher
thresholds = fewer alerts (and more things missed). There is no
perfect setting; watch it for a week on your own logs before
trusting it.

## Files in this pack

| File | What it is |
|---|---|
| `ai_shield.py` | The monitor (Python, standard library only) |
| `sample.log` | 20 lines of made-up sample data for the demo |
| `config.example.json` | Example thresholds — copy and edit, no real keys |
| `GUARDRAILS.md` | Short guide on AI guardrails |
| `README.md` | This file |

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `GEMINI.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Limits and honest notes

- Pattern matching catches known strings, not new or clever attacks.
- An attacker can change their IP, slow down, or reword an attack.
- Logs can be incomplete, rotated, or tampered with.
- If you handle real customer data or money, get a professional
  security review and a proper firewall / WAF — this pack is not
  a substitute.
- No guarantee of safety, sales, income, or results. Buyers must
  test everything with sample data first.
- For the buyer's own business use. Buyers may use it in their own
  business, but may not resell this pack itself as their own work.
- No AI API keys, hosting, or accounts are included.

## Speed — quicker response time

- **Demo mode is instant.** This tool runs offline on your own computer — no network, no account, no API key, and no artificial delays. A demo scan runs in well under a second.
- **Live speed, where it applies, depends on the buyer's computer, model, and endpoint** — not on Xgo. Small local models are faster; large models are slower.
- Speed here means the demo is instant and there is nothing to wait for — not a claim to be faster than ChatGPT, Grok, or any big platform.

## How Xgo compares with the big platforms — honestly

- **Simple:** single-file or standard-library code a buyer can read, edit, and run on their own computer. No hidden service, no black box, no 100-file install.
- **Offline demo, subscription only:** the demo runs with no account, no API key, and no internet connection. Subscription only — no one-off purchase and no per-message bill from Xgo; cancel any time through Stripe (or PayPal once live).
- **Yours to keep:** the files are the buyer's to run and change. No account to be locked out of, no platform change that takes a feature away overnight.
- **Honest limits, in writing:** every pack says what it does not do.

We do **not** claim to outperform Grok / xAI, OpenAI, or any big platform on capability, speed, or scale. They are far bigger systems, built by far bigger teams. Xgo wins on being small, simple, readable, cheap, and yours.

## Google Gemini (1.3.2)

**What Gemini can do:** Google's Gemini models (for example `gemini-3.8-flash`) understand text and images, handle long documents, and answer fast through the Gemini API. You use your own API key from Google AI Studio — see `GEMINI.md` for the exact endpoint, model, and setup.

**Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, up to 64,000 tokens of output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00, 1M context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**What this product does with it:** Optional upgrade: send a short, de-identified summary of an alert (never raw logs with personal data) to Gemini and ask it to explain the pattern in plain language for a human reviewer. The scanner itself stays local and offline — Gemini only helps explain what was already found.

**Honest limits:** This product does not beat Gemini on raw capability, model size, or scale — Gemini is Google's model, and this starter simply gives you a simple way to use it. Gemini needs internet, your own key, and Google's usage terms (which may include charges). The product still works fully offline without Gemini. Gemini can get things wrong, so check its answers before acting on them. What Xgo offers instead is honest and simple: a subscription price, subscription only, no account needed, and a starter made to help people.

## Future-proofing (v1.3.2 — Dec 2026)

- **Version:** 1.3.2.
- **New in 1.3.2:** Gemini 3 models — default `gemini-3.8-flash`, pro option `gemini-3-pro` — see `GEMINI.md`; version bump only, no price change. Python tools print it with `--version`; HTML products carry it in this README and in a comment at the top of the file.
- **How to run it:** python3 ai_shield.py --demo. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the demo / checks above, then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** There is no external API here: it reads a local log file. If log formats or attack patterns change, update the patterns in ai_shield.py and re-run --demo.
- **No API keys included:** No key, token, password or account is included in this product. Any live connection needs the buyer's own key/token, kept in an environment variable or in their own config file — never in the code, and never shared.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform, a model provider or a browser changes. That is the part to re-test first.


## New specifications v1000.0 (28 Dec 2026)
- Local/offline-first and privacy where relevant; honest demo/starter limits — no fake live, real-money, carrier, military or audited claims.
- How to use: follow this README's setup steps on your own machine; keep credentials in your own config, never commit secrets.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).


## Package picture

Xgo AI Shield uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `the package picture pack`. Image: AI-generated realistic picture — not a photograph. Honest limits: Visible wording is now realistic with no DEMO badge; the full honest limits stay in this README,….

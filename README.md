# Oplus Region Unlock Guide

A practical guide to requesting a **region-lock removal through official OnePlus customer support** for an Oplus-family device.

> **Community-maintained guide.** This repository is not affiliated with or endorsed by OnePlus, OPPO, or realme. It documents the official-support request process; it is not a bootloader unlock, root procedure, or a technical bypass. The support team decides whether it can help.

## Scope

This procedure is intended for devices bought from an official OnePlus store or an official channel such as JD.com or Taobao. If you bought from a trading company or third-party seller (for example, Tradingshenzhen or another marketplace seller), ask the seller first.

- The original document's **23 November 2025 update** says the operator accepted an **official AliExpress receipt**.
- **ColorOS is required** for the `Phone Manager` function in Settings.
- The phone's menus and the support option may change or be removed in later releases.

## What you need

- [ ] Invoice or official receipt from the place of purchase
- [ ] The `一加社区` (OnePlus Community) app
- [ ] A OnePlus Community account (phone number or email; email registration may not always work)
- [ ] The device with ColorOS and access to Settings
- [ ] Screenshot of the actual error pop-up
- [ ] Screenshot of the current firmware version

## Procedure

### 1. Prepare your proof of purchase

Have the invoice or official receipt from the EC site ready.

If the device was bought from a third-party seller rather than an official OnePlus channel, ask the seller first.

### 2. Sign in to OnePlus Community

Open the `一加社区` app, create an account with a phone number or email, and sign in.

### 3. Open the chat

Tap `在线客服` (Online Customer Service).

### 4. Ask for a human agent

Send:

```text
人工客服
```

Select the green character/card labeled `人工客服` (Human Customer Service).

### 5. Request the region-lock removal in Chinese

Send the following, replacing the device name if needed:

```text
你好，能帮我解锁这台 OnePlus 15 的区域锁吗？
```

This means: “Hello, could you help me unlock the region lock on this OnePlus 15?”

Upload the invoice, or a screenshot of the transaction record, in the chat. The support agent will ask for proof of purchase to continue.

### 6. Follow any additional document requests

If the agent acknowledges your transaction record, they may change the operator and ask for screenshots of:

1. The actual error pop-up
2. The firmware version
3. The invoice

In the original author's case, the agent asked only for the firmware version and the invoice.

### 7. Open Phone Manager

On the phone, go to:

```text
Settings → Password & Security → Phone Manager
```

### 8. Open Remote diagnostics

Tap the **three dots** at the top right, then:

```text
Diagnostics → (three dots at top right) → Remote diagnostics
```

### 9. Enter the verification code

Enter the **six-digit verification code** provided by the customer-service agent in the chat immediately beforehand.

### 10. Upload the proof of purchase again

Upload the invoice, or the screenshot of the transaction record, again when requested.

### 11. Wait

Wait about a minute on the Remote diagnostics screen while the request is processed.

### 12. Return to the chat

Go back to the customer-service chat. The operation should now be complete.

### 13. Check the region-lock state

Open the Calls app and dial:

```text
*#*#3932433284#*#*
```

Check the state value shown. According to the original guide, **`2` means that the region lock exists but is unlocked**.

## Good to know

- This is a **customer-support procedure**. The availability and scope of region-lock removal is controlled by OnePlus support and may vary by region, model, firmware, or purchase route.
- The original document notes: **“There is a possibility that this procedure may have been removed.”**
- Only send invoices, receipts, or personal documents through the official support chat. Redact information that the agent does not need.
- Do not confuse a **region lock** with a **bootloader lock** or SIM lock; this guide covers only the region-lock path described above.

## Source

This guide is a cleaned-up Markdown edition of the shared Google Doc **“Procedure for unlock the region lock of OnePlus devices (rev.1)”** by [kpgc10kai](https://t.me/kpgc10kai), retrieved on 26 December 2026. The original includes illustrative screenshots; the wording here has been standardized and organized into steps and a checklist without changing the described procedure.

- [Original Google Doc](https://docs.google.com/document/d/1dalqRwrVO07of3I4KRNsHhV-kBILr6kRuyiBbbpfz-A/edit)

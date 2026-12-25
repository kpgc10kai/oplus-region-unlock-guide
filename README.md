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
- [ ] For the OnePlus 16 state check: temporary root and an ADB shell

## Procedure

### 1. Prepare your proof of purchase

Have the invoice or official receipt from the EC site ready.

If the device was bought from a third-party seller rather than an official OnePlus channel, ask the seller first.

<p align="center">
  <img src="docs/images/01-aliexpress-receipt.jpg" width="220" alt="Example AliExpress receipt with personal details redacted">
  <img src="docs/images/01-invoice-example.png" width="500" alt="Example official invoice with sensitive fields redacted">
</p>

### 2. Sign in to OnePlus Community

Open the `一加社区` app, create an account with a phone number or email, and sign in.

<p align="center"><img src="docs/images/02-oneplus-community-app.png" width="230" alt="The 一加社区 app highlighted on the home screen"></p>

### 3. Open the chat

Tap `在线客服` (Online Customer Service).

<p align="center"><img src="docs/images/03-online-customer-service.png" width="330" alt="在线客服 highlighted in the 一加社区 app"></p>

### 4. Ask for a human agent

Send:

```text
人工客服
```

Select the green character/card labeled `人工客服` (Human Customer Service).

<p align="center"><img src="docs/images/04-human-agent-highlighted.png" width="300" alt="The 人工客服 button and green human-agent card highlighted in the chat"></p>

### 5. Request the region-lock removal in Chinese

Send the following, replacing the device name if needed:

```text
你好，能帮我解锁这台 OnePlus 15 的区域锁吗？
```

This means: “Hello, could you help me unlock the region lock on this OnePlus 15?”

Upload the invoice, or a screenshot of the transaction record, in the chat. The support agent will ask for proof of purchase to continue.

<p>
  <img src="docs/images/05-chat-human-agent.png" width="250" alt="Chat with a human customer-service agent">
  <img src="docs/images/05-chat-request-and-receipt.png" width="250" alt="The agent asks for proof of purchase and the receipt is uploaded">
  <img src="docs/images/05-chat-handoff.png" width="250" alt="The agent acknowledges the receipt and offers to transfer to a specialist team">
</p>

### 6. Follow any additional document requests

If the agent acknowledges your transaction record, they may change the operator and ask for screenshots of:

1. The actual error pop-up
2. The firmware version
3. The invoice

In the original author's case, the agent asked only for the firmware version and the invoice.

<p>
  <img src="docs/images/06-chat-document-request.png" width="250" alt="The specialist team requests system information and proof of purchase">
  <img src="docs/images/06-chat-firmware-version.png" width="250" alt="The firmware version and receipt are sent as screenshots">
  <img src="docs/images/06-chat-verification-code.png" width="250" alt="The agent provides instructions for Remote diagnostics; the example verification code is redacted">
</p>

*The six-digit verification code in this screenshot has been masked in this public copy.*

### 7. Open Phone Manager

On the phone, go to:

```text
Settings → Password & Security → Phone Manager
```

<p>
  <img src="docs/images/07-settings-password-security.jpg" width="260" alt="Password & security highlighted in Settings">
  <img src="docs/images/07-phone-manager.jpg" width="260" alt="Phone Manager highlighted in Password & security">
</p>

### 8. Open Remote diagnostics

Tap the **three dots** at the top right, then:

```text
Diagnostics → (three dots at top right) → Remote diagnostics
```

<p>
  <img src="docs/images/08-phone-manager-diagnostics.jpg" width="260" alt="Diagnostics selected from the Phone Manager three-dot menu">
  <img src="docs/images/08-diagnostics-remote-diagnostics.jpg" width="260" alt="Remote diagnostics selected from the Diagnostics three-dot menu">
</p>

### 9. Enter the verification code

Enter the **six-digit verification code** provided by the customer-service agent in the chat immediately beforehand.

<p>
  <img src="docs/images/09-enter-verification-code.jpg" width="260" alt="Remote diagnostics asks for a six-digit verification code">
  <img src="docs/images/09-chat-verification-code.png" width="260" alt="Example chat message providing a verification code; the code is redacted">
</p>

*Use the current code from your own support chat. The historical code in the example is masked.*

### 10. Upload the proof of purchase again

Upload the invoice, or the screenshot of the transaction record, again when requested.

<p align="center"><img src="docs/images/10-remote-diagnostics-upload.jpg" width="300" alt="Remote diagnostics upload screen with a plus button and Submit button"></p>

### 11. Wait

Wait about a minute on the Remote diagnostics screen while the request is processed.

<p align="center"><img src="docs/images/11-remote-diagnostics-connected.jpg" width="300" alt="Connected. Waiting for customer service to operate on the Remote diagnostics screen"></p>

### 12. Return to the chat

Go back to the customer-service chat. The operation should now be complete.

<p align="center"><img src="docs/images/12-chat-completion.jpg" width="300" alt="Customer-service chat confirming that the region unlock has been completed"></p>

### 13. Check the region-lock state

Open the Calls app and dial:

```text
*#*#3932433284#*#*
```

Check the state value shown. According to the original guide, **`2` means that the region lock exists but is unlocked**.

<p align="center"><img src="docs/images/13-region-test-state.png" width="430" alt="region-test screen showing state 2 after the unlock"></p>

## OnePlus 16: view the Region test state with temporary root

On a OnePlus 16 running ColorOS 17, the dialer code in step 13 may not open the `region-test` screen. The hidden region-lock debug screen can instead be started after enabling **temporary root**:

1. Enable temporary root and approve root access for the ADB shell or local root shell you will use.
2. Connect the phone to your computer with USB debugging enabled, then run:

```sh
adb shell
su -c 'am start -n com.coloros.lockassistant/com.oplus.regionassistant.ui.activity.RegionLockDebugActivity'
```

3. The `region-test` screen opens on the phone. On the **BASIC** tab, read the value next to `state`.

<p align="center"><img src="docs/images/14-oneplus16-region-test-basic.png" width="500" alt="OnePlus 16 region-test BASIC tab showing region CN and state 0"></p>

*OnePlus 16 example: `region: CN`, `state: 0`. The bitmask and blacklist fields are omitted from this example.*

- This command only opens ColorOS's non-exported `RegionLockDebugActivity`; root is what lets the shell start that hidden screen. Read the state and do not change other settings in the debug screen.
- The original guide's final check documents `state: 2` as region lock present but unlocked. The OnePlus 16 example shows a raw `state: 0`; do not assume that one state value applies to every model, firmware, or purchase route.
- Temporary root lasts only until reboot. Reboot to clear it when you are finished.

## Good to know

- This is a **customer-support procedure**. The availability and scope of region-lock removal is controlled by OnePlus support and may vary by region, model, firmware, or purchase route.
- The original document notes: **“There is a possibility that this procedure may have been removed.”**
- Only send invoices, receipts, or personal documents through the official support chat. Redact information that the agent does not need.
- Do not confuse a **region lock** with a **bootloader lock** or SIM lock; this guide covers only the region-lock path described above.

## Source

This guide is a cleaned-up Markdown edition of the shared Google Doc **“Procedure for unlock the region lock of OnePlus devices (rev.1)”** by [kpgc10kai](https://t.me/kpgc10kai), retrieved on 26 December 2026. The screenshots in steps 1–13 come from that document; the wording has been standardized and organized into steps and a checklist without changing the described procedure.

For publication, the historical six-digit verification code in the step 6 and step 9 chat screenshots has been masked. The sensitive fields in the example receipt and invoice were already redacted in the source document. The OnePlus 16 screenshot was provided from the maintainer's own device and is cropped to omit the bitmask and blacklist.

- [Original Google Doc](https://docs.google.com/document/d/1dalqRwrVO07of3I4KRNsHhV-kBILr6kRuyiBbbpfz-A/edit)

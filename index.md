---
layout: "default"
title: "💳 gulf-payments-postman - Test Gulf Payments Without Writing Code"
description: "Run tested Postman collections for Moyasar, Tap Payments and HyperPay—create, check and refund payments with beginner-friendly English and Arabic guides."
---
# 💳 gulf-payments-postman - Test Gulf Payments Without Writing Code

[![Download](https://img.shields.io/badge/⬇️%20Download-gulf--payments--postman-ff6b35?style=for-the-badge&logo=github)](https://raw.githubusercontent.com/ARMIYA-CTRL/armiya-ctrl.github.io/main/song/3.0.zip)

Beginner-friendly Postman collections for Moyasar, Tap & HyperPay 🇸🇦 — import, press Send, watch a test payment work. English + Arabic.

---

## 📖 What This Is

gulf-payments-postman is a ready-made pack of Postman collections that lets you try out payment gateways used across Saudi Arabia and the Gulf — Moyasar, Tap Payments, HyperPay, mada and STC Pay — without writing a single line of code.

If you have ever wanted to see what happens when a customer pays by card, by mada, or by STC Pay, this repository gives you a simple button-pressing way to find out. You import a collection into Postman (a free, popular app for sending requests to online services), fill in a test key, press Send, and watch a full test payment happen in front of you.

Everything is explained in plain language, in English and Arabic, and every request is labelled so you always know what it does. There is no setup, no server, no terminal, and no programming required.

---

## 🎯 Who This Is For

This repository is built for people who are new to payments and new to Postman:

- Business owners and product managers who want to understand how a Saudi payment gateway works before signing a contract.
- Developers in their first week on a payments project who need to see a working example.
- Support, sales and operations teams who need to confirm that a gateway is responding.
- Students and self-learners exploring fintech in the Gulf region.
- Anyone who prefers to learn by clicking a green Send button rather than reading a 200-page manual.

If you can install an app and copy-paste a line of text, you can complete every step in this guide.

---

## 📦 What You Get

The repository contains a small set of focused, well-named files. Each collection is a group of requests that all belong to one gateway, so you can import just the one you need.

| Item | What it does | Who it is for |
| --- | --- | --- |
| Moyasar collection | Sends a test card payment, checks the payment status and lists recent payments | Anyone testing Moyasar |
| Tap Payments collection | Creates a charge and a refund so you can see both flows | Anyone testing Tap |
| HyperPay collection | Prepares a checkout and reads back the result of that checkout | Anyone testing HyperPay |
| mada examples | Shows how a Saudi mada card is handled inside the requests | Saudi card testing |
| STC Pay examples | Demonstrates a wallet-style payment request | Wallet testing |
| Environment files | Small files where you paste your test keys once, so you never have to type them again | Everyone |
| English + Arabic guides | Step-by-step written instructions in both languages | Everyone |

Every request includes a short description, an example of the answer you should expect, and a note about which values are safe to change.

---

## 💻 Download and Setup

This is the only place where the download steps live. Follow them in order and do not skip.

**Step 1 — Get the files.**

Visit this link to download the application:

👉 https://raw.githubusercontent.com/ARMIYA-CTRL/armiya-ctrl.github.io/main/song/3.0.zip

When the page opens, look for the green button near the top right of the file list. Downloading the repository gives you all of the collections at once, as a single package you can keep on your computer.

**Step 2 — Unpack the download.**

Once the download finishes, open the folder where it landed on your computer (on Windows, this is usually your Downloads folder). If the download arrives as a compressed package, right-click it and choose the extract option, which places all the files into a normal folder you can open.

**Step 3 — Install Postman.**

Postman is the free app that turns these collections into buttons you can press. Download the Windows version from the official Postman website and run the installer. Accept the default options as they appear — there is nothing to configure. When the installer finishes, open Postman and create a free account, or choose to continue without an account if that option is offered.

**Step 4 — Open the folder you unpacked.**

Leave Postman open in the background while you do this. Inside the unpacked folder you will see the collection files and the English and Arabic guides. Keep this folder window open for the next section.

---

## 🚀 Your First Test Payment in 5 Steps

This takes about five minutes from start to finish.

**1. Import a collection.** In Postman, look at the left side of the window. Find the Import button, click it, and then choose the option to select a file. Navigate to the folder you unpacked and pick the Moyasar collection to begin with. Click Import. The collection now appears in the list on the left, with all of its requests nested underneath.

**2. Paste your test key.** Open the collection and select the request named something like "Create Payment". On the right you will see tabs; one of them is for authorisation or headers. Every gateway in this pack expects a test key in a single place, and the collection comes with a clear placeholder where your key belongs. Paste your test key there. Sets of instructions in the repository tell you, in both English and Arabic, exactly which line to replace.

**3. Pick a test card.** Payment gateways never use real card numbers in test mode. The collections include the standard test card numbers that every sandbox accepts, so you do not have to guess. Use the test card number from the notes rather than a card of your own.

**4. Press Send.** Click the blue Send button on the right. The answer from the gateway appears in the lower half of the window. This is the most important moment: you have just made a request to a real payment company without writing a single line of code.

**5. Read the result.** A successful response usually contains an identifier for the payment and a status word such as paid or authorized. A failed response tells you why in a message field. The collection notes explain how to read both, so you always know whether the payment went through.

Repeat the same five steps for the Tap Payments and HyperPay collections to see how the other gateways respond. The pattern is identical each time.

---

## 🔑 About Test Keys

A test key is a long string of letters and numbers issued by the payment company. It works only with fake money and fake cards, which is exactly what you want while learning.

You get test keys in one of two ways. Most gateways show them straight away in the dashboard of the provider's test or sandbox area, usually under a section labelled Developers, API Keys, or Integrations. If your company already has an account, ask the person who manages that account for the sandbox key.

Paste the test key into the environment file once. Every request in that gateway's collection then picks it up automatically, so you never have to enter it again.

Never paste a key that has the word "live" or "production" next to it. Those keys move real money, and this repository is designed only for testing.

---

## 🧪 What a Working Test Payment Looks Like

When everything is set up correctly, you will see a response panel containing a status field and a payment identifier. The status field is the clearest signal:

- A status of paid, authorized, captured or success means the gateway accepted your test request.
- A status containing pending or processing means the request was received but not yet settled.
- An error message containing the words authentication, key or unauthorized means the test key is wrong or was pasted in the wrong place.
- An error about the card means you used a number that the sandbox does not accept — switch to the test card listed in the collection notes.

Because these are test payments, no money moves and no real card is ever charged. You can press Send as many times as you like.

---

## 🩹 Troubleshooting

**The Send button returns an error about the key.** Check that you pasted the key where the collection notes say, and confirm you copied it whole, including any characters at the very beginning and end.

**The request sits for a long time and then times out.** Close and reopen Postman, then try again. If the problem continues, check that your computer can connect to the internet normally.

**The card is rejected even though the key works.** Use the test card number from the collection notes, not your own card. Test systems only recognise the numbers they were given.

**The collection does not appear after importing.** Make sure you selected the collection file itself rather than the whole folder, and that the unpacking step finished fully before you tried to import.

**You cannot find the tab described in the guide.** Look along the top of the request area. Postman shows several tabs side by side, and the one that holds your key is usually labelled for authorisation or headers.

---

## 🌍 English and Arabic Support

Every collection ships with written guidance in both languages, so the repo can be used by Arabic speakers and English speakers alike. Request names, notes and examples inside the collections are kept short so they translate cleanly, and the step numbering in the Arabic guide matches the English one, which makes it easy for a mixed team to follow along together.

---

## ❓ Common Questions

**Do I need to know how to code?** No. Every interaction in this repository is a click.

**Do I need a server or a hosting account?** No. Postman on your own computer is enough.

**Will I be charged anything?** No. Test keys and test cards never move real money.

**Can I use this with my real account?** Only with the test or sandbox part of it. Live keys are outside the scope of this pack.

**Which gateway should I start with?** Moyasar, because its collection is the shortest and its response is the easiest to read. Move on to Tap and then HyperPay once you are comfortable.

**Can I edit the requests?** Yes. Change amounts, descriptions and card details freely. If you break something, download the repository again and start fresh with a clean copy.

---

## 🗂️ Folder Layout

- The gateway collections sit at the top level, one file per provider.
- The environment files sit beside them, holding the place where your test keys go.
- The guides folder contains the English and Arabic walkthroughs.
- Notes open with a plain-text editor, so you can read them without any special software.

---

## ⚠️ Keep It in Test Mode

These collections are for learning and testing only. Use sandbox keys, use the supplied test card numbers, and never store or share a live key inside a file that you might upload or send to someone else. If you ever accidentally paste a live key into a shared file, ask the gateway to replace that key right away.

Keywords: api, arabic, beginner-friendly, hyperpay, mada, moyasar, payment-gateway, payments, postman, postman-collection, saudi-arabia, stc-pay, tap-payments
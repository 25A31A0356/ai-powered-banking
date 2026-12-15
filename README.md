# AI-Powered Banking: Voice Banking Assistant for Bharat

> A banking assistant that you simply **call**. Speak in your own language and get answers out loud, taken only from the bank's verified documents. It needs no app, no internet and no reading.

Built for **iQOO Builders Cup, Round 1**.

---

## Table of Contents

- [Problem Statement](#problem-statement)
- [Target Users](#target-users)
- [Solution](#solution)
- [How It Works](#how-it-works)
- [Smartphone and Hardware Usage](#smartphone-and-hardware-usage)
- [What Makes It Different](#what-makes-it-different)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Features](#features)
- [Safety, Trust and Compliance](#safety-trust-and-compliance)
- [Known Limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Impact](#impact)
- [Example Scenario](#example-scenario)

---

## Problem Statement

India's banking help is built for people who **read English and use apps**. The people who need help most can do neither. Take a farmer deciding between a Kisan Credit Card (KCC) loan and a gold loan, or a pensioner confused by an FD renewal.

Today they have three options:

- a website or app in English that they can't use,
- a branch that may be many kilometres away, or
- a middleman, who charges a fee and may mislead them.

Many of them end up trusting the middleman or making no decision at all.

## Target Users

| Role | Who |
|---|---|
| **Main users** | Rural and semi-urban customers: farmers, small shopkeepers and senior citizens who speak comfortably but don't read easily, or who don't trust apps |
| **Paying customers** | Regional rural banks, cooperative banks, small finance banks and NBFCs. They serve these users but can't afford 24/7 human support in many languages |

The user and the buyer are different people. The user gets help in their own language. The bank gets support in every language at any hour, at a fraction of the cost of a call centre.

## Solution

You call a number and speak in your own language. The assistant:

1. **Understands** your speech, including code-mixed speech such as Hinglish or Tanglish.
2. **Answers out loud** in the same language.
3. **Uses only the bank's official documents**, such as interest rates, eligibility rules, required documents and scheme details.
4. **Asks a few questions** about your situation, then tells you **which of the bank's products fit you, and why**.

## How It Works

```
Caller speaks ──► Phone call (Twilio) ──► LiveKit (real-time audio)
                                              │
                                              ▼
                                Saarika (Sarvam AI): speech to text
                                              │
                                              ▼
                     GPT + RAG over the bank's verified PDF documents
                                              │
                                              ▼
                                Bulbul (Sarvam AI): text to speech
                                              │
Caller hears the answer ◄── Phone call ◄──────┘
```

1. The user dials the bank's assistant number.
2. Audio is streamed in real time to the backend.
3. **Saarika** converts speech to text in Indian languages.
4. The query is matched against the bank's documents (**RAG**), and **GPT** writes a short, grounded answer.
5. **Bulbul** turns the answer into natural speech in the caller's language.
6. The caller hears the reply on the same call.

## Smartphone and Hardware Usage

The project offers two ways to reach the assistant:

| Channel | Hardware used | Who it's for |
|---|---|---|
| **Regular phone call (Twilio)** | Microphone, earpiece or speaker, and the cellular voice network. Works on a ₹1,000 keypad phone with **no mobile data** | The hardest-to-reach users |
| **In-app voice (LiveKit over internet)** | Smartphone microphone, speaker, data connection and low-latency audio streaming | Smartphone users who want faster replies and better audio |

> The smartphone is how we build it and how users with data reach us. But we designed it so that **the phone network alone is enough.**

## What Makes It Different

1. **Voice-first and call-first, not text-first.** It never assumes the user can read or type.
2. **Grounded answers (RAG).** It answers only from the bank's verified documents. It doesn't invent general finance advice.
3. **Product matching, not just FAQs.** It asks about the user's needs and explains which of the bank's products fit and why.
4. **Built for Indian speech.** Sarvam AI's Saarika and Bulbul models are built for Indian languages, accents and code-mixed speech.
5. **No app and no internet needed.** Any phone can use it.

## Tech Stack

| Layer | Technology |
|---|---|
| Telephony | **Twilio** (voice calls; SMS planned) |
| Real-time audio | **LiveKit** |
| Speech to text | **Sarvam AI Saarika** |
| Language model | **OpenAI GPT** |
| Knowledge retrieval | **RAG** over the bank's official PDF documents |
| Text to speech | **Sarvam AI Bulbul** |

## Architecture

| Component | Responsibility |
|---|---|
| **Call gateway** | Receives incoming calls (Twilio) and streams audio (LiveKit) |
| **STT service** | Transcribes caller audio with Saarika and detects the language |
| **Retriever** | Searches indexed chunks of the bank's documents for relevant passages |
| **Answer engine** | GPT writes a short, spoken-style answer using only the retrieved passages |
| **TTS service** | Bulbul speaks the answer back in the caller's language |
| **Document ingestion** | Parses bank PDFs (schemes, rates, eligibility), splits them into chunks and indexes them |

## Features

**Available now**

- End-to-end phone call: speak a question and hear a spoken answer
- Answers in **Indian languages plus English**, covering 10 Indian languages through Sarvam AI's models
- Answers grounded in the bank's documents through RAG
- Explanations of loans, deposits and government-linked schemes (for example KCC, gold loans and FDs)
- Product matching based on the user's situation

**Planned improvements** (ranked by impact for the effort; marked *[Future]* until built)

| Feature | Why it matters | Effort |
|---|---|---|
| *[Future]* **Speak the source**, for example "According to the bank's KCC scheme document, 2024…" | Builds trust and shows the answer isn't made up | Low |
| *[Future]* **SMS summary after the call** with the product name, key numbers and documents needed | Users remember it and can show a family member | Low |
| *[Future]* **"I don't know" plus human handoff** when no relevant document is found | Safety, and banks will require it | Low to medium |
| *[Future]* **Slow and simple speech mode** for senior citizens | Accessibility | Low |
| *[Future]* **Fraud-awareness line**: "The bank will never ask for your OTP" | Protects first-time banking users | Very low |
| *[Future]* **Missed-call callback**: the user gives a missed call and the system calls back | Removes call cost for the poorest users | Medium |

## Safety, Trust and Compliance

- **Information, not advice.** The assistant gives product information and eligibility details. It is **not** a financial or investment advisor. The final decision and any application stay with the bank.
- **No account access.** It does not show balances, perform transactions or ask for OTPs, PINs or passwords. This keeps it safe and easy for banks to adopt.
- **Grounded answers.** Responses come only from the bank's verified documents.
- **Privacy (DPDP Act).** Personal financial data is not stored. *[Future]* Call recordings will be kept only with the caller's consent.

## Known Limitations

- **Noisy phone lines.** Rural call quality can lower transcription accuracy.
- **Latency.** Chaining STT, then the LLM, then TTS adds delay. We reduce it with streaming and short replies.
- **Dialects.** It works well on standard forms of the supported languages. Heavy dialects are a known limit that we are testing.
- **Document quality.** RAG works less well on scanned or table-heavy bank PDFs.
- **Cost at scale.** LLM API costs per call need to be tuned. The target is well below a human agent's cost of roughly ₹10–20 per minute.

## Roadmap

- [ ] Spoken source citations
- [ ] SMS summary after each call
- [ ] Human handoff when no answer is found
- [ ] Senior-citizen speech mode
- [ ] Missed-call callback
- [ ] Consent-based call recording
- [ ] Authenticated services (account-specific help) in partnership with banks

## Impact

- **For users:** a banker who speaks their language, available on any phone, at any hour, with no middleman.
- **For banks:** 24/7 multilingual support for underserved customers at a fraction of call-centre cost.

## Example Scenario

> Ramesh is a farmer in Vidarbha who needs a crop loan. The bank's website is in English, the app confuses him, and the nearest branch is 20 km away.
>
> He calls the assistant and asks in **Marathi** about crop loans. The assistant asks about his land and needs. It then explains, out loud and in Marathi, the bank's KCC loan: interest rate, eligibility and documents needed. It also explains why the KCC loan suits him better than a gold loan.
>
> He doesn't need an app, internet or a middleman.

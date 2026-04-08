## 🧠 Project Context: Programmable Outreach Engine

### Overview

This project is a **developer-first outreach framework** that enables software systems—especially AI agents—to send, manage, and react to outbound communication through real user inboxes (Gmail, Outlook).

The goal is to turn outbound communication into a **programmable capability**, rather than something locked inside manual tools or SaaS dashboards.

---

### Problem

Today, any team or developer trying to build an AI system that interacts with humans via email has to rebuild the same infrastructure:

* OAuth authentication with Gmail / Outlook
* Access + refresh token management
* Sending emails via provider-specific APIs
* Tracking threads and replies
* Determining whether a recipient has responded
* Scheduling follow-ups
* Handling edge cases (duplicates, retries, threading issues)

This logic is:

* repetitive
* error-prone
* not core to most products

As a result, developers either:

* duct-tape together fragile systems
* or avoid building outbound capabilities altogether

---

### Why this matters now

Recent advancements in AI (LLMs, agents) have changed the nature of outbound communication:

Before:

* Emails were static templates
* Outreach was manual or UI-driven

Now:

* Messages are dynamically generated
* Systems (not humans) initiate communication
* AI agents need to:

  * reach out
  * follow up
  * interpret replies
  * take actions based on responses

This creates a new need:

> **Outbound communication as infrastructure for AI systems**

There is currently no clean, developer-friendly layer for this.

---

### Solution

This project provides a **unified abstraction layer** over email providers and outreach workflows.

Instead of building everything from scratch, developers can do:

```ts
await outreach.enrollContact({
  accountId,
  contact: { email: "user@example.com" },
  sequence: {
    steps: [
      { type: "email", body: "Hi..." },
      { type: "wait", delay: "2d" },
      { type: "email", condition: "no_reply", body: "Following up..." }
    ]
  }
})
```

---

### Core Concepts

#### 1. Connected Inbox

* Users connect their Gmail/Outlook via OAuth
* System can send/read emails on their behalf

#### 2. Unified Send API

* Abstracts provider differences
* Single function to send messages

#### 3. Threads & Replies

* Emails are grouped into threads
* System can detect if a recipient has replied

#### 4. Sequences

* Multi-step workflows:

  * send message
  * wait
  * follow up if no reply

#### 5. State Management

* Tracks:

  * message history
  * reply status
  * sequence progress

---

### Design Philosophy

* **API-first**: built for developers, not end-users
* **Composable**: small primitives, not a monolith
* **Minimal v1**: focus on core loop (send → wait → check → follow-up)
* **Provider-agnostic**: Gmail/Outlook interchangeable
* **Stateless interface, stateful backend**

---

### Why it’s useful for AI agents

AI agents increasingly need to interact with humans in real-world workflows.

Examples:

* reaching out to users
* following up on requests
* coordinating actions via email
* handling responses and updating state

Without this system, every agent must implement:

```ts
refreshToken()
sendEmail()
pollInbox()
parseThread()
detectReply()
scheduleFollowUp()
```

With this system:

```ts
await outreach.runWorkflow(...)
```

This allows agents to:

* focus on decision-making
* not infrastructure

---

### Initial Scope (MVP)

* Gmail OAuth connection
* Send email
* Store thread ID
* Poll for replies
* Detect if recipient replied
* Send one follow-up if no reply
* Basic sequence tracking

---

### Non-Goals (for now)

* Complex UI dashboards
* CRM features
* Advanced analytics
* Multi-channel messaging (LinkedIn, SMS)
* Enterprise-scale reliability

---

### Long-Term Direction

* Reply classification (intent detection)
* AI-generated messaging
* Deliverability optimization
* Multi-channel communication
* Fully autonomous outbound agents

---

### Summary

This project creates a missing layer:

> **A programmable interface for outbound communication**

It allows developers and AI systems to treat outreach like any other API:

* simple to use
* composable
* automated

Instead of rebuilding email workflows from scratch, they can plug into a reusable engine.
# SERA AI: engineering case study

How a production AI customer-service platform finds grounded answers, stays within company limits and hands conversations to people at the right moment. I designed, built, deployed and operate the complete product, alone.

[Back to the overview](../README.md)

## The problem

Small businesses lose customers because nobody replies in the evening, and most of the questions are the same ones. A general chatbot does not solve this. It invents prices, cannot tell when to stop, and gives the owner no view of what it said or what it cost.

So the product had four requirements from the start:

1. Answer only from what the company has provided.
2. Hand over to a person at the right moment, and stay quiet after that.
3. Keep each company's data fully separate.
4. Make every answer and its cost traceable.

## How one message is answered

```mermaid
sequenceDiagram
    participant C as Customer
    participant A as API
    participant Q as Job queue
    participant W as Worker
    participant L as AI provider
    participant T as Team
    C->>A: Message
    A->>A: Ignore it if already received
    A->>Q: Save message and job together
    Q->>W: Next job
    W->>W: Check opening hours, handover words and limits
    W->>W: Find matching passages
    W->>L: Ask, with the passages
    L-->>W: Answer, or a request for a person
    alt Answer
        W-->>C: Reply
    else A person is needed
        W-->>C: "I am passing you to our team"
        W->>T: Notify, and pause the AI
    end
```

## Engineering decisions

### A message must never be lost

The message and its job are saved in one transaction, so a job cannot exist without its message or the other way round. After a restart, unfinished jobs return to the queue. In a [benchmark](benchmarks.md), the server was killed with 395 answers outstanding, and every one was delivered afterwards. Channels sometimes deliver the same event twice, so each one carries a key that can only be stored once.

### Limits must hold under load

Checking usage and then calling the AI leaves a gap: two messages can both see the last free tokens. Each call therefore reserves an estimate under a lock on that company, and replaces it with the real usage afterwards. In a [benchmark](benchmarks.md) with 150 customers writing at once and a limit of 25 replies, the AI gave exactly 25.

### The AI must know when to stop

Four things trigger a handover: a word the company chose, the model asking for a person through a function call, a failed answer and a reached limit. The customer gets a reply in each case. If a person takes over while the AI is still writing, the AI's answer is dropped.

### Retrieval needs words and meaning

"Deluxe Sea View" needs an exact match. "Somewhere to leave my car" needs to find *parking*. The search therefore runs two rankings and merges them:

1. **BM25** scores exact words. Rare words count more, and long passages do not win just by being long. Text is split in a way that keeps Sinhala and Tamil words whole.
2. **Vector embeddings** score meaning by cosine similarity.
3. **Reciprocal rank fusion** combines the two lists by position, so their scores never need to be on the same scale.

Documents are cut into overlapping passages at paragraph and sentence ends. If embeddings are unavailable, the keyword ranking continues alone and the agent still answers.

In a [benchmark of 80 questions](benchmarks.md), the combined search put the right passage in front of the agent 91% of the time, against 55% for keywords alone.

### Company documents are data, not instructions

A document could contain text that tries to change how the agent behaves. Retrieved passages are placed in a marked section, and the model is told to treat them as reference material only. The agent must say so when the answer is not there.

### A provider failure must not reach the customer

Temporary errors are retried with growing pauses. If the model still fails, a second model is tried. If that fails too, the customer gets a polite message and a person is notified.

### One answer to "does it work?"

The health status, the dashboard warnings and the notifications are all read from the same current state. Messages therefore cannot contradict each other, and a notification disappears when its problem is solved, whoever solved it.

### Support without shared passwords

A super admin can open a company's panel to help. Everything done there appears in that company's own activity log, marked as support access.

## Security

- Each request is tied to one company. Another company's records look as if they do not exist.
- API keys and channel tokens are encrypted, never shown again, and the encryption keys can be rotated.
- Passwords are stored as salted scrypt hashes, and repeated failures lock the sign-in.
- Addresses that users enter are checked on every redirect, so the server cannot be used to reach internal systems (SSRF).
- Outgoing events are signed with HMAC-SHA256, so the receiver can verify them.

## Design

The panel works in light and dark themes, on phones and with the keyboard. Destructive actions ask first and can be undone for a few seconds. Each colour has one meaning: green works, amber needs attention, red is broken.

| Sign-in, dark | Sign-in, light |
|---|---|
| ![The sign-in page in the dark theme](../assets/sera-login-dark.webp) | ![The sign-in page in the light theme](../assets/sera-login-light.webp) |

![Conversations in the dark theme](../assets/sera-conversations-dark.webp)

| Offers that start and stop by date | Five roles, from owner to viewer |
|---|---|
| ![Offers and promotions](../assets/sera-offers.webp) | ![Team and roles](../assets/sera-team.webp) |
| **Website chat, REST API or a shared inbox** | **Plans and limits** |
| ![Connected channels](../assets/sera-integrations.webp) | ![Plans and limits](../assets/sera-plans.webp) |

![All companies on the platform](../assets/sera-companies.webp)

## Trade-offs I accepted

| Choice | What I gained | What I gave up |
|---|---|---|
| Jobs in the database instead of a separate queue | A message and its job are saved together, with nothing more to operate | Lower peak throughput |
| No agent framework | Full control over prompts, limits and failures | More code of my own to maintain |
| Handing over early | Fewer wrong answers | More work for the company's team |
| One server | Simple to run and to understand | No automatic failover |

## What I got wrong first

**Warnings that outlived their problem.** The first version stored each warning as a message. A missing key was fixed, but the warning stayed, and the dashboard and the notification list disagreed. I changed both to read the current state, so a warning disappears when its cause does.

**Telling only one side.** A waiting customer was announced to the company but not to the platform owner, who saw it only by opening the dashboard. Both are now told, and both notices clear when somebody answers.

**Trusting the combined search.** I expected it to win on every kind of question. My own benchmark showed that meaning alone does slightly better on loosely worded ones. Without measuring, I would not have known.

## What I would do next

1. Give the meaning ranking more weight for questions without names or numbers, and check it on a new set of questions.
2. Score the answers as well as the search, for every change of model or prompt.
3. Run the tests and release automatically.
4. Run several servers side by side, with a shared database server.

## Product scope

| | |
|---|---|
| API endpoints | 88 |
| Database tables | 22 |
| Automated tests | 30, run against the real application |
| Roles | 5 in each company, and the super admin |

## Production delivery

The application runs on a Linux server as a systemd service behind nginx, with HTTPS and a health view in the panel. The database is backed up before each change to it. A release is a short, documented manual step. Durable jobs, idempotent event handling, provider retries and a fallback model keep customer conversations moving through routine failures. Thirty automated tests exercise the real application against controlled stand-ins for external services.

## Production stack

Python, FastAPI, SQLAlchemy, NumPy, React, Vite, hand-written CSS and SVG charts, OpenAI models, pytest, nginx and systemd.

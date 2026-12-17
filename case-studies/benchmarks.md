# SERA AI: benchmarks

Four questions a buyer or a reviewer should ask, answered by running the real application.

[Back to the overview](../README.md) · [Engineering case study](sera-ai.md)

## What was tested

- The application as it runs in production, started as its own process with an empty database.
- **Demo data:** a made-up hotel, with test customers created by a script.
- **A stand-in for the language model** that answers after 0.3 seconds. This measures the platform, not the model.
- Real embeddings from an open model (`bge-small-en-v1.5`). Production uses OpenAI embeddings, so its search figures will differ.
- One ordinary Windows PC, in December 2026. Each result comes from a single run.

These numbers say nothing about customer satisfaction or sales. They show how the system behaves under stress.

## 1. Does a crash lose messages?

400 customers wrote at the same time, and 100 of those messages were delivered twice, as messaging channels sometimes do. The server was killed after five answers and then started again.

| Measure | Result |
|---|---|
| Messages sent | 500, of which 100 were repeats |
| Repeats recognised | 100 |
| Answers outstanding when the server was killed | 395 |
| Customers who got exactly one answer | **400 of 400** |
| Customers without an answer | **0** |
| Customers answered twice | **0** |

## 2. Does a limit hold when everybody writes at once?

A company allowed 25 AI replies a day. 150 customers wrote at once.

| Measure | Result |
|---|---|
| AI replies given | **25** |
| Customers handed to a person | 125 |
| Customers who got no reply at all | **0** |

## 3. Does the agent find the right information?

40 short documents and 80 questions, written before the first run and not changed afterwards. Half use the document's own words ("How much is the Deluxe Sea View Room?"). Half are phrased as a guest might say it ("I want to wake up looking at the waves, what do you have?").

The figure is how often the right document was among the five passages that the agent reads.

| Search | Document's words | Guest's words | All 80 |
|---|---|---|---|
| Keywords only | 40 of 40 | 4 of 40 | 55% |
| Meaning only | 40 of 40 | 35 of 40 | 94% |
| **Combined, as in the product** | 40 of 40 | 33 of 40 | **91%** |

**What I learned.** Combining the two is far better than keywords alone, and it keeps working if embeddings fail. On this set, however, meaning alone did slightly better. Common words in a loose question pull the wrong documents up the keyword list. The right document was also the first result less often: 63% for the combined search against 78% for meaning alone.

The next step is to give meaning more weight when a question contains no names or numbers, and to confirm it on new questions, not on these 80.

## 4. How much time does the platform add?

100 messages, one after another. The time the model took is subtracted. What remains covers receiving, queueing, the knowledge search and sending.

| Measure | Result |
|---|---|
| Typical (median) | **0.26 seconds** |
| 95 of 100 were faster than | 0.28 seconds |

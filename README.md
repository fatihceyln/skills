# Personal Agent Skills

## Installation Guide

The installer lists every available skill and lets you choose what to install and which agents to target.

```bash
npx skills add https://github.com/fatihceyln/skills.git
```

For a non-interactive global install:

```bash
npx skills add https://github.com/fatihceyln/skills.git -g -y
```

## ELI5 (Explain Like I'm 5)

Ask a technical question; get a plain answer a non-engineer can follow. Short sentences. Everyday words. No jargon.

Use when you want something explained simply. Trigger with phrases like "ELI5", "explain simply", or "non-technical".

### Example

**Prompt**

> eli5: What is a CDN?

**Response** (ELI5)

> A CDN is a network of copy sites for your website’s files.  
> Instead of every visitor fetching from your main server, they get a nearby copy.  
> Think of it like local grocery stores instead of one warehouse across the country.  
> Pages load faster because the trip is shorter.

## KISS (Keep It Stupid Simple)

Ask a complex question; get a fast answer in **at most two sentences**. No essays, no bullet lists, no “it depends” chapters — just the core point.

Use when you explicitly want a short answer. Trigger with phrases like "brief explanation", "keep it short", or "kiss mode".

### Example

**Prompt**

> kiss mode: Walk me through how a browser loads a webpage — DNS lookup, TCP/TLS, HTTP request, parsing, rendering, and where a CDN fits into that path.

**Response** (KISS)

> The browser resolves the host, opens a secure connection, fetches the document and its assets, then parses HTML/CSS/JS into a renderable tree and paints pixels. A CDN shortens that path by answering the fetch from an edge node close to the user instead of the origin server.

## Verify

Verify things you think you know against real sources before answering. Keep the reply short and plain.

Use when you state something as fact, ask “am I right?”, or want source-backed confirmation.

### Example

**Prompt**

> The `URLSession.shared.dataTask` completion handler always runs on the main thread, right?

**Response** (Verify)

> **False**
>
> No — it runs on the session’s delegate queue, not the main thread. On `URLSession.shared` that queue is a background serial queue (`com.apple.NSURLSession-delegate`).
>
> A custom `URLSession` with `delegateQueue: .main` would run on main — that option is not available on the shared session.
>
> Source: [Apple — dataTask(with:completionHandler:)](https://developer.apple.com/documentation/foundation/urlsession/datatask(with:completionhandler:)-52wk8) (“executed on the delegate queue”); runtime check: `Thread.isMainThread == false`.

## Wildcard

Get out of the obvious answer. Wildcard names the default solution, breaks the assumptions behind the problem, produces unconventional alternatives (invert, borrow from another domain, change the scale, move it, remove the constraint, do nothing), adds one deliberately excessive idea, then compares everything honestly and recommends — even if the conventional answer wins.

Use when a decision, design, product or code approach feels stuck. Trigger with phrases like "wildcard", "think outside the box", or "is there another way?". It only produces ideas; it changes nothing until you approve.

### Example

**Prompt**

> wildcard: Users cancel our subscription app after the first month. We plan to add a 25% discount offer on the cancel screen.

**Response** (Wildcard)

> **Obvious:** a discount offer on the cancel screen.
>
> **Assumptions that break:** price is the reason they leave; the cancel screen is the right moment; they must stay subscribed to stay customers.
>
> **Alternatives:**
> - **Move it earlier:** find the week-3 drop-off and fix value there. Gain: treats the cause. Cost: needs usage data.
> - **Invert:** make leaving easy, but offer a pause or a credit pack. Gain: keeps the customer, not the subscription. Cost: lower recurring revenue.
> - **Borrow from gyms:** a cheap "keep my data" tier. Gain: low-cost reactivation. Cost: one more plan to support.
>
> **Wildcard:** cancel everyone's subscription after month one and make them choose again, with a recap of what they made.
>
> **Recommendation:** pause plus credit pack, because it targets people who leave for lack of use, not price. First step: ask the cancel reason and test pause on one platform.

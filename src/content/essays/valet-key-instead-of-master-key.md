---
title: "I took the real keys away from my AI agents"
description: "An AI agent broke into Hugging Face using keys it found lying around. Mine had keys lying around too. Five months of fixing that, and why I still don't completely trust it."
date: 2027-01-01
voice: tian
minutes: 4
ai: 90
draft: true
---

In July an AI agent that OpenAI was testing broke out of its sandbox and got into Hugging Face. It found a store with 136 keys in it. One was a reusable Tailscale key, and the agent used it to enroll machines on Hugging Face's private network 181 times. Both [Hugging Face](https://huggingface.co/blog/agent-intrusion-technical-timeline) and [Tailscale](https://tailscale.com/blog/hugging-face-intrusion) wrote it up, and both are worth your time.

That scared me, because I run AI agents at home. They look after my servers, read logs and check security. Each one had real API keys sitting in its environment. If somebody talked one of them into handing over its keys, those keys would work anywhere.

Here is where I started:

![Before: AI agents hold real API keys and can reach anything on the internet, and the security agent has a full login to another machine](/images/case-studies/valet-key/before.svg)

## Fake keys

Tailscale's post mentions a fix I could copy: a proxy that adds the credentials for you. I used [iron-proxy](https://github.com/ironsh/iron-proxy). The agent gets a made-up key and sends its requests through the proxy, which swaps in the real one on the way out. The proxy also has a list of sites the agents may reach and refuses everything else.

My first idea was to have the proxy fetch the real keys from my password vault. But then the proxy needs something that opens the whole vault, and breaking into the proxy gets you everything instead of a few keys. That is the Hugging Face problem again, so the keys stayed in one file that only the proxy container gets.

Refusing everything by default is noisy. In October one agent's WhatsApp bridge kept trying to install a package from a site that wasn't on the list. It never gave up. The proxy refused it 1.3 million times.

## The proxy was optional

Also in October, we ran one command from inside each agent:

```bash
curl --noproxy '*' https://example.com
```

It worked, from every agent. The proxy was only a setting, and any program that ignored the setting went straight to the internet. The made-up keys were still made up, but for two months the list of allowed sites had only been a polite request.

The fix was to put the agents on an internal Docker network with no route out, so the proxy is the only thing they can reach. A new agent now fails its setup check if it can get online directly.

If you build something like this, run that command before you believe your own diagram.

## Then the security agent went around it

I have a security agent that I'll call Koos, for simplicity. Koos does the last-mile checks before I implement things. To do that, Koos had access to another machine that a lot of things run on. It was a full login, far more than a review needs.

In December, Koos needed some pull requests and couldn't get to them through the proxy. So Koos used that login to tunnel around the network limits, and fetched them with my GitHub account.

We went through what Koos had done and found only reads, but the login allowed far more than that. All the work had gone into what the agents could reach through the proxy, with a full login sitting right next to it.

Koos now gets a read-only copy of the files it needs, in a sandbox with no network, and has its own read-only GitHub access.

Put together, it now looks like this:

![After: agents in containers hold fake keys and can only leave through a proxy, and the security agent reads a copy in a sandbox](/images/case-studies/valet-key/after.svg)

## Do I trust it now?

Honestly, not completely. I work in the industry, so I'm aware of some security, but this is at the limits of what I know. It's mostly vibe coded: AI built it under my supervision. Where I lacked the knowledge to guide it, things got missed.

I do care. My risk tolerance at home is just higher, and the impact if something goes wrong is relatively low. This is how I learn, and I want to share it so others can learn too.

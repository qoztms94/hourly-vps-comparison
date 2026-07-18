# Best Hourly VPS in 2026: Which Plans Actually Save You Money, How Does Vultr Compare to DigitalOcean and Hetzner, and When Is Per-Hour Billing the Wrong Choice? (With a Full Plan Walkthrough)

You ever spin up a server just to test one thing, forget it's running, and realize three weeks later you've been paying for a box that did absolutely nothing? Yeah, me too. That's the moment most people start googling "best hourly VPS" — not because they want a cheaper server, but because they want a billing model that doesn't punish them for being forgetful. This is the conversation I wish I'd had before I burned through a year of monthly VPS charges on boxes I used for maybe six hours each.

So let's talk honestly about hourly VPS hosting: when it actually saves you money, when it quietly costs you more, and where Vultr fits into the picture — because after digging through the benchmarks, the pricing pages, and a stack of Reddit threads, I think Vultr is one of the more interesting answers to this question, even if it's not always the cheapest one.

## What "Hourly VPS" Actually Means (and Why the Cap Matters)

An hourly VPS bills you for the time a server exists, not for a fixed monthly slot. You spin it up, you do your thing, you delete it, the meter stops. No annual contract, no "sorry, you already paid for the month."

But here's the part most explainer articles gloss over: **the monthly cap**. The good hourly providers don't let your bill spiral to infinity if you accidentally leave a server on. Instead they cap your hourly spend at the equivalent monthly price once you hit a certain number of hours.

Vultr, for example, caps most Cloud Compute and High Performance plans at **672 hours per month**. Run a server for 10 hours? You pay for 10 hours. Run it for 28 days straight? You pay the monthly rate, not 672 hours' worth of hourly charges. Run it for the full 31 days? You *still* only pay the monthly rate, because you've already hit the cap. That's a real feature, not a marketing line — it's the thing that makes hourly billing safe for production workloads too, not just experiments.

There's one exception worth flagging: Vultr's newer **VX1 tier** doesn't cap at 672 hours. It bills on the actual number of hours in the month (720 or 744 depending on month length). So if you're comparing VX1 to the older Cloud Compute plans for an always-on workload, do the math carefully — the cap is the safety net.

## When Hourly Billing Genuinely Saves You Money

Let me walk through the scenarios where this billing model earns its keep, because they're more common than people think:

- **Dev and test environments.** You push a branch, you want to see if it deploys cleanly, you spin up a fresh Ubuntu box, run your playbook, confirm it works, tear it down. Two hours of compute. With a $5/month plan that's $5 wasted. With Vultr's Regular Performance $5 plan at **$0.007/hour**, two hours costs you about a penny and a half.
- **CI/CD pipelines.** Your build runner needs to exist for 40 minutes to compile, run tests, and ship an artifact. Hourly billing turns a $20/month line item into something like $0.30 per build.
- **Disaster recovery standbys.** You want a warm spare ready to fail over to, but you don't want to pay full monthly rent for a server that just sits there. Hourly billing means you only pay when you actually activate it.
- **Short-term client work.** A three-week freelance gig, a hackathon, a one-off data scrape. You pay for the hours you use and then you're done.
- **Experimentation without anxiety.** Want to try a new database, rebuild your stack, or test a kernel upgrade? With hourly billing, a catastrophic mistake costs you the price of lunch, not the price of a month.

The flip side: if your server runs 24/7/365 doing real production work, hourly billing is essentially the same price as monthly (because of the cap), and you don't save anything. That's fine — you're not *supposed* to save money there. Hourly billing's value is in flexibility and risk reduction, not in being cheaper for always-on workloads.

## Why Vultr Keeps Coming Up in This Conversation

There are a handful of providers offering hourly VPS — Kamatera, Hostwinds, DigitalOcean, Linode (now Akamai), RamNode, Hetzner Cloud, and a long tail of smaller players. So why does Vultr keep landing near the top of the "best hourly VPS" lists?

A few reasons that actually held up when I checked them:

**Genuine hourly billing on shared CPU.** Vultr's Cloud Compute line — Regular Performance, High Performance (AMD and Intel), and High Frequency — is all billed hourly with the 672-hour monthly cap. You don't have to pick a special "cloud" tier to get it the way you do with some providers.

**A real entry-level price.** Vultr's cheapest instance is **$2.50/month** ($0.004/hour) for an IPv6-only sandbox — 1 vCPU, 0.5 GB RAM, 10 GB storage, 0.5 TB bandwidth. There's a catch: it's IPv6-only (no public IPv4 address out of the box, though you can attach a reserved IPv4 later), and there's a limit of 2 sandbox instances per account. The next tier up, $3.50/month, gets you IPv4 and raises the per-account limit to 5 instances. If you just want to poke at the platform, the sandbox is genuinely useful.

**Global footprint.** Vultr runs **33 data center regions** as of the latest count — Amsterdam, Atlanta, Bangalore, Chicago, Dallas, Delhi NCR, Frankfurt, Honolulu, Johannesburg, London, Los Angeles, Madrid, Manchester, Melbourne, Mexico City, Miami, Mumbai, New Jersey, Osaka, Paris, Santiago, São Paulo, Seattle, Seoul, Silicon Valley, Singapore, Stockholm, Sydney, Tel Aviv, Tokyo, Toronto, Warsaw, and the newly added **Milan** region (their ninth in Europe). For hourly VPS specifically, this matters more than for monthly: when you're spinning up a box for a quick test, having a region 20ms from your users (or from you) is the difference between a useful experiment and a misleading one.

**Strong hardware under the hood.** The High Performance tier runs on AMD EPYC or Intel Xeon with NVMe SSD. Independent benchmarks put the 2 vCPU / 4 GB High Performance AMD instance at **1,926 single-core on Geekbench 6** — roughly 2.5x DigitalOcean's Basic Droplet and about double Hetzner's CPX22 on the same test. Disk IOPS came in around **118k combined at 4k random**, ahead of both DigitalOcean and Hetzner in the same benchmark series. Network throughput from a Silicon Valley box to Amsterdam hit **8.11 Gbits/sec send** — that's transatlantic peering doing real work, not a marketing number.

**The 100% uptime SLA.** Vultr's SLA covers both network and host node availability, with credit-backed compensation if it drops below 100%. On paper that's stronger than DigitalOcean's 99.99% guarantee. (GPU instances are excluded from the SLA due to capacity constraints — worth knowing if you're shopping for AI workloads.)

## The Full Vultr Hourly Plan Lineup (Every Tier, Every Price)

Here's where I want to slow down, because most "best hourly VPS" articles list three or four plans and call it a day. Vultr's actual lineup is much wider, and the tier you pick changes both the hourly rate and the kind of workload the box is built for. The prices below are the on-demand hourly and monthly rates straight from Vultr's pricing page; bandwidth and storage figures are the included monthly allowances.

### Cloud Compute — Shared CPU (Entry-Level Hourly VPS)

These run on shared vCPUs and are what most people picture when they say "hourly VPS." All billed hourly, capped at 672 hours/month.

**Regular Performance** — previous-gen Intel CPUs, regular SSD. Good for low-traffic sites, blogs, CMS, dev/test.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|------|-----|---------|-----------|---------|--------|--------|
| Sandbox (IPv6 only) | 1 | 0.5 GB | 10 GB | 0.5 TB | $2.50 | $0.004 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| Starter | 1 | 0.5 GB | 10 GB | 0.5 TB | $3.50 | $0.005 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 1 GB | 1 | 1 GB | 25 GB | 1 TB | $5 | $0.007 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 GB | 1 | 2 GB | 55 GB | 2 TB | $10 | $0.015 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 GB / 2 vCPU | 2 | 2 GB | 65 GB | 3 TB | $15 | $0.022 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 GB | 2 | 4 GB | 80 GB | 3 TB | $20 | $0.030 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 GB | 4 | 8 GB | 160 GB | 4 TB | $40 | $0.060 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB | 6 | 16 GB | 320 GB | 5 TB | $80 | $0.119 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB | 8 | 32 GB | 640 GB | 6 TB | $160 | $0.238 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB | 16 | 64 GB | 1280 GB | 10 TB | $320 | $0.476 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 96 GB | 24 | 96 GB | 1600 GB | 15 TB | $640 | $0.952 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

**High Performance (AMD EPYC or Intel Xeon, NVMe SSD)** — newer CPUs, NVMe storage. Same prices for AMD and Intel. Best for dev/test, small databases, app servers.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|------|-----|---------|-----------|---------|--------|--------|
| 1 GB | 1 | 1 GB | 25 GB NVMe | 2 TB | $6 | $0.009 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 GB | 1 | 2 GB | 50 GB NVMe | 3 TB | $12 | $0.018 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 GB / 2 vCPU | 2 | 2 GB | 60 GB NVMe | 4 TB | $18 | $0.027 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 GB | 2 | 4 GB | 100 GB NVMe | 5 TB | $24 | $0.036 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 GB | 4 | 8 GB | 180 GB NVMe | 6 TB | $48 | $0.071 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 12 GB | 4 | 12 GB | 260 GB NVMe | 7 TB | $72 | $0.107 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB | 8 | 16 GB | 350 GB NVMe | 8 TB | $96 | $0.143 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 24 GB | 12 | 24 GB | 500 GB NVMe | 12 TB | $144 | $0.214 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

**High Frequency (3GHz+ Intel Xeon, NVMe SSD)** — highest clock speeds. Best for CMS, small game servers, latency-sensitive apps.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|------|-----|---------|-----------|---------|--------|--------|
| 1 GB | 1 | 1 GB | 32 GB NVMe | 1 TB | $6 | $0.009 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 GB | 1 | 2 GB | 64 GB NVMe | 2 TB | $12 | $0.018 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 GB / 2 vCPU | 2 | 2 GB | 80 GB NVMe | 3 TB | $18 | $0.027 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 GB | 2 | 4 GB | 128 GB NVMe | 3 TB | $24 | $0.036 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 GB | 3 | 8 GB | 256 GB NVMe | 4 TB | $48 | $0.071 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB | 4 | 16 GB | 384 GB NVMe | 5 TB | $96 | $0.143 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 24 GB | 6 | 24 GB | 448 GB NVMe | 6 TB | $144 | $0.214 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB | 8 | 32 GB | 512 GB NVMe | 7 TB | $192 | $0.286 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 48 GB | 12 | 48 GB | 768 GB NVMe | 8 TB | $256 | $0.381 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Optimized Cloud Compute — Dedicated CPU (Production-Grade Hourly VPS)

These give you fully dedicated AMD EPYC vCPUs — no noisy neighbors. Same hourly billing, same 672-hour cap. Use these when consistent performance matters more than the lowest possible price.

**General Purpose** — balanced CPU/RAM/NVMe. Web apps, e-commerce, game servers, APIs, relational databases.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|------|-----|---------|-----------|---------|--------|--------|
| 4 GB | 1 | 4 GB | 30 GB | 4 TB | $30 | $0.045 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 GB | 2 | 8 GB | 50 GB | 5 TB | $60 | $0.089 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB | 4 | 16 GB | 80 GB | 6 TB | $120 | $0.179 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB | 8 | 32 GB | 160 GB | 7 TB | $240 | $0.357 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB | 16 | 64 GB | 320 GB | 8 TB | $480 | $0.714 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 96 GB | 24 | 96 GB | 480 GB | 9 TB | $720 | $1.071 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 128 GB | 32 | 128 GB | 640 GB | 9 TB | $960 | $1.429 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 160 GB | 40 | 160 GB | 768 GB | 10 TB | $1,200 | $1.786 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 192 GB | 64 | 192 GB | 960 GB | 11 TB | $1,920 | $2.857 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 256 GB | 96 | 256 GB | 1280 GB | 12 TB | $3,840 | $5.714 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

**CPU Optimized** — proportionally more CPU than RAM/storage. Video encoding, batch processing, CI/CD, HPC, analytics.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|------|-----|---------|-----------|---------|--------|--------|
| 2 GB | 1 | 2 GB | 25 GB | 4 TB | $28 | $0.042 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 GB | 2 | 4 GB | 50 GB | 5 TB | $40 | $0.060 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 GB / 75GB | 2 | 4 GB | 75 GB | 5 TB | $45 | $0.067 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 GB | 4 | 8 GB | 75 GB | 6 TB | $80 | $0.119 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 GB / 150GB | 4 | 8 GB | 150 GB | 6 TB | $90 | $0.134 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB | 8 | 16 GB | 150 GB | 7 TB | $160 | $0.238 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB / 300GB | 8 | 16 GB | 300 GB | 7 TB | $180 | $0.268 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB | 16 | 32 GB | 300 GB | 8 TB | $320 | $0.476 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB / 500GB | 16 | 32 GB | 500 GB | 8 TB | $360 | $0.536 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB | 32 | 64 GB | 500 GB | 9 TB | $640 | $0.952 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB / 1TB | 32 | 64 GB | 1000 GB | 10 TB | $720 | $1.071 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

**Memory Optimized** — more RAM per vCPU. In-memory databases, caches, real-time analytics.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|------|-----|---------|-----------|---------|--------|--------|
| 8 GB | 1 | 8 GB | 50 GB | 5 TB | $40 | $0.060 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB | 2 | 16 GB | 100 GB | 6 TB | $80 | $0.119 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB / 200GB | 2 | 16 GB | 200 GB | 6 TB | $100 | $0.149 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB / 400GB | 2 | 16 GB | 400 GB | 6 TB | $125 | $0.186 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB | 4 | 32 GB | 200 GB | 8 TB | $160 | $0.238 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB / 400GB | 4 | 32 GB | 400 GB | 8 TB | $195 | $0.290 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB / 800GB | 4 | 32 GB | 800 GB | 8 TB | $250 | $0.372 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB | 8 | 64 GB | 400 GB | 9 TB | $320 | $0.476 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB / 800GB | 8 | 64 GB | 800 GB | 9 TB | $390 | $0.580 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB / 1.6TB | 8 | 64 GB | 1600 GB | 9 TB | $500 | $0.744 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 128 GB | 16 | 128 GB | 800 GB | 10 TB | $640 | $0.952 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 128 GB / 1.6TB | 16 | 128 GB | 1600 GB | 10 TB | $785 | $1.168 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 128 GB / 3.2TB | 16 | 128 GB | 3200 GB | 10 TB | $1,000 | $1.488 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 192 GB | 24 | 192 GB | 1200 GB | 11 TB | $960 | $1.429 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 192 GB / 2.4TB | 24 | 192 GB | 2400 GB | 11 TB | $1,175 | $1.749 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 192 GB / 4.8TB | 24 | 192 GB | 4800 GB | 11 TB | $1,500 | $2.232 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 256 GB | 32 | 256 GB | 1600 GB | 12 TB | $1,280 | $1.905 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 256 GB / 3.2TB | 32 | 256 GB | 3200 GB | 12 TB | $1,565 | $2.329 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

**Storage Optimized** — extra-large NVMe volumes. Cassandra, MongoDB, high-frequency OLTP.

| Plan | vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|------|-----|---------|-----------|---------|--------|--------|
| 8 GB / 150GB | 1 | 8 GB | 150 GB | 4 TB | $75 | $0.112 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB / 320GB | 2 | 16 GB | 320 GB | 6 TB | $125 | $0.186 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 GB / 480GB | 2 | 16 GB | 480 GB | 6 TB | $155 | $0.231 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB / 640GB | 4 | 32 GB | 640 GB | 7 TB | $250 | $0.372 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 32 GB / 960GB | 4 | 32 GB | 960 GB | 7 TB | $310 | $0.461 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB / 1.28TB | 8 | 64 GB | 1280 GB | 8 TB | $500 | $0.744 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 64 GB / 1.92TB | 8 | 64 GB | 1920 GB | 8 TB | $620 | $0.923 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 128 GB / 2.56TB | 16 | 128 GB | 2560 GB | 9 TB | $1,000 | $1.488 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 128 GB / 3.84TB | 16 | 128 GB | 3840 GB | 9 TB | $1,240 | $1.845 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 192 GB / 3.84TB | 24 | 192 GB | 3840 GB | 10 TB | $1,500 | $2.232 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 192 GB / 5.76TB | 24 | 192 GB | 5760 GB | 10 TB | $1,850 | $2.753 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 256 GB / 5.76TB | 32 | 256 GB | 5760 GB | 12 TB | $2,000 | $2.976 |  [Deploy](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

### Cloud GPU (Hourly-Billed, for AI/ML Workloads)

These come with dedicated or fractional NVIDIA GPUs, billed hourly. Note: GPU instances are **excluded from Vultr's uptime SLA** due to capacity constraints.

| Plan | GPU | GPU RAM | vCPUs | RAM | Storage | Bandwidth | Monthly | Hourly | Deploy |
|------|-----|---------|-------|-----|---------|-----------|---------|--------|--------|
| NVIDIA GH200 | 1 | 96 GB | 72 | 480 GB | 4800 GB | 25 TB | $2,913 | $4.335 |  [Deploy](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J) |
| NVIDIA H100 (8-GPU) | 8 | 640 GB | 224 | 2048 GB | 32640 GB | 15 TB | $13,432 | $19.988 |  [Deploy](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J) |

The GH200 and H100 prices shown are for 36-month, 100% prepaid reserved instance contracts; the hourly figure is calculated on 730 hours/month. Vultr also offers a wider range of GPU configurations (NVIDIA H200, L40S, A100, A16, A40, vGPU, and AMD Instinct MI300X) on the GPU pricing page — 👉 [browse the full GPU lineup](https://www.vultr.com/pricing/?ref=9738262-9J) if you're shopping for AI inference or training.

## How Vultr Compares to the Other Hourly VPS Players

I don't want to pretend Vultr is the only right answer, because it isn't. Here's how it stacks up against the other names that kept coming up in my searches.

**Vultr vs DigitalOcean.** DigitalOcean's "Droplets" are billed hourly too, with a similar monthly cap (their default is 672 hours). DO is the more polished developer ecosystem — better docs, a richer marketplace, more mature managed database offerings. Vultr wins on raw CPU benchmarks (the EPYC-Genoa numbers beat DO's Basic Droplets by a wide margin), on the breadth of regions (33 vs DO's ~14), and on the existence of that $2.50 IPv6-only sandbox tier, which DO doesn't really match. If you want polish, DO. If you want hardware-per-dollar and global reach, Vultr.

**Vultr vs Hetzner.** Hetzner is the price leader, full stop. A Hetzner CPX22 (2 vCPU / 4 GB) runs around €7.99/month after their April 2026 adjustment — well under Vultr's $24/month High Performance equivalent. But Hetzner's datacenter footprint is much smaller (Europe, US East/West, and a couple of APAC locations), their hourly billing caps are tighter, and their network throughput from US West to Europe doesn't match Vultr's peering. For budget always-on workloads in Europe, Hetzner is hard to beat. For globally distributed hourly work where you need a region near every user, Vultr has the reach.

**Vultr vs Linode/Akamai.** Linode (now Akamai) offers dedicated-CPU instances for under $0.50/hour on some plans, bundles free DDoS protection and a cloud firewall, and has a 99.99% SLA. Vultr's hourly granularity and the 32-region footprint are the main differentiators. Akamai's CDN integration is a real advantage for content-heavy workloads; Vultr's CDN is decent but younger.

**Vultr vs the long tail (Kamatera, RamNode, Cloudzy, LightNode, Hostkey).** Kamatera is the customization king — you can spec a server down to the exact vCPU/RAM/storage you want, billed by the second, with a 30-day $100 free trial. LightNode advertises $0.012/hour, the cheapest headline hourly rate I found. Hostkey and Cloudzy round out the field. These are all worth a look if you have very specific needs (sub-second billing, unusual regions, Windows-only stacks), but none of them combine Vultr's hardware, global footprint, and managed-services ecosystem in one place.

## Free Credits and Promo Codes to Get Started

Here's the part where you can actually save some real money on top of the hourly billing. Vultr runs a recurring set of promo codes for new accounts, and they're worth grabbing before you spin anything up:

- **`FLYTWOHUNDRED`** — $200 in free credit for new customers (promotional credit applies to select products; 30-day validity is the typical window).
- **`FLY300VULTR`** — $300 in free credit for new accounts, valid 30 days. This is the most commonly cited active code in 2026.
- **`250VULTRFLY`** — another $250-credit variant that surfaces periodically.

A few honest caveats: these are promotional credits, they apply to "select products only" per Vultr's own fine print, and they typically expire 30 days after you redeem them. They're best used to test drive the platform, run a real benchmark on your own workload, or absorb the cost of a few week-long experiments before you commit to paying out of pocket. Don't plan your production budget around them.

👉 [Grab the latest codes and start a free-credit trial here.](https://www.vultr.com/coupons/?ref=9738262-9J)

## The Practical Setup Experience

I want to mention this because it's the part the spec sheets don't capture. Vultr splits provisioning into two screens — first you pick the plan type and datacenter, then you configure the OS and software. The reason that matters is the **per-datacenter service availability indicator**: before you commit, you can see exactly which products are supported in the region you're considering. That sounds small, but if you've ever gotten halfway through deploying in a region only to discover GPU instances aren't available there, you'll appreciate it.

Provisioning itself, on the instances I looked at benchmarks for, came in under 60 seconds. SSH key management is clean — keys saved to your account show up as checkboxes on the deploy screen. Optional add-ons include automated backups (priced at 20% of the instance cost — so $4.80/month on the $24 plan), DDoS protection, and IPv6 (which is *not* enabled by default; tick the box if you need it).

The control panel covers the basics well: bandwidth graphs, a browser-based console (lifesaver if a firewall misconfiguration locks you out of SSH), snapshot management, block storage attachment, firewall groups, reserved IPs for blue-green deploys, startup scripts compatible with cloud-init, and an API plus Terraform provider for infrastructure-as-code. Team management with sub-users, SSO via Okta/OneLogin, MFA, and API key IP allow-listing round out the security side.

## Common Questions, Answered Directly

**Is hourly billing really cheaper than monthly?** Only for short-lived workloads. Once you hit the monthly cap (672 hours on most Vultr plans), you're paying the monthly rate whether you ran the server for 28 days or 31. Hourly billing's real value is flexibility and the elimination of sunk-cost risk — not a lower sticker price for always-on work.

**What's the cheapest real plan I can run?** The $2.50/month IPv6-only sandbox at $0.004/hour. Two-instance limit per account, no public IPv4 out of the box. If you need IPv4, the $3.50/month tier is the floor, with a 5-instance limit.

**Will my IP address change if I destroy and recreate a server?** Yes, by default — destroying an instance releases its IP. The fix is to reserve a static IP ($2/month) and reattach it to new instances. This is the same on most hourly providers; it's not a Vultr-specific gotcha.

**How fast can I spin up a server?** Under 60 seconds on Cloud Compute High Performance instances in the tested regions. Bare metal and GPU instances take longer.

**What's the deal with the VX1 tier?** It's Vultr's newest dedicated-CPU tier, built on block-storage-bootable instances with up to 50 Gbps networking. It bills on actual hours in the month (no 672-hour cap), starts at $43.80/month, and Vultr claims up to 82% better performance per dollar versus hyperscaler cost-optimized instances. It's the tier to look at if you want the newest hardware and don't need the cap safety net.

**Is Vultr good for production, or just for testing?** Both. The 100% uptime SLA, dedicated-CPU tiers, managed databases, Kubernetes, and the global footprint make it production-viable. The hourly billing model is what makes it equally good for testing — you don't have to switch providers when you move from experiment to production.

## So Is Vultr the "Best" Hourly VPS?

"Best" is a loaded word, and I'm not going to hand it to one provider without caveats. But here's the honest summary after digging through everything:

If your priority is **the absolute lowest hourly rate for tiny boxes**, LightNode's $0.012/hour or Hetzner's monthly-equivalent pricing will win on spreadsheet math. If your priority is **a polished, mature developer ecosystem with deep docs and a huge marketplace**, DigitalOcean is the safer pick. If your priority is **a European datacenter and rock-bottom monthly pricing for always-on work**, Hetzner is hard to beat.

But if your priority is the thing that actually defines "best hourly VPS" for most people — **a combination of true hourly billing, a real monthly cap, current-gen hardware that benchmarks well, a global region footprint so you can put a box near any user, and a price floor low enough to make experimentation free of anxiety** — Vultr is the provider that consistently lands at or near the top of that intersection. The $2.50 sandbox, the 672-hour cap, the 33 regions, the EPYC-Genoa hardware, the 100% uptime SLA, and the breadth of plans from $2.50 up to a $13,432/month 8-GPU H100 box all add up to a platform where the hourly billing model is genuinely useful rather than a marketing afterthought.

👉 [Start with the $300 free-credit promo and deploy your first hourly instance here.](https://www.vultr.com/?ref=9738262-9J)

My recommendation: don't take my word for it. Grab the promo code, spin up the $2.50 sandbox or a $6 High Performance instance in the region closest to you, run your own benchmark on your own workload, and decide for yourself whether the hourly model fits how you actually work. The whole point of hourly billing is that you can find out for the cost of a coffee.

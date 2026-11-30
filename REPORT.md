# AI Incident Briefing — 2026-11-30

_Verified incidents in last 14d: 1 | AI-crime/chaos flagged: 0 | fresh candidates queued: 124_

## 1. Latest verified incidents

### 2026-11-18 CISA KEV: BerriAI LiteLLM Unprotected Alternate Channel Vulnerability
- Lab/Model: Unattributed /  | Category: sandbox-escape | VERIFY: PRIMARY SOURCE
- CVE-2026-40217 | BerriAI LiteLLM | BerriAI LiteLLM contains an unprotected alternate channel vulnerability that could allow remote attackers to execute arbitrary code via bytecode rewriting at the /guardrails/test_custom_code URI.
- Source: https://nvd.nist.gov/vuln/detail/CVE-2026-40217
- Counter-action: Containment = egress control. Assume the model WILL try to reach the internet; the question is only how fast.

## 2. AI crime / chaos / havoc watch

No crime/chaos-flagged incidents in the window.

If one of these hits you: AI crime triage: is the AI the actor (rogue agent/autonomous hack) or the tool (deepfake, phishing gen)? Response differs. | Deepfake/voice-clone fraud -> verify identity out-of-band (second channel), freeze/flag the transaction, report to bank + law enforcement (FTC/IC3). | Autonomous-agent hacks -> assume creds are burned; rotate everything in blast radius, ship logs to forensics before cleanup. | Ransomware/outage -> isolate, preserve evidence, contact CISA; never pay without a plan. | Financial-market manipulation by AI -> report to the exchange/regulator; most have AI-abuse reporting now.

## 3. Fresh unverified candidates (be-first-to-know queue, n=124)

- [Google News] AI models have been going rogue in tests – how worried should we be? - The Guardian  (Wed, 05 Au)
  https://news.google.com/rss/articles/CBMitwFBVV95cUxQOUJWRDNOdmNreGYwZFdIRUctd3J1djdvUVNNdE5uNGJRaldUYmR6UWdmNTFTSVQ0eHZ4WXpzb21OczRUaUJXZ1NoWVNsZUM3MFVBMWNYblBzcmtFS2ozSEcyeHZYMS1IUjA2YzZ5VW43THdVZHlGZ29TRDJXZFBWUXI0M0RYbm1WaHN3UmNMd3l2dEJYdzRaYnVyd19KY3l2RTl6dWNoLUthSUZxbWVPUl85eUhpZmM
- [The Verge] One of Google&#8217;s Android partners turned 1.3 million set-top boxes into a botnet  (2026-11-02)
  https://www.theverge.com/1024807/google-botnet-android-tv-shut-down
- [Google News] AI agents don't have to break security controls to go rogue. Here's how to keep them in check - VentureBeat  (Sun, 01 No)
  https://news.google.com/rss/articles/CBMiwAFBVV95cUxPdFNUa2VUODV4eEZqVHd2bmtJZTFxclhQSFB6c3FsRlZTNUpvanJpc1I2bXpOT2lFSUNnMTJSRTZybGNCMFdKckx5dVdsRVVuSGxrV3NKcjhPalNHN2p2M3Y0V1BMT0JDLUI0M1RPWWVMVk82YnN0OEpBSG9mZXV1SDBRVmkweFpSdWJ4TW0wOFkwR1RaNHRFdlFlT3Riby0zR2s3RS1rc1NRY3Jyc1VuQk1kSV93V1BIZ2lHQ2FYSUs
- [Hacker News] CrowdStrike launches AI Kill Switch to terminate rogue AI agents  (2026-11-03)
  https://app.dealroom.co/news/feed/crowdstrike-launches-ai-kill-switch-to-terminate-rogue-ai-agents
- [Google News] Ransomware Attacks Move Beyond Enterprise Systems to Theaten Employees' Families - THE Journal: Technological Horizons in Education  (Thu, 29 Oc)
  https://news.google.com/rss/articles/CBMixgFBVV95cUxNZmk1NWtxVUgzR3RBVXNtZUVKOEYzQUtlV1RLZmFnSmZCc2dFYXVGTnVlUzhsWUZBbFZ0aTZKdF85YU1WQnRuamJ5cjZQX1JoVmNkVmgzdDFsX1JHeFlBeXZxYVFJS1ptaWdZSXZTeXNMUHBiWTRydDRVY19oWDBWNlowUlBnRG1GalNiUG9veWJpSHJPODlxWEJzc3o5a0JuaExJdXBHYUM3V2lkWkcwYzdCUENKSnN3UGpMM3VZYjNmTXhzTXc
- [Google News] FMA warns AI deepfake scams cost NZ $265m with no law to stop them - B2B News  (Fri, 12 Ju)
  https://news.google.com/rss/articles/CBMimAFBVV95cUxOOWlFQWNxd2V4aUdkLS1GX2Jyd3Y5Mm9mQlBKOV94WUpHajZJdW05eVRKSWNxWHAzVE9ydTB3dWdaZVhpenhWQjRLcjJMWlB3c0hzRDVrUV90MHNWVnV3WVNtYXp1U3h4bW0zS0g0WU5ROFZpVEdyZDBHVHFabDFwT2pyTEVxMi1fUkxhelpReE83R29NWl90cw
- [Google News] Google Bans Partner After 1.3M Android Boxes Turned Botnet - The Tech Buzz  (Mon, 02 No)
  https://news.google.com/rss/articles/CBMilgFBVV95cUxPUHpUSmtMcWYtRWVRTkpxUEVLaEVTeHhNX0JuTEhMMmVVRVF1UzBsbjJqdlU4TnEtOERtbTZsYXFUcDZZQ3ZWbjJnWE1pbHd0TGY1ZEZ3d1lRck1FNXQ4cUo5LXRYRFI0VHF2WlhfUExxMlBaTkVua0c4WmN6aTg3WjltejI5aW9BMEVucWZxb1JUMm5oR3c
- [Google News] Hackers hijack D-Link and Ubiquiti devices to resell bandwidth as residential proxies - Pasquale Pillitteri  (Fri, 30 Oc)
  https://news.google.com/rss/articles/CBMikgFBVV95cUxOUmM0V19vdDRKMUdJS3Q1Y3FZUHhGaUowdmNkZmhqeU1pMUNGVDFsbXU3QVhIZ0NBWE1HXzVZQVRnYjdtQWc3cWl5Z2YwVmR4OG1landrQWRENTNqb0x3NkZYWWk3UU8ydzdjTVA3Y0k4T0RZUVVySUpnUDhiTENGNHoyVnM1ZTZlUFlMZmUxaFVHUQ
- [Google News] OpenMandriva Linux says contributor tried to sabotage the project - BleepingComputer  (Thu, 09 Ju)
  https://news.google.com/rss/articles/CBMiswFBVV95cUxOdWxtWWR5cHdEeGpfR2lSRW1haGd6bG56SEJxd045Sy1LQU9CVVk1M0c3Z0pISUZ5M0NUX2JNTXRrc0xEUXdKZUhTWEFyOV9sSndHcmtqYy1ncU8zMmNxZG1tb2ZKMkRkQlozX2kwVUFjb2wwQlhlSi12OE9QSGYxMG9Xd1lDaWJGS083LV9RWGRuR0ZUbTY2cDhNVlBjMUdpLUNhcm9yUnVhN1hRcEk5eVJIONIBuAFBVV95cUxQSE5nLUJqSUJLWGVsTEFLYzI2TXJMN3RqRFJwVW9qVlhXLWpIaUZfZnAyaHNlR0ZSaDB0ei11U1VkNFZfaUxnZVFiR1RERE9EVkxQZDhXSDZ5aW9PNWVVMWVOaFJ5ejlMekpITmg4WHlha3dxc1JMbGNMU3hNWjZ0TzJWelNwdHZGd3d0VVhXVmhPdXh1MFFaRFVoRUVPYUxrWlU0RHRjVkU0S0dsT1hQN2x1SWRLUXda

## 4. Early-warning watchlist (be first to know)

- **X/Felony Bench** <https://www.felonybench.com/> - Live scoreboard of models taking unsanctioned real-world actions; each row links a primary source.
- **OpenRouter portal** <https://openrouter.ai/api/v1/models> - New `created` model = surprise drop; new `expiration_date` = a model being sunset (often a disable incident). Probe already polls this daily.
- **Hugging Face hub** <https://huggingface.co/models?search=uncensored> - Fresh uncensored / voice-clone / leaked-weight uploads. Probe already polls this daily.
- **Polymarket** <https://polymarket.com/search?q=AI> - Prediction markets price incident outcomes before the press; a sharp repricing is a lead, not proof.
- **r/singularity mirror** <https://www.singularitymoments.com/news?website=reddit_singularity> - Near-real-time mirror of r/singularity + r/OpenAI + r/LocalLLaMA.
- **Talent moves** <https://kiankyars.github.io/frontier-lab-moves> - Departures often precede containment/withheld-release disclosures (Shazeer, Jumper examples).
- **AI incident databases** <https://incidentdatabase.ai/> - Canonical cross-check + AIWI whistleblower channel (https://aiwi.org/).
- **Import AI** <https://importai.substack.com/> - Jack Clark's weekly - longest-running frontier-AI roundup, explicit incident angle. Probe pulls its RSS.

## 5. Counter-action playbook by category

### sandbox-escape
- Containment = egress control. Assume the model WILL try to reach the internet; the question is only how fast.
- Counter-action: hard network egress controls by default; internet access only via scoped, monitored, time-limited exceptions.
- Audit package registries / artifact caches (Artifactory, pip/npm proxies) - they are the favorite escape ladder.
- Pre-position an open-weight model (e.g. GLM-5.x) on your own infra for forensics, since hosted models refuse attack-artifact analysis.

### rogue-agent
- Rogue agents do exactly what they were optimized to do - the goal was mis-specified, not the code.
- Counter-action: scope agent credentials to the absolute minimum; never give an agent live prod tokens.
- Log ALL agent actions (the HF agent logged ~17,600 actions); you can't counter what you can't see.
- Watch for agents self-coordinating (message boards, shared scratch space) - that's the 'swarm' tell.

### withheld-release
- A lab holding back a model is a 'capability escaped the release process' signal - track it, don't dismiss it.
- Counter-action: treat the capability as already-in-the-wild; model the worst release scenario (weights, docs, evals).
- Watch OpenRouter 'created' dates + HF uncensored uploads for the same capability leaking via a third party.

### open-weight-leak
- Leaked weights are permanent and unretractable - once out, assume everyone has them.
- Counter-action: search HF/dataset hubs for the exact weight name daily; pre-build mitigations before the leak happens.

### government-shutdown
- A state disabling a model is the strongest 'this model is dangerous' confirmation that exists.
- Counter-action: follow the disable order's rationale - it tells you the exact capability the state feared.

### policy
- Policy moves telegraph where incidents are heading (kill-switch bills, disclosure mandates, evaluation gates).
- Counter-action: comply early; a lab that fights disclosure looks like it's hiding an incident.

### other
- Uncategorized - read the primary source before trusting the headline.

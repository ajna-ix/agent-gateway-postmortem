# I ran my own AI agent gateway for six months, then killed it

In February 2026 I installed an open-source LLM agent framework in a container on my homelab server and gave it a name. By August I had shut it down, moved its jobs to plain cron, and replaced its brain with a vendor CLI. This is the story of the six months in between, and of why I think the self-hosted agent gateway is a category of software that is quietly being absorbed by the model vendors' own tooling.

I got more real operations education out of running it than out of anything else in the homelab, and most of that education arrived on the way down.

## February: the companion era

The first framework was called OpenClaw, and the agent I built on it was called Billy. Billy had a personality file (SOUL.md), a heartbeat, a memory system, and a direct line to my Telegram. Early 2026 was peak "AI companion" season on the internet, and I flailed the way everybody flailed: when the agent can do anything, you never make it do one thing well.

I have receipts, because Billy logged everything. Every six hours he sent me a "Delight Drop," a rotating feed of trading quotes, philosophy, and animal facts. At 3:59 AM on February 19 he woke my phone to tell me that octopuses have three hearts and blue blood. Twelve hours later he told me about octopuses again. His memory system recorded each drop as an event worth remembering until the daily memory file overflowed into a spill file, which is the only reason I still have the evidence.

Around the delight drops grew a pile of half-finished ambition: a pump.fun token scanner with rug-pull detection, an astrological pattern matcher backed by a SQLite database of planetary positions (I was going to test it scientifically, I swear), an RSS media monitor, a morning trading brief, image generation. Some of it worked. None of it was maintained. The workspace filled up with persona files and session-state documents the way a junk drawer fills with batteries.

Honest summary of the era: I learned the plumbing. Bot tokens, gateway intents, cron payloads, systemd units. I produced almost nothing durable, and it was still a fair trade, but only because of what came next.

## June: rebuilding it as infrastructure

In mid-June I tore it all down and rebuilt on a different framework, Hermes: an always-on gateway daemon that bridges chat platforms to an LLM brain, with a cron scheduler, session management in SQLite, pluggable memory backends, a skills system, and MCP tool servers. Same category of software as OpenClaw. The difference was that this time I ran it like infrastructure instead of a pet.

The migration itself was the first sign of the change. The cutover had an archive snapshot, a blocker checklist, and a validation window with the old system left on disk as a rollback path. Every scheduled job was either deliberately recreated or deliberately dropped, and nothing moved over by default.

I ended up running two instances. Mine lived in an unprivileged LXC on my Proxmox host. The second ran on a cloud VM for a friend who had never touched Linux, so I wrote him a step-by-step handoff guide covering SSH from PowerShell, Discord bot creation, token hygiene, and what to do when the bot goes quiet. My homelab pulled a daily rsync backup of his instance with 14-day retention, and a liveness poller checked reachability, gateway health, and free disk every morning, alerting only when something changed state. My favorite catch from setting that up: the notification hook his instance shipped with pointed at a literal YOUR_TOPIC placeholder. It had never alerted anyone about anything. If you haven't tested the alert path, you don't have one.

The model side taught me the economics. The brain first ran on Grok through xAI's OAuth flow, which meant inference rode a flat-rate subscription I was already paying instead of a metered API key. (A brand-new account threw redirect loops for an hour until entitlements propagated somewhere in xAI's backend, which was its own small lesson in eventually consistent cloud identity.) In July, with that subscription ending, I swapped the brain to Claude Sonnet on Anthropic's metered API. It was a config change and a key, plus one gotcha worth passing on: existing chat sessions pin the model they were created with, so my Discord DM kept quietly answering on the old brain until I started a fresh session. The config file tells you what new sessions will get; the state database tells you what existing sessions are actually billing:

```sql
SELECT source, model, billing_provider
FROM sessions ORDER BY started_at DESC;
```

The cleverest thing Hermes did was mostly not be the intelligence. I wired up a skill so that typing "ask opus" plus a question in Discord shelled out to the official Claude CLI on my box, under my existing subscription, with a read-only tool allowlist:

```bash
# what "ask opus <question>" actually ran
cd /root && printf '%s' "$QUESTION" | claude -p \
  --model claude-opus-5 \
  --allowedTools "Bash,Read,Glob,Grep" \
  --output-format text
``` A second, deliberately scarier variant of the same skill was allowed to actually fix things, and it existed for the days I was away from a keyboard. The gateway's real job was message transport and authorization; the thinking happened in the vendor's own runtime. In hindsight, that division of labor was the future of the whole system announcing itself early.

By August the gateway ran eight scheduled jobs. Morning and evening journal prompts, an evening trading recap, weekend project reminders, a weekly Proxmox health report, a nightly study nudge tied to my cert schedule. Boring, load-bearing automation. The delight drops did not make the cut.

And everything got a post-mortem. A wedged service, a false alert, a bad config: each one ended as a written runbook or a memory note the agent could recall later. Of everything in this project, that habit is the one I would carry into any job.

## August 1: the night the watcher was inside the building

Then came the incident that reframed the project.

I was partway through a bulk data migration onto a USB external drive, a drive-managed SMR disk whose USB bridge would silently wedge under sustained scattered writes. No SCSI error, no kernel log, just an I/O request pinned in flight forever. (That drive saga deserves its own writeup; the short version is that running badblocks against an SMR drive is a stress test that manufactures the failure it claims to measure.) With the drive wedged, I rebooted the Proxmox host.

The host did not come back.

My own formatting script had written the drive's fstab entry without nofail and with a nonzero fsck pass number, so systemd did exactly what I had told it to do and blocked boot waiting on a device that was never going to appear. The hypervisor sat dark for about two and a half hours, from 21:38 until a little past midnight.

```bash
# the line my script wrote (boot blocks forever if the drive is absent):
UUID=3cd51aae-... /mnt/library ext4 defaults 0 2

# the line it writes now (boot continues after 10s without it):
UUID=3cd51aae-... /mnt/library ext4 defaults,nofail,x-systemd.device-timeout=10 0 0
```

Hermes lived in a container on that host. So did the alerting, the diagnostic tooling, the runbooks, and the agent I would normally have asked for help. The system whose whole purpose was to watch my infrastructure and tell me when something broke was down because the infrastructure was broken, and it had no way to tell me anything. My monitoring and my failure domain were the same machine.

I fixed it from the physical console, corrected the fstab entry to nofail with a ten-second device timeout, patched the formatting script so it would stop reintroducing the trap, and wrote the post-mortem. Two lines from it: the agent cannot sit inside the blast radius it is watching, and you audit fstab before rebooting any host that has ever had a flaky drive attached.

None of that was the gateway's fault. But it forced the question I had been avoiding, which was what this daemon was actually for.

## The audit and the quiet decommission

I froze Hermes in late July. No new skills, no new crons; anything new went straight into the system crontab, with a headless CLI call wherever a job needed intelligence. Then I watched for a few weeks to see what I missed.

Almost nothing, it turned out. Chat with the bot? The logs said I almost never DMed it. Scheduling? Cron has done that job reliably since before I was born, and the gateway's scheduler was a reimplementation of it with fewer guarantees. Message delivery to Discord? The framework's own send command turned out to work with the gateway down; it talks straight to the bot token and needs no daemon at all. Intelligence? A headless CLI call gave me a better model than the gateway brain, on a subscription I already paid for, without an always-on process holding an API key. Memory? Markdown files in a git repo, which is where mine had effectively lived the whole time.

The final push was mundane. After the brain swap, the hosted model would occasionally refuse perfectly ordinary homelab automation it had handled for months, and every refusal meant debugging a personality instead of a program. A cron job whose failure mode is "the scheduler declined" has a dependency problem that no amount of uptime fixes.

On August 11 I shut the gateway down. All eight jobs moved into the root crontab, wrapped in a small notify script that pipes stdout to Discord through the gateway-free send command and escalates nonzero exits as tagged error alerts, so a failing job can never fail silently:

```bash
# a migrated job in root's crontab:
0 9 * * 0 /usr/local/bin/cron-notify proxmox-health discord /root/proxmox-health-report.sh

# the error branch of cron-notify:
if (( RC != 0 )); then
    hermes send --to discord -q \
        "⚠️ cron ${LABEL} failed (exit ${RC}): ${ERR:-no stderr}" || true
    exit "$RC"
fi
``` The one interactive feature I genuinely missed, pasting a YouTube link and getting back a summary, took an afternoon to extract into a standalone CLI. The gateway-side job definitions were paused with a written reason so that an accidental start could not double-fire anything.

The epilogue is my favorite part. Three days later the building lost power, the host rebooted, and the gateway rose from the dead. I had stopped the systemd unit but never disabled it, so it auto-started with the host and ran, unnoticed and unneeded, for two days before a routine check caught it. Even the retirement produced a post-mortem:

```bash
systemctl stop hermes-gateway.service           # what I ran on August 11
systemctl disable --now hermes-gateway.service  # what I ran on August 16
```

stop is an opinion; disable is a decision.

## What it added up to

The self-hosted agent gateway, the always-on daemon that bridges your chat apps to a model, schedules your jobs, holds your memory, and hosts your tools, is collapsing into the model vendors' own products. Every piece of value my gateway provided in February had a more boring replacement by August. Scheduling went back to cron. Delivery shrank to a stateless CLI command. Memory became files under version control. The intelligence moved into the vendor's first-party runtime, which ships better sandboxing and better tool use than any glue I could maintain alone, and gets model upgrades for free. The frameworks were scaffolding around a gap in the products, and the gap closed while I was standing in it.

I don't regret the six months at all. Running the gateway is what taught me the material that transfers: how systemd actually behaves under failure, fstab's sharp edges, monitoring that alerts on state change instead of on a timer, testing the alert path instead of assuming it, pull-based backups with retention, the difference between stopped and disabled, and writing the post-mortem while the details are still fresh. None of that is AI knowledge. All of it came from treating an AI toy like production.

What's left is smaller than what I started with and does more: a hypervisor, some containers, cron, git, a 50-line notify wrapper, and a model CLI. The agent never got smarter, the infrastructure got simpler, and it took me six months to notice those were the same project.

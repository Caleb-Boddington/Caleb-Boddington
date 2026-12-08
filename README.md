## Caleb Boddington

I've been an IT Technician (Microsoft 365 and SharePoint) at a health-tech company since July 2026, and I'm moving into solutions engineering. The part of this I enjoy most is taking a real problem, working out what an AI tool should actually do about it, then getting it built, tested and running. This is where that work goes, including the parts that broke.

I build with Claude Code. I decide what a tool is for, what it must never do and when it's good enough to go public; Claude writes the code.

### Built recently

**[scribe-notetaker](https://github.com/Caleb-Boddington/scribe-notetaker)** joins a Google Meet call as a visible notetaker and leaves you a Markdown file: a summary, the actions, and who said what. It runs as one Docker container on your own machine, and the recordings and notes stay there. The first version was far bigger; after an honest review on 05/12/2026 I had it cut down to one container. One thing stayed fixed: if someone can't have their own bot join their meeting and hand them a file at the end, I don't see the point. It passed a real Meet test call on 06/12/2026.

**[cbill](https://github.com/Caleb-Boddington/cbill)** turns Claude Code's transcripts into a monthly time and usage record per client, for freelancers who bill by the hour. A review on 05/12/2026 called it overbuilt, so it went out as the core only.

Both were installed from their README in a test container before going public.

**[homelab-support-desk](https://github.com/Caleb-Boddington/homelab-support-desk)** is the piece I'd defend in an interview. When Uptime Kuma sees an app go down, Claude investigates through a locked-down command gate on the host and sends one plain-English message to my phone. Its permissions on the host come from an SSH key pinned to that gate, so there it can run read-only checks and restarts, and nothing else. On 23/09/2026 my git server was stopped on purpose; it was found, restarted, checked and reported in about 75 seconds. That's one real test on one server, so the repo is marked experimental.

### Claude Code tools

Public and MIT licensed. quorum, assay and sharpen are experimental: I use them on my own work and haven't yet run a side-by-side test against a plain session.

- **[quorum](https://github.com/Caleb-Boddington/quorum)** puts a decision through three branches of government with separate mandates, an independent Audit Office that checks claims at source, and a Comptroller that audits the verdict. It ships a measured baseline, a sabotage test and seven postmortems of its own defects.
- **[assay](https://github.com/Caleb-Boddington/assay)** reads your own config and notes to work out what you actually do all day, then hunts for skills that fit and scores each out of 25. It never rates a skill it hasn't opened.
- **[sharpen](https://github.com/Caleb-Boddington/sharpen)** turns a rough idea into a prompt you've approved line by line. A panel of subagents finds the gaps and the choices an expert would advise against, and each comes back as a question with your original listed first.
- **[gloss](https://github.com/Caleb-Boddington/gloss)** explains Claude Code's permission requests in plain English.

### The home server

A Proxmox box in a cupboard at home, built in September 2026. Everything I build now goes on it.

```mermaid
flowchart LR
    host["Proxmox host"]
    host --> ct["Containers: DNS filtering (AdGuard Home), media streaming,<br/>photo backup, git, uptime monitoring (Uptime Kuma)"]
    host --> vm["Virtual machines: Kali Linux on an isolated test network,<br/>Windows Server lab (domain controller and helpdesk)"]
    host --> bk["Nightly backups: Proxmox Backup Server and restic,<br/>to a separate drive"]
    host --> ts["Remote access for family: Tailscale"]
    kuma["Uptime Kuma alert"] --> desk["Claude investigates"]
    desk -->|"locked-down command gate"| host
```

The backups were proved with a test restore, checked byte for byte.

### Boddington Advisory

In September 2026 I set up Boddington Advisory, a sole trader business offering IT support and security to small firms. If a firm has wondered whether ChatGPT or Copilot could take a chore off their hands, I'll try it on their real work first.

### Also

I run [claude4beginners.co.uk](https://claude4beginners.co.uk), a fifteen-part guide to Claude for people who aren't technical. I'm studying for CompTIA A+ (220-1201 and 220-1202).

BSc (Hons) Sport Media, 2:1, Cardiff Metropolitan University, 2026. I've also coached rugby to children aged 4 to 17 in Hong Kong.

[LinkedIn](https://www.linkedin.com/in/calebboddington)

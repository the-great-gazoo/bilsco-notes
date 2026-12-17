---
title: Running a Home Server
description: What one small, quiet box can do, why I run it, and the rules I follow.
tags: [projects, self-hosting, privacy]
date: 2026-12-17
---

A small computer at home runs many of the services I used to rent. It's about the size of a thick paperback and always on.

## Why bother

- **My files and photos live at home,** not only on someone else's computer.
- **Fewer subscriptions.** The box cost about $1,300 CAD in August 2026.
- **Private AI.** Documents I wouldn't send to a cloud model can be read by one at home.
- **Learning.** Running something yourself is a good way to learn how it fails.

## The hardware

It's a GMKtec K11 mini PC with an AMD Ryzen 9 8945HS processor, 32 GB of memory and 2 TB of storage. That's plenty for a household. Running AI models is the only thing that makes it work hard.

## What it does

| Job | Software | Instead of something like |
|---|---|---|
| Files and calendars | [Nextcloud](https://nextcloud.com) | Dropbox, Google Drive |
| Photos, with search | [Immich](https://immich.app) | Google Photos, iCloud Photos |
| Scanned paper, searchable | [Paperless-ngx](https://docs.paperless-ngx.com) | The filing cabinet |
| Saved articles | [Karakeep](https://karakeep.app) | Pocket |
| News feeds | [FreshRSS](https://freshrss.org) | Algorithmic feeds |
| PDF tools | [Stirling PDF](https://www.stirling.com) | Upload-your-file websites |
| Code and version history | [Forgejo](https://forgejo.org) | Private GitHub repositories |
| Local AI models | [Ollama](https://ollama.com), [Open WebUI](https://openwebui.com) | Some cloud AI |
| AI memory | [PostgreSQL](https://www.postgresql.org) with [pgvector](https://github.com/pgvector/pgvector) | Retelling the AI who I am |

The last row has its own page: [[Building a Second Brain Your AI Can Use]].

## The rules I follow

These are general good practice, not a map of my setup.

1. **Backups come first.** Before any real data moves, it has more than one copy, one of them away from home, and I've practised restoring it. A backup you haven't restored is a hope.
2. **Nothing faces the internet by default.** Use a private network between your own devices. Never forward a port on your router because a guide said so.
3. **Move one thing at a time.** Keep the old service running for a couple of weeks before you cancel it.
4. **Write it down.** Every service has a note that says what it is, why it's there and how to rebuild it.
5. **Let it tell you when it breaks.** Monitoring that messages your phone beats finding out when you need the file.

## What it costs you

Time, mostly. Updates, the odd broken service, and being your own help desk. If you only want one thing, start with photos or documents, run it for a month, and see whether you enjoy the upkeep. If you don't, paying someone to do it is a perfectly good answer.

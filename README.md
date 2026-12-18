# Ricardo Cuellar

Computer Science co-op student at the University of Guelph, looking for a Summer 2027
internship or co-op in Canada: backend, software testing, developer tools and applied AI.
Open to relocating anywhere in Canada. English and Spanish.

I like building tools that catch mistakes early, and I write the tests that prove they work.

## RemoteGuard: a security linter for Roblox games

[![PyPI](https://img.shields.io/pypi/v/remoteguard)](https://pypi.org/project/remoteguard/)
[GitHub](https://github.com/MuchachoINC/remoteguard) · Python, Luau, GitHub Actions

Roblox games trust the client more than they should. RemoteGuard reads Luau server code
and flags RemoteEvent and RemoteFunction handlers that use client data before checking it:
unchecked types, unbounded numbers, client-chosen objects and missing rate limits. Each
finding shows the line and a suggested fix.

    pip install remoteguard
    remoteguard scan ./src

Text, JSON and SARIF output, baselines for existing games, a pre-commit hook and a GitHub
Action. I ran it on eight open-source Roblox projects, reviewed the serious findings by hand and
turned the false alarms and misses I found into tests ([accuracy report](https://github.com/MuchachoINC/remoteguard/blob/main/docs/accuracy.md)).
242 automated tests run in CI, and main only accepts pull requests that pass the required checks.

![RemoteGuard scan demo](https://raw.githubusercontent.com/MuchachoINC/remoteguard/main/docs/scan.gif)

## Lola: a heritage-language practice app (F26 Designathon, team of 3)

[Live demo](https://muchachoinc.github.io/lola-rekindle-demo/) · [Pitch](https://muchachoinc.github.io/lola-rekindle-demo/pitch.html) · [GitHub](https://github.com/MuchachoINC/lola-rekindle-demo) · React

Lola helps people who hear Spanish, Urdu or Polish at home say more of it themselves: family
members record the phrases they really use, and you practise saying them back. I did the
research and the pitch; Aydin led product design and Conrad led the build.

<p>
  <img src="https://raw.githubusercontent.com/MuchachoINC/lola-rekindle-demo/main/img/map.jpg" alt="Lola home screen: Talking with Papá, 2 of 9 phrases marked I can say" width="220">
  <img src="https://raw.githubusercontent.com/MuchachoINC/lola-rekindle-demo/main/img/recap.jpg" alt="Lola recap screen after practising a phrase, score moving from 55 to 89" width="220">
</p>

## Open-source contributions

- **Roblox Creator Docs** ([PR #1611](https://github.com/Roblox/creator-docs/pull/1611), merged Dec 2026):
  the RemoteEvent and RemoteFunction samples on the official "Remote events and callbacks" page used
  values sent by the client without checking them. I added server-side type checks, made the client
  sample handle a rejected call, and added a warning that links to Roblox's guide on validating
  remote inputs. I found it while testing RemoteGuard.

## Other projects (private source, happy to walk through them)

- **Mission Control** (Python, local web dashboard, Ollama): a local task runner where one AI
  model builds each change and a different model reviews it before it can merge (Codex checks
  Claude's work and Claude checks Codex's), with CodeRabbit as an extra reviewer when it's
  available. Risky steps need Windows Hello approval. It routes work between Claude, Codex and
  a local Qwen model, and in personal and school tasks it masks emails, phone numbers, IDs and
  saved passwords before Claude or Codex sees them. It shares a codebase with Miles that has over 2,000 automated tests.
- **Miles** (Python, Gmail IMAP, Telegram Bot API): an assistant that helps manage my day.
  It sorts my email, pulls school deadlines into a daily briefing on my phone, and drafts
  replies that are only sent after I approve them on Telegram.
- **Trading Research Dashboard** (Python, Flask, pandas, JavaScript): a historical
  backtesting dashboard. A Flask API validates inputs, calculates performance metrics and
  saves runs for comparison. A research tool, not a live trading system.

  <img src="images/trading-sma-crossover.png" alt="Dashboard chart: 20/50-day SMA crossover on XIU.TO over five years, with buy and sell markers" width="600">

- **Lumen Study Workspace** (React, Express, SQLite, Python): turns imported notes into
  practice activities, tracks progress in SQLite, and uses a local model for source-linked
  explanations.

## Experience

- **University of Guelph Robotics Team**, Software Member and Website Lead Shadow (Sep 2026 to now): Python/NiceGUI base station for
  ROS 2 telemetry, stale-data handling and simulated camera workflows.
- **University of Guelph**, Digital Music Computer/Keyboard Lab Monitor (Nov 2026 to now).
- **InstaClick Inc.**, High School Co-op (Feb 2025 to Jan 2026): set up a local
  MariaDB/MySQL development environment and practised querying and troubleshooting with a
  mentor.

## Skills

Python, SQL, JavaScript, HTML/CSS, Luau · Flask, FastAPI, React, Express, pandas ·
SQLite, MariaDB/MySQL · Git, GitHub Actions, pytest, Ruff, mypy, Linux ·
foundational C and C++

[LinkedIn](https://www.linkedin.com/in/ricardo-cuellar-56838b387/) · rcuellar@uoguelph.ca

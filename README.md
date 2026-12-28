# Hi, I'm Garv Bahl

Computer science student at Tufts University (class of 2027) and captain of the men's varsity tennis team.
I build full-stack products and applied AI tools.

## Featured projects

### [Veterinary Dental CE](https://github.com/garvbahl/Veterinary-CE)

A live search site for veterinary dental courses, at [veterinarydentalce.com](https://www.veterinarydentalce.com). I built it as
sole engineer during my internship at Periovive Analytics.

- 15 scrapers gather courses from sites with very different layouts into one PostgreSQL catalog without duplicates
- Claude sorts every listing into one of 13 categories
- a FastAPI backend serves a Next.js site and an admin dashboard, refreshed weekly by GitHub Actions

**What I learned:** web scraping, database design and migrations, API design, login and CORS security, using LLMs reliably,
and taking a product from first version to launch.

### [Kubernetes Fault Mitigation Agent](https://github.com/freestyledjokic/k8s-fault-mitigation-agent)

A Claude agent that diagnoses and fixes live Kubernetes faults on Microsoft's AIOpsLab benchmark, built and written up as a
paper with Andrej Djokic.

- works through five steps: observe, hypothesize, confirm, mitigate, verify
- compared with three simpler agents over 100 trials
- fixed 80% of its faults, against 40% for simply restarting

**What I learned:** AI agent design, Kubernetes debugging, running fair experiments, and technical writing.

### [Courtside](https://github.com/garvbahl/courtside)

Turns tennis match video into statistics a team can check, then lets Claude answer questions about the match with counts,
clips and sources. Built with Claude Code.

- finds and labels shots with a pretrained vision model, and follows how far each player had to run
- connects match data and coaching notes to Claude through three MCP servers
- publishes its measured accuracy, including what didn't work

**What I learned:** computer vision on real video, MCP servers, retrieval (RAG), directing AI coding agents, and testing AI
honestly.

### JumboEats

An AI panel for Tufts' live dining menus, made for my networks class with a teammate. The code is in a private repo.

- shows menu summaries, plain-English dish search and pooled student reports
- I built the Python backend, which connects the menu feed to an LLM and stores reports in SQLite
- we each wrote our own HTTPS proxy, and the final app runs on my teammate's

**What I learned:** HTTP and TLS, how HTTPS interception works, socket programming, caching, and backend design.

## Earlier C++ and game projects

- [Huffman coder](https://github.com/garvbahl/garvbahl/tree/main/Huffman): compresses and restores text files, using trees and
  priority queues
- [RPN calculator](https://github.com/garvbahl/garvbahl/tree/main/RPNCalc): a small command language, using a stack and a parser
- [Blackjack game](https://github.com/garvbahl/garvbahl/blob/main/Blackjack%20Game): link to a video walkthrough

## Skills

- **Languages:** Python, C/C++, TypeScript/JavaScript, SQL
- **Backend and data:** FastAPI, Flask, SQLAlchemy, Alembic, PostgreSQL, SQLite
- **Frontend:** Next.js, React, Tailwind CSS
- **AI:** Anthropic API, MCP, retrieval, OpenCV, scikit-learn
- **Networking and tools:** HTTP, TLS, sockets, Git, GitHub Actions

## Contact

[bhlgarv@gmail.com](mailto:bhlgarv@gmail.com)

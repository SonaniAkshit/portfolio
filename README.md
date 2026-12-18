<a href="https://portfolio.sonaniakshit684.workers.dev/">
  <img src="./portfolio.svg" width="100%" alt="Akshit Sonani · Applied AI and GenAI Engineer · Open live portfolio">
</a>

<p align="center">
  <strong><a href="https://portfolio.sonaniakshit684.workers.dev/">Live portfolio ↗</a></strong> &nbsp; · &nbsp;
  <a href="https://portfolio.sonaniakshit684.workers.dev/#projects">Projects</a> &nbsp; · &nbsp;
  <a href="https://portfolio.sonaniakshit684.workers.dev/#stack">Tech stack</a> &nbsp; · &nbsp;
  <a href="https://portfolio.sonaniakshit684.workers.dev/#experience">Experience</a> &nbsp; · &nbsp;
  <a href="https://portfolio.sonaniakshit684.workers.dev/Akshit-Sonani-Resume.pdf">Résumé PDF</a>
</p>

# Akshit Sonani’s portfolio

I build AI tools that help people check where an answer came from, decide when an agent needs permission, and spot a drop in model quality. This repository contains the static site I deploy to Cloudflare Workers.

## Explore the work

**[University Chatbot ↗](https://github.com/SonaniAkshit/university-chatbot-web)**  
A PyTorch model classifies student questions by intent. A Django chat interface uses the prediction to return an answer.

The [featured projects](https://portfolio.sonaniakshit684.workers.dev/#projects) section walks through three prototypes. Choose **View Architecture** on a project to see how it works.

| Prototype | What to look for | Tools |
| --- | --- | --- |
| PDF citation assistant | Trace an answer to the page that supports it. | Python, Streamlit, RAG |
| Multi-agent task manager | Follow a request through smaller tasks and see where the workflow pauses for approval. | LangGraph, MCP, Google ADK |
| LLM evaluation suite | Compare two model versions to find responses that got worse. | Python, FastAPI, AWS |

[Browse the searchable repository directory →](https://portfolio.sonaniakshit684.workers.dev/#repos)

## How the site is built

The portfolio uses **Next.js, React and TypeScript**. Tailwind CSS styles the layout, Framer Motion animates elements as they enter the viewport and Lucide supplies the icons. The animated [README banner](./portfolio.svg) uses SVG and CSS, with a still version for visitors who prefer reduced motion.

## Preview locally

With Python 3 installed, run these commands in a terminal.

```sh
git clone https://github.com/SonaniAkshit/portfolio.git
cd portfolio
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000). On Windows, use `py` if `python` is unavailable. Press **Ctrl+C** to stop the server.

This repository serves the built `index.html` and assets from `_next/static/` directly. No npm install is needed. When publishing a fresh export, keep `README.md` and `portfolio.svg` together in the repository root.

---

[GitHub](https://github.com/SonaniAkshit) · [LinkedIn](https://www.linkedin.com/in/akshit-sonani) · [Email](mailto:sonaniakshit684@gmail.com)

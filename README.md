<h1 align="center">Nidigallu Sandeep</h1>
<p align="center"><code>Aspiring AI & ML Engineer · Generative AI · Data Science</code></p>
<p align="center">
<a href="https://github.com/nidigallusandeep-arch"><img src="https://img.shields.io/badge/GITHUB-000000?style=for-the-badge&logo=github&logoColor=white" /></a>
</p>
<p align="center">Building intelligent AI applications, RAG systems and data-driven solutions.</p>
<br>
<h2 align="center">TECH STACK</h2>
<p align="center"><img src="https://skillicons.dev/icons?i=python,mysql,sklearn,tensorflow,git,github,vscode&perline=7" /></p>
<p align="center">Python · SQL · NumPy · Pandas · Machine Learning · Deep Learning · NLP<br>LangChain · RAG · Streamlit · Power BI · Groq</p>
<br>
<h2 align="center">FEATURED PROJECTS</h2>
<p align="center">
<a href="https://ai-powered-resume-analyzer-career-guidance-system-zjnrcj6wcpfo.streamlit.app/"><img src="https://img.shields.io/badge/CareerGenie-AI_Resume_Analyzer-111111?style=for-the-badge" /></a><br>
<a href="https://ai-powered-student-handbook-assistant-using-rag-b4rw2dkhypaave.streamlit.app/"><img src="https://img.shields.io/badge/Student_Handbook-RAG_Assistant-111111?style=for-the-badge" /></a>
</p>
<br>
<h2 align="center">GITHUB ACTIVITY</h2>
<p align="center"><img width="65%" src="https://streak-stats.demolab.com?user=nidigallusandeep-arch&theme=github-dark&hide_border=true" alt="GitHub streak" /></p>
<p align="center">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/nidigallusandeep-arch/nidigallusandeep-arch/output/github-contribution-grid-snake-dark.svg" />
<img width="85%" alt="Contribution snake animation" src="https://raw.githubusercontent.com/nidigallusandeep-arch/nidigallusandeep-arch/output/github-contribution-grid-snake.svg" />
</picture>
</p>
<p align="center"><b>Keep Learning · Keep Building · Keep Growing</b></p>


name: Generate contribution snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  snake:
    runs-on: ubuntu-latest

    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: nidigallusandeep-arch
          outputs: |
            dist/github-contribution-grid-snake.svg
            dist/github-contribution-grid-snake-dark.svg?palette=github-dark

      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}


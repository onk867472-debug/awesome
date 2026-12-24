# Awesome LLM Apps — Prompt & Working App (Ready for GitHub)

Paket repositori satu folder yang menggabungkan **prompt lengkap**, **aplikasi Python siap jalan**, dan **GitHub Actions CI yang bersih** (tanpa error YAML dan tanpa error path file), mengacu pada repositori **Shubhamsaboo/awesome-llm-apps**.

## Fitur yang Tercantum di Referensi
- **ExcaliFlow Live** — You talk. It draws.
- **Insurance Claim Live Agent Team** — From call to claim.
- **Open Capture** — Your PR, in motion.
- **Self-Improving Agent Skills** — Test. Tweak. Repeat.
- **OpenBot Proactive AI Agent** — Open-source GrokBot-style agent.
- **Always-on HN Briefing Agent** — Hacker News before coffee.
- **Quick Start Skill Command**: `npx skills add https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main/agent_skills/project-graveyard`

## Struktur Folder
```text
awesome-llm-apps-ready/
├── .github/
│   └── workflows/
│       └── main.yml        # GitHub Actions CI: cek file, sintaks Python, & scan secret
├── src/
│   └── app.py              # Aplikasi CLI AI Agent multi-provider (tanpa dependensi eksternal)
├── PROMPT.md               # Prompt lengkap siap pakai untuk AI coding agent
├── .env.example            # Template API key multi-provider
├── .gitignore              # File yang diabaikan Git
├── LICENSE                 # Apache 2.0
└── README.md               # Panduan ini
```

## Cara Menjalankan di Lokal / GitHub Codespaces
```bash
python3 src/app.py
```
Untuk memakai API asli (Gemini / OpenAI / Anthropic), salin `.env.example` menjadi `.env` lalu isi API key Anda (atau set environment variable `GEMINI_API_KEY`, `OPENAI_API_KEY`, atau `ANTHROPIC_API_KEY`).

## Catatan GitHub Actions
Tab **Actions** di GitHub dipakai untuk validasi otomatis (`.github/workflows/main.yml`), bukan untuk menjalankan aplikasi chat interaktif `input()`. Di repo ini, workflow akan otomatis memverifikasi:
1. File `PROMPT.md`, `README.md`, dan `src/app.py` ada.
2. Kode Python (`src/app.py`) lolos kompilasi (`py_compile`) dan uji `--self-test`.
3. Tidak ada pola API key yang bocor.

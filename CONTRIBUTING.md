# Contributing to Gaotai

Thank you for contributing to **Gaotai**! Gaotai is a local-first AI writing workbench and video-analysis toolkit built for controllable long-form Chinese editing with OpenAI-compatible APIs.

## Local Development Setup

```bash
git clone https://github.com/xy96713-jpg/gaotai.git
cd gaotai
cp .env.local.example .env.local
pip install -r requirements.txt
make workbench-start
```

Then open `http://127.0.0.1:8766/v2/`.

## Verification Before Opening a PR

Run the syntax and unit verification targets before pushing:

```bash
python3 -m py_compile tools/inline_editor_server.py tools/youtube_video_notes.py tools/workbench_ops.py
node --check inline_editor_v2/app.js
node --check video_analysis_v1/app.js
make video-analysis-verify
```

## Pull Request Guidelines

- Keep PRs focused on a single feature, fix, or documentation improvement.
- Update both `README.md` and `README.en.md` when user-facing workflows or configuration keys change.
- Never commit `.env.local`, API keys, personal drafts, or local cache artifacts.
- AI-assisted contributions (including Codex, Claude Code, or Cursor) are welcome, provided every change is reviewed and verified by a human contributor before opening the PR.

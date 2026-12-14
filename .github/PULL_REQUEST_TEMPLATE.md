## Summary

- What changed and why?

## Verification

- [ ] `python3 -m py_compile tools/inline_editor_server.py tools/youtube_video_notes.py`
- [ ] `node --check inline_editor_v2/app.js && node --check video_analysis_v1/app.js`
- [ ] `make video-analysis-verify`

## Checklist

- [ ] No secrets, API keys, or local `.env.local` values are included
- [ ] Documentation (`README.md` / `README.en.md`) updated if user-facing behavior changed
- [ ] Any AI-assisted changes have been manually reviewed and tested

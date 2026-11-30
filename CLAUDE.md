# ClaudeAcademyAPI

## Docs

`docs/` holds standalone HTML pages for humans (linked from the README). The code in `src/`, `lessons/` and `evals/` is the source of truth; if docs and code disagree, trust the code and fix the docs.

**Whenever you change code, files or the workflow, update the affected docs in the same change**, then tell me which pages you updated (or that none were affected):

| Change | Update |
|--------|--------|
| Modules, functions, parameters, models, API usage | `docs/architecture.html`, `docs/call-graph.html` |
| Function calls between files, new or removed functions | `docs/call-graph.html` |
| Commands, setup, eval loop, branch workflow | `docs/workflow.html`, README |
| Files or directories added, moved or removed | `docs/file-structure-vs-course.html`, README structure trees |
| New lesson code or a different approach than the course | `docs/course-comparison.html` |

- Keep each page's existing look; edit only the parts that changed.
- Keep the language each page already uses (`architecture.html` in English, the others in pt-BR).
- Do not read `docs/` for facts about the code; read the code.

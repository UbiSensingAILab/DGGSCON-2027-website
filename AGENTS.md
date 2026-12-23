# Website conventions

- This repository is public. Add only approved public-facing website content. Keep internal meeting notes, financial planning, draft governance documents, personal assessments and credentials in the private planning repository.
- Publish only `docs/` through GitHub Pages. Keep maintenance instructions at the repository root.
- Use lowercase, hyphen-separated filenames for new files; retain conventional `README.md` and `AGENTS.md` names.
- This is a buildless static site. Prefer semantic HTML, CSS and minimal JavaScript; do not add a framework or dependencies without a concrete need.
- Keep asset paths relative so the site works at the GitHub Pages project URL and on a future custom domain.
- Write site copy in a definite voice. State confirmed details — dates, venue, submission deadlines, review and publication arrangements — as fact, without "provisional", "tentative" or "subject to confirmation" hedging. For details not yet released, such as registration fees, keynotes and sponsorship, say they will be published here rather than casting doubt on the conference.
- Do not invent speakers, sponsors, institutional endorsements, publication/indexing arrangements, submission deadlines or prices. Take every such detail from the call for participation or the private planning repository; if it is not there, leave it out and ask.
- Respect keyboard access, visible focus, readable contrast, responsive layouts and reduced-motion preferences.
- Validate local links and inspect desktop and mobile layouts before publishing changes.

## Cache busting

Both pages link the stylesheet as `assets/styles.css?v=N`. **Bump N in every page whenever
`styles.css` changes**, or returning visitors keep the old stylesheet and the change appears not to
have worked. The same applies to any other asset given a `?v=` query. Currently **v=11**.

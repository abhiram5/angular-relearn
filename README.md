# Angular Relearn — v12 → v21

Working notebook for getting from Angular 12 (2021) to Angular 21.2 (2026).
Every module is one lab app + one doc + one git tag.

- **[PLAN.md](PLAN.md)** — curriculum, weekly rhythm, repo design
- **[AI-RULES.md](AI-RULES.md)** — the no-autogen contract. Read this before asking an AI for help.
- **[docs/00-v12-to-v21-map.md](docs/00-v12-to-v21-map.md)** — the master "what replaced what" table
- **[cheatsheets/](cheatsheets/)** — pure recall, for the 20-minute re-prep in a year

**Stack:** Angular 21.2.20 · Node 24.11.1 · SCSS · zoneless · Vitest · esbuild/Vite · no SSR (added in module 12)

---

## Module index

| # | Module | Lab | Doc | Tag | Status |
|---|---|---|---|---|---|
| 01 | Setup + baseline | `src/` | [docs/01](docs/01-setup-baseline.md) | `module-01-setup-baseline` | 🚧 |
| 02 | Standalone + DI | `projects/lab-02-standalone` | [docs/02](docs/02-standalone-di.md) | — | 🔜 |
| 03 | Template control flow | `projects/lab-03-control-flow` | [docs/03](docs/03-control-flow.md) | — | 🔜 |
| 04 | Signals basics | `projects/lab-04-signals` | [docs/04](docs/04-signals-basics.md) | — | 🔜 |
| 05 | Signal component API | `projects/lab-05-signal-api` | [docs/05](docs/05-signal-component-api.md) | — | 🔜 |
| 06 | RxJS interop | `projects/lab-06-rxjs-interop` | [docs/06](docs/06-rxjs-interop.md) | — | 🔜 |
| 07 | HTTP + async data | `projects/lab-07-http` | [docs/07](docs/07-http-async-data.md) | — | 🔜 |
| 08 | Routing | `projects/lab-08-routing` | [docs/08](docs/08-routing.md) | — | 🔜 |
| 09 | Forms | `projects/lab-09-forms` | [docs/09](docs/09-forms.md) | — | 🔜 |
| 10 | Change detection + zoneless | `projects/lab-10-zoneless` | [docs/10](docs/10-change-detection-zoneless.md) | — | 🔜 |
| 11 | Testing | `projects/lab-11-testing` | [docs/11](docs/11-testing.md) | — | 🔜 |
| 12 | SSR & hydration | `projects/lab-12-ssr` | [docs/12](docs/12-ssr-hydration.md) | — | 🔜 |
| 13 | UI & a11y | `projects/lab-13-ui` | [docs/13](docs/13-ui-a11y.md) | — | 🔜 |
| 14 | Migration lab | `projects/lab-14-migration` | [docs/14](docs/14-migration-lab.md) | — | 🔜 |
| — | Capstone | `projects/capstone` | [docs/15](docs/15-capstone.md) | — | 🔜 |

✅ done · 🚧 in progress · 🔜 not started

A module is **done** — and only then tagged — when its lab runs *and* its doc is written.

---

## Commands

```bash
npm start                                  # serve lab-01 (src/) at :4200
npm test                                   # Vitest

ng generate application lab-02-standalone  # add the next lab
ng serve lab-02-standalone                 # serve a specific lab
ng generate component foo --project lab-02-standalone

git tag module-02-standalone-di            # only when lab AND doc are done
git checkout module-04-signals             # time-travel to any finished module
```

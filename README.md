<div align="center">
  <img src="Frontend/src/assets/logo.png" alt="TFH Sermon Hub logo" width="90">
  <h1>TFH Sermon Hub</h1>
  <p>A sermon library, transcript search and cited AI chat application for The Father's House staff.</p>
  <p>Team NekOS · California State University, Sacramento · CSC 190 / CSC 191</p>
</div>

## About the project

TFH Sermon Hub helps authorized staff at The Father's House organize a growing sermon collection and find relevant teaching without searching through entire videos manually. The application brings sermon metadata, YouTube sources, saved transcripts, summaries, tags, search and cited AI chat into one internal staff interface. We created it to make the church's existing teaching easier to manage, locate and review, while keeping administrative changes restricted to approved staff roles.

The recorded production release is [v1.0.0](https://github.com/TFH-Web/TFH-Sermon-Hub/tree/v1.0.0) at [hub.tfh.org](https://hub.tfh.org/), which requires an authorized church staff account. The [production launch record](docs/production-launch.md) documents the November 11 go-live. The [client acceptance record](docs/testing/sprint9-client-acceptance.md) documents the November 13 review of the earlier deployed revision.

## Implemented features

- **Sermon library** ? Browse, filter and paginate sermons; open metadata, video sources, transcripts and summaries.
- **Transcript playback** ? Read saved full text or timed captions, activate cues by click/keyboard, and open valid timed source links in the embedded player.
- **Search** ? Both search routes share the API contract; submitted queries, supported filters and pages survive reload and Back/Forward. Retrieval scores rank results and are not confidence percentages.
- **AI chat** ? Ask questions about eligible Published sermon evidence and inspect numbered source citations; loading, unsupported answers and recoverable errors are handled explicitly.
- **YouTube import and recovery** ? Import one video or sync the approved channel, retain run reports and saved metadata, and retry processing after correcting caption, quota or provider failures.
- **Content management** ? Administrators can save supported sermon metadata, edit/regenerate summaries, manage tags, create series and confirm deletion. Speakers and series have browsing views.
- **Summary labels and dates** ? Show saved AI origin without guessing legacy provenance; preserve calendar dates across time zones. A successful explicit manual summary save records manual origin under the merged contract.
- **Access control** ? Microsoft Entra sign-in and independent API role checks distinguish Admin and InternalUser access.
- **Operations** ? Isolated service templates, health/preflight checks, migrations, quota-aware backfill, backups and recovery verification.

### Product boundaries

There is no anonymous public portal or public account registration. User Management does not provision Entra accounts or assign roles. Settings and Notifications expose limited/unavailable functionality rather than pretending unsupported controls saved changes. The supported import workflow is YouTube; a disabled file/provider option is not a working drag-and-drop upload service.

The current Edit Sermon form saves title, speaker, series, date, description and tags. Its visible Video Link, Series Index, Notes and Transcript inputs are not part of that metadata save payload. See [sermon edit contracts](docs/sermon-edits.md) before changing those behaviors.

## Product screenshots

These screenshots show the application with sample data.

### Dashboard and library

The dashboard presents available counts/recent records, while Sermons provides browsing, filters and processing states.

![Dashboard with library overview](docs/assets/screenshots/dashboard.png)

![Sermon cards and library filters](docs/assets/screenshots/sermons.png)

### Search and sermon detail

Search returns matching sermon evidence. The detail page brings the source video, saved transcript, summary and metadata together; records with timed captions can seek to a cue.

![AI Search interface and results](docs/assets/screenshots/ai-search.png)

![Sermon detail with transcript and summary](docs/assets/screenshots/sermon-detail.png)

### Chat and import

Chat answers should be checked against their citations. Import / Upload shows the saved processing outcomes so staff can distinguish an imported record from a later failed processing step.

![AI Chat interface](docs/assets/screenshots/ai-chat.png)

![YouTube import and processing screen](docs/assets/screenshots/upload.png)

## Team and contact

Contact contributors through the public GitHub profiles below, or open an [issue for the project team](https://github.com/TFH-Web/TFH-Sermon-Hub/issues). Do not post passwords, tokens, API keys or private sermon/user data in an issue. Personal contact emails are not published without the members' confirmation.

| Contributor | Contact |
| --- | --- |
| Samip Gurung | [Samppii on GitHub](https://github.com/Samppii) |
| June Paulino | [mocha8686 on GitHub](https://github.com/mocha8686) |
| Jack Caycedo | [jackcayc924 on GitHub](https://github.com/jackcayc924) |
| Nicole Espinoza | [nicolejmiranda-csus on GitHub](https://github.com/nicolejmiranda-csus) |
| Givin Yang | [BachalorCoder on GitHub](https://github.com/BachalorCoder) |
| Griffin Johnson | [griffinjohnson14 on GitHub](https://github.com/griffinjohnson14) |
| Malakai Saechao | [Project team contact](https://github.com/TFH-Web/TFH-Sermon-Hub/issues) |
| Louson Duong | [CptAlex9099 on GitHub](https://github.com/CptAlex9099) |

## Technology and code layout

React 19, TypeScript, Vite, TanStack Query, Axios and MSAL provide the browser interface and API/auth state. Flask, SQLAlchemy, Marshmallow and Alembic handle the API and persistent data. SQLite with sqlite-vec stores relational content and compatible embeddings. Redis/RQ can run processing jobs asynchronously; local jobs run inline when Redis is not configured. YouTube supplies public metadata and channel-authorized captions. AI answer and embedding providers must be configured independently.

| Location | Purpose |
| --- | --- |
| `Frontend/src/` | Pages, components, hooks, types and unit/component tests |
| `Frontend/e2e/` | Controlled browser regression journeys |
| `Frontend/e2e-integration/` | Real Flask smoke harness and browser flow; see integration config for exact paths |
| `Backend/tsh/` | App factory, API contracts, auth, models, retrieval and pipeline |
| `Backend/migrations/` | Reviewed schema migrations |
| `Backend/tests/` | Backend contract, persistence and recovery tests |
| `.github/workflows/` | CI checks and retained reports |
| `deploy/` and `docs/` | Service templates, operational tools and maintained runbooks |

The [architecture diagram](docs/assets/diagrams/architecture.png) and [entity relationship diagram](docs/assets/diagrams/erd.png) show the original system design. See [models](Backend/tsh/models.py) and [API routes](Backend/tsh/views.py) for the current implementation.

## Download and local setup

Use a new local checkout, Node.js 24 to match CI, Poetry 2.x, and Python 3.12 or newer with SQLite extension support. The locked dependencies are authoritative. Git Bash/WSL or a Linux terminal can run the commands below; a Linux environment is recommended for matching the browser CI environment.

```bash
git clone https://github.com/TFH-Web/TFH-Sermon-Hub.git
cd TFH-Sermon-Hub
git switch dev
git pull --ff-only
```

Use `main` or the exact reviewed release commit when reproducing a released build. See [authentication setup](docs/authentication.md) before attempting a real sign-in.

### Backend

In the first terminal:

```bash
cd Backend
poetry install --no-interaction --no-root
# First setup only: preserve any existing private files.
test -f .env || cp .env.example .env
test -f tsh/testing.cfg || cp tsh/testing.cfg.example tsh/testing.cfg
```

Edit those private files with the approved identity/database/provider settings. Set the local JWT secret where the example requires it. A YouTube metadata API key is separate from the channel-authorized OAuth credentials needed for captions. Never commit these values. Back up an existing SQLite database using the [documented procedure](docs/deploying.md) before upgrading it.

```bash
poetry run python up.py
./run.sh
```

The local API normally listens at `http://localhost:5000`. `up.py` applies migrations; it does not start or restart the server. Do not delete an existing database or run a seed script against it merely to solve an import/configuration error.

If `REDIS_URL` is configured, start the approved Redis instance and run `./worker.sh` in another backend terminal. Without Redis, jobs run inline. After changing private environment settings, restart the API and configured worker.

### Frontend

In another terminal, from the repository root:

```bash
cd Frontend
npm ci
test -f .env || cp .env.example .env
```

Confirm the frontend's tenant/client/redirect and `VITE_API_SCOPE` settings against the approved Entra registration; the scope must match the protected API. Public `VITE_` build settings must never contain client secrets. Then start the UI:

```bash
npm run dev
```

Open the URL Vite prints, normally `http://localhost:5173`, and sign in with an authorized Microsoft staff account. Normal development still requires real authentication; the browser-test identity mode is development-only test infrastructure.

### AI and captions

Embedding and answer generation are separate stages. Installing only an embedding model does not provide a summary/chat model. Local Ollama setup must match `EMBEDDING_MODEL`, `LLM_PROVIDER`, `LLM_MODEL` and the configured endpoint. A deployed environment uses the provider choices approved by its maintainer; do not assume a local model should be installed on a server.

See [caption setup](docs/youtube-captions.md), [YouTube token renewal](docs/youtube-token-renewal.md), [validated video links](docs/youtube-links.md), and the [current deployment runbook](docs/deploying.md). A failed processing step can preserve the saved sermon and captions. Read the exact stage/error before retrying.

## Testing

Run these commands from the repository root:

```bash
npm --prefix Frontend test
npm --prefix Frontend run build
npm --prefix Frontend run e2e -- --project=chromium
(cd Backend && poetry run pytest -q)
```

Vitest/Testing Library cover frontend logic and components; pytest covers backend contracts and persistence; Playwright covers the browser journeys. CI also runs Biome and a real Flask smoke test. The normal frontend unit command includes coverage and requires at least 55% lines and 55% branches. The backend gate requires 90% lines and 80% branches independently.

For a complete local browser run, install the matching browser builds first:

```bash
(cd Frontend && npx playwright install --with-deps)
npm --prefix Frontend run e2e -- --workers=2
```

Use the Playwright version pinned by the frontend lockfile. A successful run exits with status 0.

For the real Flask smoke, first install the backend environment, then from `Frontend` in Linux/Git Bash:

```bash
export TFH_E2E_PYTHON="$(cd ../Backend && poetry env info --executable)"
npm run e2e:integration
```

The smoke harness uses a disposable database. Mocked browser tests do not establish live Microsoft access, YouTube permissions, cloud-provider behavior or client acceptance.

Find browser reports in `Frontend/playwright-report/` and `Frontend/test-results/`, including integration subfolders for the real-API smoke. See [testing and coverage](docs/testing-and-coverage.md), [GitHub Actions](https://github.com/TFH-Web/TFH-Sermon-Hub/actions) and the [seven-journey verification notes](docs/testing/TFH-665.md). Generated coverage reports and private test data should not be committed. The team's November system test report covers 13 cases on an earlier revision. Check its recorded revision when comparing results with v1.0.0.

## Deployment and maintenance

Production serves the built React frontend through NGINX and routes API requests to Flask/Gunicorn. Redis and RQ handle background jobs. The [deployment runbook](docs/deploying.md#redeploy-a-reviewed-change-maintainers) covers building a reviewed release, verifying backups before migration, applying the release and checking health. The [rollback and restore procedure](docs/deploying.md#actually-restore-or-roll-back-planned-maintenance-only) covers recovery.

Use the [production launch record](docs/production-launch.md) for DNS, TLS and Microsoft Entra setup, and the [administrator guide](docs/admin-guide.md) for operational workflows.

## Documentation and handoff

- [Staff administrator guide](docs/admin-guide.md)
- [Authentication and role configuration](docs/authentication.md)
- [Sermon editing and summary behavior](docs/sermon-edits.md)
- [Testing and coverage](docs/testing-and-coverage.md)
- [Deployment, backups and recovery](docs/deploying.md)
- [Production readiness](docs/production-launch.md)
- [Client acceptance record](docs/testing/sprint9-client-acceptance.md)

Formal course manuals, signed delivery acceptance and private signing audit reports are team/client artifacts. Publish only their approved share links or sanitized public documentation; do not add signatures or private contact information to Git by default.

# Changelog

## Upcoming

## v0.15.4

### 🚀 Enhancement

- Every error or rate-limit warning about a GitHub GraphQL response now ends with the ID that GitHub gave the request, from its `X-GitHub-Request-Id` header. GitHub Support can use it to trace a failed request. This covers `historia update github` and the project commands. ([#226](https://github.com/CodyCBakerPhD/historia/pull/226))

### 🐛 Bug Fix

- `historia project populate --status ""` now derives each item's status, as if `--status` were left out. An empty status used to be looked up as a status name, and since no option matched, each new item was added without its derived status, dates or Members. A Docker action always passes its args, so this lets a workflow action offer an optional `status` input. ([#230](https://github.com/CodyCBakerPhD/historia/pull/230))
- A GraphQL request that GitHub answers with `200` and an empty body is now retried with the same backoff as a server error. This applies to `fetch_info_for_date` and the project commands. A single such response used to abort `historia update github` and fail the daily scheduled run. `create_project_page` checks whether the project was already made before it posts again. ([#226](https://github.com/CodyCBakerPhD/historia/pull/226))
- The searches behind `prs_assigned`, `prs_review_requested`, `prs_reviewed` and `issues_assigned` now also require the item to have been created on or before the date. They used to match every item updated since the date, a set that grows every day for a date in the past. GitHub search returns only the first 1,000 results, so for an old date the items that could hold that day's activity were often never reached. For 2026-02-07, the four searches matched 4,643 items. All 86 of the assigned pull requests that existed that day fell outside the first 1,000 results. The four searches now match 291 items. A search that still matches more than 1,000 items now warns that the rest were not checked. ([#227](https://github.com/CodyCBakerPhD/historia/pull/227))
- `update` and `historia update github` no longer fetch a quiet day again on every run. An info type with no activity on a day writes no file, so the next run could not tell that the day had been checked, and every such day in the `--recency` window was fetched again. The date and info type are now listed in `empty-results.txt` in the user's folder, and later runs skip them unless they overwrite, as they do for the two most recent days. Day folders and their files are unchanged, and older versions of historia ignore the new file. ([#228](https://github.com/CodyCBakerPhD/historia/pull/228))



## v0.15.0

### 🚀 Enhancement

- `dump_info_for_date` now returns whether the GitHub API rate limit was hit, as its docstring already said. It used to return `None`. `update` likewise returns whether any day hit the rate limit. ([#214](https://github.com/CodyCBakerPhD/historia/pull/214))
- Added `historia.project.get_project_info`, which returns a `ProjectInfo` named tuple with a project's node ID and the IDs of its Status (with options), Start date, End date, and Members fields. A field the project lacks has `None` as its ID. ([#215](https://github.com/CodyCBakerPhD/historia/pull/215))
- When `historia update github` runs as a GitHub Actions step, it now sets a `rate-limited` step output to `true` or `false`, and a rate-limited run gets a warning annotation. A workflow can use the output to raise an alert when runs keep hitting the rate limit, since the run itself still succeeds. ([#223](https://github.com/CodyCBakerPhD/historia/pull/223))

### 🐛 Bug Fix

- `historia project populate --members` no longer overwrites an item's stored Members text when that value lies past the item's first 20 field values. Every nested list historia reads from a project now fetches all of its pages. That covers fields, field values, assignees, review requests and workflows. So `transition` no longer skips items, a Status field is always found, and every auto-close workflow triggers the safety prompt. ([#221](https://github.com/CodyCBakerPhD/historia/pull/221))
- `update` and `historia update github` now count days in UTC, the calendar of the GitHub data they match. On a machine ahead of UTC, the previous UTC day used to fall outside the two refreshed days and was never refreshed. ([#221](https://github.com/CodyCBakerPhD/historia/pull/221))
- `create_project_page` and `historia project create` no longer leave a half-made project behind. If adding a date field or setting the visibility fails, the new project is deleted again. A request that fails in transit is retried only after checking that it did not already take effect, so a retry never makes a second project or field. A non-JSON response now raises a clear `RuntimeError`. A rate limit now raises a `RuntimeError` after its warning, like the rest of `historia.project`, instead of returning an empty dictionary. ([#221](https://github.com/CodyCBakerPhD/historia/pull/221))
- Every CLI command now reports an error in red and exits with code 1, without a traceback. This includes `project create`, which used to exit 0 when rate limited, `update github`, and a connection that keeps failing. `update github` still exits 0 when it hit the rate limit, since it keeps fetching the other days, but now says so in yellow. ([#221](https://github.com/CodyCBakerPhD/historia/pull/221))
- `update_project_item_members` and `historia project update members` no longer drop names from the Members field. They used to replace it with the current assignees and pending review requests. GitHub clears a review request once the review is submitted, so a reviewer vanished from Members. The members of an item are now its author, its assignees, the users with a pending review request, and the users who submitted a review, the same kinds of involvement `update github` records. They are added to the current value, which is never shortened, and an item whose value would not change is no longer rewritten. ([#222](https://github.com/CodyCBakerPhD/historia/pull/222))

### 📝 Documentation

- Fixed docstrings and comments that contradicted the code. `_parse_project_url` handles three URL formats, not two. The `_get_project_info` summary now names the Members field. The `Raises` section of `_check_graphql_response` now says that a 403 raises as well as warns. The `public` default of `create_project_page` is written like the other defaults. ([#214](https://github.com/CodyCBakerPhD/historia/pull/214))
- Added the `Raises` and `Returns` sections that the new docstring checks found missing, and a docstring for every module. The four public packages now describe their members in `help()`, which used to show only the function signatures. Every command and command group now has a description, which `--help` shows. ([#214](https://github.com/CodyCBakerPhD/historia/pull/214))

### 🔩 Dependency Updates

- Dropped the unused `hatch-vcs` build requirement. The version is set statically in `pyproject.toml`, so every build downloaded `hatch-vcs` and `setuptools-scm` without using them. ([#211](https://github.com/CodyCBakerPhD/historia/pull/211))

### 🏠 Internal

- Updated the pre-commit hooks, ignoring ruff's newly stable CPY001 copyright-header rule for now. ([#203](https://github.com/CodyCBakerPhD/historia/pull/203))
- Removed lint and format settings that had no effect. These were black's `include` and `extend-exclude`, the ruff ignores for `T201` and `TRY003`, and the tutorial conftest's per-file ruff ignores, which became unnecessary once its pytest hook gained a docstring. ([#211](https://github.com/CodyCBakerPhD/historia/pull/211))
- Black now targets Python 3.10, the oldest version the package supports, instead of 3.12. This also stops the "Python 3.11 cannot parse code formatted for Python 3.12" warning on every pre-commit run. ([#211](https://github.com/CodyCBakerPhD/historia/pull/211))
- Ruff's `exclude` is now `extend-exclude`, so it keeps ruff's default excludes and a plain `ruff check .` no longer lints local virtual environments or build output. ([#211](https://github.com/CodyCBakerPhD/historia/pull/211))
- Removed source comments that restated the line below them, and renamed the `entity` locals in `_format_graphql_queries` to `info_type`, as the rest of the package calls them. ([#214](https://github.com/CodyCBakerPhD/historia/pull/214))
- Docstrings are now checked against the code they document. Ruff's DOC rules flag a missing or extra `Returns` or `Raises` section, and numpydoc's validation hook checks public names against the numpy docstring standard. Ruff alone never flagged a public function with no docstring, because every source module's name starts with an underscore. ([#214](https://github.com/CodyCBakerPhD/historia/pull/214))
- `_get_project_info` now returns a `ProjectInfo` named tuple instead of a six-item tuple, so its callers read each field by name rather than unpacking all six. Data models now live in one module, `historia/_models.py`. ([#215](https://github.com/CodyCBakerPhD/historia/pull/215))
- `add_to_project` passes typed models to its helpers instead of the `item_values` and `project_values` dicts. `_get_item_info` returns an `ItemInfo` named tuple, which joins `ProjectInfo` in `historia/_models.py`. This removes 11 `typing.cast` calls and two guards that no input could reach. ([#216](https://github.com/CodyCBakerPhD/historia/pull/216))
- Removed three duplications in the project and data code. The end-date rule for project items lives in one helper instead of two copies, the three functions that read the history JSON files share one walker, and `INFO_TYPES` is derived from the `InfoType` literal instead of repeating its six names. ([#217](https://github.com/CodyCBakerPhD/historia/pull/217))
- The seven project queries that were written once for user projects and once for organization projects now exist once each, with the owner's root field filled in. A change to one of them, such as a field's page size, is now made in one place. ([#218](https://github.com/CodyCBakerPhD/historia/pull/218))
- The `GITHUB_TOKEN` check and the GraphQL retry loop now live in one new module, `historia/_github.py`. The token check and the Authorization header were built in seven places, and the retry loop was written twice with its attempt count and backoff declared in each copy. Each module keeps its own rule for which failures are worth retrying. ([#219](https://github.com/CodyCBakerPhD/historia/pull/219))
- The project commands share their `--url`, `--placeholder` and `--yes` options, the closing-workflow warning and prompt, and the handling that reports an API error in red and exits with code 1. Each was written out once per command, and the two closing-workflow checks had drifted apart in form. Every command's `--help` and output is unchanged. ([#220](https://github.com/CodyCBakerPhD/historia/pull/220))

## v0.13.0

### 🚀 Enhancement

- Pull requests where review was requested from the user, or that the user reviewed, are now fetched as two new info types, `prs_review_requested` and `prs_reviewed`. A requested reviewer who was neither author nor assignee used to have no record of the pull request. Like the `assigned` types, each searches for candidates updated on or after the date. It keeps those with a review request to the user, or a review submitted by the user, on that date. Each candidate's last 100 timeline events are read, up from 20 for the `assigned` types, since every inline comment and bot review on a busy pull request counts as an event. ([#200](https://github.com/CodyCBakerPhD/historia/pull/200))

## v0.12.2

### 🐛 Bug Fix

- `fetch_info_for_date` now retries a GraphQL request that gets a server error (any 5xx status) or a dropped connection, with exponential backoff over up to five attempts, before giving up. GitHub's edge occasionally answers a single request with an HTML `502 Bad Gateway` page. That one response used to abort the whole fetch and fail the daily scheduled run, even though a repeat of the same request succeeds. ([#191](https://github.com/CodyCBakerPhD/historia/pull/191))
- The project commands (`historia project populate` and the others built on `add_to_project`) now retry a GraphQL request the same way, with exponential backoff over up to five attempts. They also retry a `200` response whose only error is GitHub's generic "Something went wrong while executing your query". A single such response while adding an item to the project used to abort the populate step and fail the daily scheduled run.
- `historia project populate` now follows items that have moved since they were recorded. Transferring an issue to another repository, or renaming or transferring a repository, changes the URL of each item it moves, and GraphQL finds nothing at the old URL. Those items used to be skipped without a word and retried on every run. The old URL is now looked up through the REST API, which follows GitHub's redirect, and the item is added under its current URL unless the project already has it there. With `--members`, the usernames recorded under the old URL are merged into that item. The history files are then rewritten to record the item at its current URL, so later runs find it directly. A recorded URL that still leads nowhere, such as a deleted issue, is left as it is and now listed in a warning instead of being skipped silently. ([#193](https://github.com/CodyCBakerPhD/historia/pull/193))

### 🔩 Dependency Updates

- Dropped the `pynacl` and `packaging` runtime dependencies and the `pyyaml` development dependency, which only the setup wizard and its tests used. ([#194](https://github.com/CodyCBakerPhD/historia/pull/194))

### 🏠 Internal

- Removed `historia setup automation` and `historia.setup.provision_automation`, deprecated since v0.10.14. Step 6 of the tutorial shows the workflow to add by hand instead. This is a breaking change for anything that runs the command or calls `provision_automation`. ([#194](https://github.com/CodyCBakerPhD/historia/pull/194))
- Dropped the daily link checker excludes that only existed for URLs in the setup wizard's template and tests. ([#194](https://github.com/CodyCBakerPhD/historia/pull/194))
- Widened the daily link checker's exclude for the fake `owner/repo` item URLs in the tests to cover `old-` and `new-` versions of either name, which the tests for moved items use. ([#193](https://github.com/CodyCBakerPhD/historia/pull/193))

## v0.11.2

### 🐛 Bug Fix

- Fixed the `prs_assigned` and `issues_assigned` searches, which never returned anything. They filtered on `assigned:DATE..DATE`, which is not a GitHub search qualifier, so GitHub matched it as literal text and found nothing. GitHub search has no qualifier for the date of assignment, so they now search for items the user is assigned to that were updated on or after the date, read each item's assignment events from its timeline, and keep the items with an assignment to the user on that date. The candidate search is paginated. ([#189](https://github.com/CodyCBakerPhD/historia/pull/189))

### 🏠 Internal

- The remote tests no longer run on pull requests from forks. GitHub does not expose repository secrets to those runs, so the job had no token and failed every fork PR with `401 Bad credentials` regardless of its contents. The daily scheduled run still covers the remote tests on `main`. ([#190](https://github.com/CodyCBakerPhD/historia/pull/190))

## v0.11.1

### 🚀 Enhancement

- Commands that take options now print their full help when invoked without arguments, matching how groups already list their subcommands. `historia project transition` and friends no longer print only a short usage line and a `Missing option` error. `historia setup automation` is unchanged, since it takes no options and is meant to be run bare. ([#181](https://github.com/CodyCBakerPhD/historia/pull/181))
- Moved the workflow actions to [`CodyCBakerPhD/historia-action`](https://github.com/CodyCBakerPhD/historia-action) and deleted `action/`. They are versioned by their own interface there and pin the container image they run, so a release here no longer rewrites them and the tutorial no longer names a package version. Workflows should reference `CodyCBakerPhD/historia-action@v0`. Tags up to `v0.10.15` still carry the old in-repository actions and keep working. ([#182](https://github.com/CodyCBakerPhD/historia/pull/182))
- Added `--recency` to `historia project update dates`, bounding the pass to items created or closed within that many most recent days. Both dates an item derives come from its creation and close timestamps, so an item untouched over that window is only ever written back the value it already holds. Without the option the command issues two GraphQL mutations for every item on the board on every run, which exhausts the hourly GraphQL budget on a board of a few thousand items. Omitting it still updates every item, which is what a first run or a backfill needs. ([#183](https://github.com/CodyCBakerPhD/historia/pull/183))
- Removed the `historia_spec` parameter from `provision_automation` and its wizard prompt, along with the PyPI lookup and specifier validation that only served it. The generated workflow is now a single reference to the action, which pins its own image, so no package version appears in it. This is a breaking change for anything calling `provision_automation` with `historia_spec`. ([#182](https://github.com/CodyCBakerPhD/historia/pull/182))

### 🏠 Internal

- The released container image is now tagged with the version in `pyproject.toml` rather than with the release tag name. The image is built from the tree at that tag, so those can disagree, as they did when `v0.10.15` was cut on a tree bumped to `0.10.16`. An image named for one version while holding another is silent, and the actions pin these images by exact version. A mismatch also emits a warning on the release run. ([#184](https://github.com/CodyCBakerPhD/historia/pull/184))

### 🐛 Bug Fix

- Fixed the tutorial advertising a version that had never been released. It pointed at `v0.10.17`, which has no tag and no container image, so a reader copying the workflow got an action that could not resolve. ([#182](https://github.com/CodyCBakerPhD/historia/pull/182))

## v0.10.15

### 🚀 Enhancement

- `CodyCBakerPhD/historia/action` now checks out and pushes the data repository with the workflow's own `GITHUB_TOKEN` instead of the personal access token, so the personal token never pushes anywhere. For a board owned by an organization, `token` can be a fine-grained token limited to selected repositories, read-only on them, with the organization's `Projects` permission. For a board owned by a user account it must be a classic `project`-scoped token, plus `repo` for private repositories, because GitHub offers no fine-grained permission for user-owned Projects. This is a breaking change for workflows already using the action: the job must grant `permissions: contents: write`, as the action README's new Setup section and the workflow generated by `historia setup automation` now do. ([#180](https://github.com/CodyCBakerPhD/historia/pull/180))

### 🐛 Bug Fix

- Fixed `tests/test_vendored_actions.py` breaking downstream builds of the `0.10.14` sdist. It imported `tomllib`, which is standard library only from Python 3.11 while this package supports 3.10, and it asserted on `action/` files that a source distribution consumer does not necessarily unpack. The version now comes from `importlib.metadata`, and the module skips itself when `action/` is absent, since it checks repository files rather than anything the installed package carries. ([#179](https://github.com/CodyCBakerPhD/historia/pull/179))

## v0.10.14

### 🚀 Enhancement

- Added `CodyCBakerPhD/historia/action`, a composite GitHub Action that runs the entire scheduled update for a work history data repository in a single `uses:` step. It checks out the repository, fetches recent activity, commits and pushes the new content, populates the project board, refreshes its dates, and force-pushes the compressed archive. A data repository now needs a seventeen-line workflow instead of a ninety-line pipeline. ([#177](https://github.com/CodyCBakerPhD/historia/pull/177))
- Deprecated `historia setup automation`. It still creates the repository, the project board, the secret, and the workflow file, but the workflow it writes is now short enough to add by hand, so the command prints a deprecation notice and will be removed in a future release. ([#177](https://github.com/CodyCBakerPhD/historia/pull/177))
- Added vendored container actions under `action/` (`update-github`, `project-populate`, and `project-update-dates`) that run **Historia** from the pinned GHCR image, and switched the workflow generated by `historia setup automation` to call them. The generated workflow no longer sets up Python, installs the package, or caches anything to do with pip, which removes the install fragility behind the exit code 127 failures entirely. Each action tag pins the image built for that same release, so `@v0.10.14` runs `ghcr.io/codycbakerphd/historia:0.10.14`. ([#177](https://github.com/CodyCBakerPhD/historia/pull/177))
- Removed the `python_version` parameter from `provision_automation` and its wizard prompt, along with the `Requires-Python` and Python classifier lookups that only served it. The generated workflow no longer contains a Python installation to configure, so the setting had nothing left to affect. This is a breaking change for anything calling `provision_automation` with `python_version`. ([#177](https://github.com/CodyCBakerPhD/historia/pull/177))

### 🐛 Bug Fix

- Fixed the workflow generated by `historia setup automation` failing with `historia: cannot execute: required file not found` (exit code 127) once the runner image bumps its Python patch release. The pip cache no longer persists the installed `~/.local` tree, whose console script shebangs point at an interpreter path that no longer exists after such a bump. The `Install historia` step also no longer skips itself on a cache hit, and the cache key no longer relies on `hashFiles` against a workflow file that is never checked out into the workspace. That key silently resolved to an empty hash, making every restore an exact hit, so the install step never ran again and a bumped `HISTORIA_SPEC` had no effect. ([#176](https://github.com/CodyCBakerPhD/historia/pull/176))

### 🏠 Internal

- Fixed the `Daily link checker` workflow failing every run: excluded the `https://api.github.com/user/repos` literal asserted against in `tests/test_setup_automation.py` (a real, auth-only endpoint that always 401s for the unauthenticated link checker), and added `--timeout`/retry flags to reduce transient timeout failures on slow-to-redirect links (e.g. the README's Zenodo DOI).

## v0.10.12

### 🚀 Enhancement

- Added `historia setup automation`, an interactive wizard that provisions the Step 6 CRON-based GitHub Action end to end: it creates or reuses the data repository, optionally creates the project board, uploads the GitHub token as an encrypted repository secret, and commits a fully rendered `.github/workflows/update.yml`. ([#167](https://github.com/CodyCBakerPhD/historia/pull/167))



## v0.10.11

### 🚀 Enhancement

- Added a confirmation prompt to `historia project transition` when the project has enabled workflows that auto-close the underlying GitHub item (e.g., ``Auto-close issue``) on status change. ([#153](https://github.com/CodyCBakerPhD/historia/pull/153))



## v0.10.8

### 🐛 Bug Fix

- Updated `historia project populate` to build the `Adding items to project` iteration from only URLs that are not already in the target project, while preserving member-field merge updates for existing items. ([#147](https://github.com/CodyCBakerPhD/historia/pull/147))
- Reduced `historia project populate --members` runtime by skipping no-op member-field updates for items whose existing `Members` value already matches inferred usernames. ([#151](https://github.com/CodyCBakerPhD/historia/pull/151))

### 🏠 Internal

- Split `Testing (PR)` into separate non-remote and remote jobs. This isolates live service failures in their own check block. ([#149](https://github.com/CodyCBakerPhD/historia/pull/149))



## v0.10.6

### 🐛 Bug Fix

- Fixed `containers/Dockerfile.latest` builds. ([#136](https://github.com/CodyCBakerPhD/historia/pull/136))
- Handled empty or non-JSON GitHub GraphQL responses by raising clear runtime errors instead of crashing with `JSONDecodeError` during `historia update github` and project GraphQL operations. ([#144](https://github.com/CodyCBakerPhD/historia/pull/144))

### 📝 Documentation

- Clarified the tutorial `--start` / `start_date` date-string format as `YYYY-MM-DD` and updated the example value to `2026-02-09` in both CLI and Python snippets. ([#140](https://github.com/CodyCBakerPhD/historia/pull/140))

### 🏠 Internal

- Added failure email notifications to both Docker image workflows (`build_and_upload_docker_image_latest.yml` and `build_and_upload_docker_image_dev.yml`) using the same `dawidd6/action-send-mail` pattern as the daily tests and link checker. ([#136](https://github.com/CodyCBakerPhD/historia/pull/136))
- Added explicit empty-token permissions to the daily link checker notification job so all email-only notify jobs follow the same least-privilege pattern. ([#145](https://github.com/CodyCBakerPhD/historia/pull/145))



## v0.10.5

### 🚀 Enhancement

- Added optional member-assignment mode to project population via `--members` and `historia.project.add_to_project(..., assign_members=True)`. In this mode, new items get a `Members` field value inferred from `username-*` folders and existing project items merge in additional usernames as a deduplicated comma-separated list. ([#117](https://github.com/CodyCBakerPhD/historia/pull/117))
- Added `historia project update members` and `historia.project.update_project_item_members(project_url=...)` to backfill each project's `Members` field from issue assignees and pull-request assignees/reviewers. ([#118](https://github.com/CodyCBakerPhD/historia/pull/118))

### 🐛 Bug Fix

- Prevented the PyPI release workflow from publishing twice when a GitHub Release is created. Publishing a release pushes its tag, which was firing both the `push: tags` and `release: published` triggers simultaneously. Added an `if: github.event_name == 'release'` guard on the publish job so it only runs on the release event, while keeping both triggers for future compatibility. ([#116](https://github.com/CodyCBakerPhD/historia/pull/116))
- Updated `historia project populate` / `historia.project.add_to_project` to detect incompatible mixed `version-*` data directories, warn, and use only the latest version directory during population. ([#134](https://github.com/CodyCBakerPhD/historia/pull/134))

### 🏠 Internal

- Added a regression test that verifies `dump_specific_info` writes to only the active `version-*` cache layout and does not clobber same-day files in other cache layout versions. ([#134](https://github.com/CodyCBakerPhD/historia/pull/134))



## v0.10.2

### 🚀 Enhancement

- Added runtime input type checking to all public API functions via the `beartype` decorator. The covered functions are `historia.github.fetch_info_for_date`, `dump_specific_info`, `dump_info_for_date`, `update`, and `historia.project.add_to_project`, `transition_status`, `update_project_item_dates`, `create_project_page`. Passing arguments of the wrong type now raises a clear `BeartypeCallHintParamViolation` instead of failing later with a confusing error. For example, passing a `str` for a `pathlib.Path` parameter, or a `str` for an `int` parameter, is now caught at the call site. `beartype` is now a runtime dependency. ([#97](https://github.com/CodyCBakerPhD/historia/pull/97))

### 📝 Documentation

- Added Zenodo DOI badge to README.md. ([#111](https://github.com/CodyCBakerPhD/historia/pull/111))
- Pinned the tutorial's live `historia update github` examples to a fixed historical window with `--start` / `start_date` so the remote documentation tests no longer depend on whatever activity happened "today". ([#105](https://github.com/CodyCBakerPhD/historia/pull/105))
- Replaced the README PyPI version badge image source with a stable `img.shields.io` endpoint so the badge renders correctly instead of showing "not found". ([#102](https://github.com/CodyCBakerPhD/historia/pull/102))
- Added a Step 6 to the tutorial showing an example scheduled GitHub Actions workflow that runs the full Historia maintenance loop (data fetch, commit, minified `min` branch refresh, and project board update) on a CRON schedule, and moved the optional minify step out of the numbered flow into a `note` admonition at the bottom of the page. ([#75](https://github.com/CodyCBakerPhD/historia/pull/75))
- Bolded proper-name references to Historia in docs prose for consistency across the tutorial, installation page, docs landing page, and developer guide. ([#81](https://github.com/CodyCBakerPhD/historia/pull/81))

### 🐛 Bug Fix

- Fixed trusted publishing in the PyPI release workflow by granting `id-token: write` so OIDC token exchange succeeds for `pypa/gh-action-pypi-publish`. ([#114](https://github.com/CodyCBakerPhD/historia/pull/114))
- Prevented `historia.project.update_project_item_dates` from failing when a project item is deleted mid-run by skipping only `NOT_FOUND` item-date mutations and continuing with the remaining items. ([#105](https://github.com/CodyCBakerPhD/historia/pull/105))
- Fixed an `IndexError` when a short-form GitHub Project URL (e.g. `https://github.com/{login}/projects/{number}`) was passed to any project command; a new `_parse_project_url` helper now handles both the short user format and the long `users`/`orgs` formats. ([#77](https://github.com/CodyCBakerPhD/historia/pull/77))

### 🚀 Enhancement

- Simplified the cache path version segment to a dedicated single-digit layout version that starts at `1`. Cache layout bumps are now decoupled from the package release version. ([#85](https://github.com/CodyCBakerPhD/historia/pull/85))
- Retired the `historia data minify` CLI/API. Updated the tutorial CRON automation to build a compressed archive with `tar -czf content.tar.gz content/` and to use standard-library tarball retrieval instructions. ([#86](https://github.com/CodyCBakerPhD/historia/pull/86))
- Removed the now-unused `request-graphql/` directory level from the dump layout (between `username-<login>/` and `year-<yyyy>/`). All Historia data is fetched via GraphQL, so the REST/GraphQL distinction is no longer needed and the path tree is now one segment shallower. The `historia data minify` and `historia project populate` CLIs (and their Python equivalents) now expect the `username-<login>` directory directly. ([#73](https://github.com/CodyCBakerPhD/historia/pull/73))
- Unpacked GitHub data update paths by promoting the CLI group to `historia update github` and exposing the API at `historia.github.update(...)`, and updated API docs autosummary entries so subgroup pages appear in the generated toctree. ([#89](https://github.com/CodyCBakerPhD/historia/pull/89))

### 🏠 Internal

- Split the CI test suite into two separate workflows. `testing.yml` now runs only non-remote tests and `testing_remote.yml` runs only remote-marked tests. Both are triggered on pull requests so remote connectivity failures no longer block merging. The daily schedule runs both workflows and sends separate failure notification emails per suite. ([#112](https://github.com/CodyCBakerPhD/historia/pull/112))
- Expanded daily link-checker excludes for known placeholder and authentication-required API URLs in source and tests so line-level false positives no longer fail the workflow. ([#103](https://github.com/CodyCBakerPhD/historia/pull/103))
- Updated the daily link-checker workflow to ignore GitHub blob source-line URLs under `src/` so line-annotated self-links do not trigger false-positive failures. ([#100](https://github.com/CodyCBakerPhD/historia/pull/100))
- Tagged live-service tests with the `remote` marker and applied it to the integration and tutorial Sybil suites so remote-dependent coverage is easier to find and select. ([#98](https://github.com/CodyCBakerPhD/historia/pull/98))
- Added Sybil integration to test all Python and CLI code blocks in the tutorial documentation. All placeholder values (`[user]`, `[project url]`, `[org or user]`) are replaced with live test values; outbound API calls are mocked via `unittest.mock.patch`; and the network-dependent Python snippet is skipped with a Sybil `skip` directive. ([#91](https://github.com/CodyCBakerPhD/historia/pull/91))
- Required positional-only (`/`) usage for atomic single-input functions, including `_parse_project_url`, `_collect_unique_urls`, and `move_done_to_history`, and documented the signature rule in `AGENTS.md`. ([#90](https://github.com/CodyCBakerPhD/historia/pull/90))
- Removed `move_done_to_history` entirely; the identical behavior is now available via `historia.project.transition_status(project_url=..., current_status="DONE", new_status="History")`. ([#92](https://github.com/CodyCBakerPhD/historia/pull/92))
- Fixed the `Build and upload latest release Docker image to GHCR` workflow, which is triggered via `workflow_run` after `Release to PyPI`: the release tag is now resolved from the latest published GitHub release (rather than the empty `github.event.release.tag_name`), so the checkout uses the released tag and the versioned image tag is no longer constructed as `ghcr.io/<repo>:` (which `docker tag` rejected as an invalid reference). Also gated the job on the upstream workflow's success. ([#70](https://github.com/CodyCBakerPhD/historia/pull/70))



## v0.6.0

### 🚀 Enhancement

- All public and private functions accepting more than one argument now require keyword usage via the `(*, ...)` syntax, eliminating positional argument call sites and clarifying every call. ([#67](https://github.com/CodyCBakerPhD/historia/pull/67))
- Added a `start_date` keyword argument to `historia.data.github.update`, exposed as `--start` on `historia data update github`, that overrides the "today" anchor used to count backwards, primarily so the iteration order can be exercised deterministically. ([#68](https://github.com/CodyCBakerPhD/historia/pull/68))
- Added a `--version` flag to the `historia` CLI that prints the installed package version. ([#66](https://github.com/CodyCBakerPhD/historia/pull/66))

### 🏠 Internal

- Removed the `FBT001` / `FBT002` ruff suppressions from the global `ignore` list now that boolean parameters (e.g. `overwrite` on `historia.data.github.dump_specific_info` / `dump_info_for_date`) are keyword-only; `FBT001` is suppressed only for `tests/**/*.py` because `pytest.mark.parametrize` requires positional parameters. ([#67](https://github.com/CodyCBakerPhD/historia/pull/67))
- Resolved the test TODO list in `tests/test_api_fetch.py` by adding direct tests for empty-day folder skipping, `overwrite=True` replacing existing files, `overwrite=False` preserving existing files, and a deterministic `historia.data.github.update` flow using the new `start_date` kwarg; relaxed the now-unused `FIX002` / `TD002` / `TD003` ruff suppressions on `tests/**/*.py`. ([#68](https://github.com/CodyCBakerPhD/historia/pull/68))

- Moved developer-only dependencies (`pytest`, `pre-commit`, `ipython`) out of the runtime `dependencies` list and into a new `dev` dependency group, so end users no longer pull them in on `pip install historia`. Install them for development with `pip install -e . --group dev`. ([#65](https://github.com/CodyCBakerPhD/historia/pull/65))

- Documented or released most of the per-rule entries in the ruff `ignore` list: rules with no remaining violations were dropped, tests-only and docs-only suppressions were moved into `[tool.ruff.lint.per-file-ignores]`, and every remaining global ignore now has an inline comment explaining why it is suppressed. ([#58](https://github.com/CodyCBakerPhD/historia/pull/58))
- Released the `DTZ005` / `DTZ011` ruff suppressions by attaching the system timezone to the two `datetime.now()` / `date.today()` call sites (`docs/conf.py` copyright year and the GitHub data-update CLI's "today" anchor). ([#58](https://github.com/CodyCBakerPhD/historia/pull/58))
- Released the `EM101` ruff suppression by assigning string-literal exception messages to a local variable before `raise`. ([#58](https://github.com/CodyCBakerPhD/historia/pull/58))
- Released the `PT030` ruff suppression by adding a `match=` parameter to every `pytest.warns(UserWarning)` call site. ([#58](https://github.com/CodyCBakerPhD/historia/pull/58))
- Updated the PyPI release workflow to also trigger on `v*` tag pushes so PyPI uploads occur when a tag is cut, in addition to GitHub release publication. ([#57](https://github.com/CodyCBakerPhD/historia/pull/57))
- Added a Version Check GitHub Actions workflow that fails pull requests touching `src/**` or `pyproject.toml` if the project version in `pyproject.toml` is not bumped relative to the base branch. ([#58](https://github.com/CodyCBakerPhD/historia/pull/58))



## v0.5.8

### 📝 Documentation

- Added tutorial to the docs showing step-by-step usage of the CLI and Python API for data collection, minification, project creation, population, date updates, and status transitions. ([#50](https://github.com/CodyCBakerPhD/historia/pull/50))
- Added AI usage addendum to the developer guide covering commit co-authorship requirements when AI tools contribute to commits, and updated `AGENTS.md` with the co-authorship rule. ([#48](https://github.com/CodyCBakerPhD/historia/pull/48))
- Added the Historia logo to the README and documentation landing page, and configured docs rendering so the landing-page logo remains non-clickable without the dark-mode background wrapper. ([#39](https://github.com/CodyCBakerPhD/historia/pull/39))
- Added a centered README badge block for PyPI version, supported Python versions, CI workflows, coverage, and license status. ([#37](https://github.com/CodyCBakerPhD/historia/pull/37))
- Added basic developer documentation page that embeds `AGENTS.md` content via MyST include directive. ([#44](https://github.com/CodyCBakerPhD/historia/pull/44))
- Added Sphinx documentation scaffolding with the PyData theme, API autodocs, and Read the Docs configuration for hosted docs builds. ([#19](https://github.com/CodyCBakerPhD/historia/pull/19))
- Added a GitHub icon link to the docs navbar for quick navigation back to the repository, and removed the "Show Source" page links that exposed raw HTML output. ([#42](https://github.com/CodyCBakerPhD/historia/pull/42))
- Set Sphinx Python signature rendering options to use Black-style wrapping behavior in API docs output. ([#19](https://github.com/CodyCBakerPhD/historia/pull/19))

### 🚀 Enhancement

- Generalized project status transitions so `historia project transition` can move items from any source status to any destination status via `--status` and `--new`. ([#47](https://github.com/CodyCBakerPhD/historia/pull/47))
- Simplified CLI option names to dash-free forms (for example `--url` and `--placeholder`) while preserving snake_case keyword routing in command handlers. ([#46](https://github.com/CodyCBakerPhD/historia/pull/46))
- Added data-update routing at `historia data update github ...`, with GitHub-specific data APIs nested under `historia.data.github` (including `historia.data.github.update(...)`), and exposed `historia._cli.historia_data_update_cli` for plugin-oriented extension. ([#38](https://github.com/CodyCBakerPhD/historia/pull/38))
- Removed REST request modes and related logic so data collection now consistently uses GitHub GraphQL APIs. ([#6](https://github.com/CodyCBakerPhD/historia/pull/6))
- Reorganized the CLI into nested `data` and `project` command groups, including `historia project update dates`, so operations were grouped by type and better mirrored API structure. ([#12](https://github.com/CodyCBakerPhD/historia/pull/12))
- Added mirrored API submodule groupings at `historia.data` and `historia.project` (including `historia.project.update`) to align import paths with the CLI domain structure. ([#12](https://github.com/CodyCBakerPhD/historia/pull/12))
- Limited top-level `historia` exports to submodules (`historia.data`, `historia.project`) so package imports consistently follow domain-grouped API paths. ([#12](https://github.com/CodyCBakerPhD/historia/pull/12))
- Renamed the root CLI function to `historia_cli` and exposed it for plugin integrations as both `historia._cli.historia_cli` and `historia.historia_cli`, while preserving private aliases. ([#12](https://github.com/CodyCBakerPhD/historia/pull/12))
- Unpacked project date updates to `historia.project.update_project_item_dates` and removed the `historia.project.update` submodule layer entirely. ([#34](https://github.com/CodyCBakerPhD/historia/pull/34))

### 🐛 Bug Fix

- Fixed GraphQL rate-limit handling to return an empty result set without raising key errors, and updated tests to be deterministic/offline-compatible. ([#6](https://github.com/CodyCBakerPhD/historia/pull/6))
- Fixed Sphinx API reference pages to render autodoc content for documented module members instead of appearing empty under the toctree. ([#19](https://github.com/CodyCBakerPhD/historia/pull/19))

### 🏠 Internal

- Expanded ruff lint rules to `select = ["ALL"]` and resolved all newly enabled violations, including adding request timeouts, fixing exception chaining, converting to absolute imports, and collapsing implicit string concatenations. ([#48](https://github.com/CodyCBakerPhD/historia/pull/48))
- Added mypy via pre-commit mirror for static type checking, with all pre-existing type errors resolved. ([#45](https://github.com/CodyCBakerPhD/historia/pull/45))
- Added a scheduled daily link checker workflow using `lycheeverse/lychee-action` that scans all Markdown, RST, and Python files for broken links, with a separate email notification track to distinguish failures from daily test failures. ([#51](https://github.com/CodyCBakerPhD/historia/pull/51))
- Added GHCR Dockerfiles and GitHub Actions workflows to publish `dev` and release-tagged `latest` container images. ([#36](https://github.com/CodyCBakerPhD/historia/pull/36))
- Added a GitHub Actions release workflow to automatically build and publish packages to PyPI when a release is published. ([#32](https://github.com/CodyCBakerPhD/historia/pull/32))
- Enhanced CLI tests to cover all commands (`data minify`, `project populate`, `project transition`), failure/error paths, and subgroup help output, using parametrize for exception-type variants. ([#33](https://github.com/CodyCBakerPhD/historia/pull/33))
- Rewrote repetitive API export tests to use pytest parametrization and reduce duplication. ([#17](https://github.com/CodyCBakerPhD/historia/pull/17))
- Added Codecov integration to track test coverage on every pull request. ([#18](https://github.com/CodyCBakerPhD/historia/pull/18))
- Added a scheduled daily testing workflow that reuses the shared testing workflow via `workflow_call` to avoid duplicate CI configuration. ([#29](https://github.com/CodyCBakerPhD/historia/pull/29))
- Added email notification to the daily tests workflow to alert on failures via `dawidd6/action-send-mail`. ([#40](https://github.com/CodyCBakerPhD/historia/pull/40))

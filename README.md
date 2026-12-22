# Mission Control

I’m **LaVon Rutledge**. I built Mission Control to help teams decide which engineering software problems to tackle first. When someone says an engineering change takes too long, I want to see where it stalls, how often it happens, and what could prevent the next delay.

Each of the five apps runs on its own. Together, they let a product owner trace a request back to an interview, a change record, a support ticket, or an application decision. Code calculates scores and deadlines. AI helps organize evidence and draft recommendations. People review the proposed changes.

[What works](#what-works) · [Current limits and planned work](#current-limits-and-planned-work) · [How the apps connect](#how-the-apps-connect) · [Run locally](#running-the-suite)

## Watch the demo

The walkthrough starts with eight fictional interviews. A recurring complaint about slow engineering changes leads to a review of returned change orders and a proposed fix in Backlog Pilot’s inbox.

[![Mission Control highlights showing ranked problems, returned changes, license renewals, and the shared inbox](media/highlights.webp)](media/mission-control-suite-demo.mp4)

[**Full demo (4:50)**](media/mission-control-suite-demo.mp4) · [Smaller video](media/mission-control-suite-demo-web.mp4) · [Captions](media/mission-control-suite-demo.vtt) · [Screenshots](#a-tour)

**How the demo works** — All five apps run locally on fictional data. They calculate results, check sources, and exchange requests. AI responses come from recordings. The demo uses a mock tracker, a fictional directory, and simulated message delivery. With those settings, no changes reach external systems.

## What works

This repository holds the tour, documentation, and recording scripts. Each app name links to its source code and setup instructions.

| App | What you can do |
| --- | --- |
| [**Leadership Pilot**](https://github.com/aenealabs/leadership-pilot) | Rank problems from interviews, trace them to quotes, and plan the first 90 days. Combine roadmap, risk, and budget data to flag problems and review a weekly update with citations. |
| [**PLM Insight**](https://github.com/aenealabs/plm-insight) | Check parts and bills of materials in product lifecycle management (PLM) exports for duplicates and missing data. Measure where engineering changes wait and review why approvers send them back. |
| [**Support Pilot**](https://github.com/aenealabs/support-pilot) | Check answers against quoted articles, group recurring tickets, and find gaps in the knowledge base. Review proposed causes and publish approved articles locally. |
| [**App Portfolio**](https://github.com/aenealabs/app-portfolio) | Compare overlapping applications and decide which to keep, migrate, or retire. Check quoted contract terms, identify unused seats, and calculate renewal notice deadlines. |
| [**Backlog Pilot**](https://github.com/aenealabs/backlog-pilot) | Draft epics, features, and stories from a request. Check quotes and possible duplicates, rank features by Weighted Shortest Job First (WSJF), and plan approved work against quarterly capacity. |

## Current limits and planned work

**Offline AI covers recorded examples.** You can use the supplied scenarios without an AI account. AI tasks with new inputs require a matching recording or a configured provider such as Claude. Receiving a request in the inbox and generating a draft from it are separate steps.

- **Leadership Pilot** replays a weekly update for the original sample data. Outlook, Teams, and Slack delivery is simulated by default. Sending an approved update requires [live delivery settings](https://github.com/aenealabs/leadership-pilot#what-m3-adds).
- **PLM Insight** exports approved corrections as CSV for a steward to apply. It does not write directly to PLM. A read-only summary of data quality and change cycle time for Leadership Pilot is [planned](https://github.com/aenealabs/plm-insight#roadmap).
- **Support Pilot** groups imported tickets without a live service desk connection. When articles cannot support an answer, it prepares text for the user to file a ticket. The [next milestone](https://github.com/aenealabs/support-pilot#roadmap) focuses on refining the existing workflows.
- **App Portfolio** can read Active Directory group counts when configured. A domain sign-in alone cannot establish whether someone used a particular app. [Planned work](https://github.com/aenealabs/app-portfolio#roadmap) includes AI explanations for individual application decisions and a vendor risk view.
- **Backlog Pilot** can push approved items to Jira or Azure DevOps when configured. Tests for both trackers, Claude on Microsoft Foundry, and Entra ID sign-in use simulated responses. [Live validation is pending](https://github.com/aenealabs/backlog-pilot#enterprise-deployment).

## How the apps connect

```mermaid
flowchart LR
    L[Leadership Pilot] -->|Interview findings| I[Backlog Pilot inbox]
    P[PLM Insight] -->|Prevention requests| I
    S[Support Pilot] -->|Recurring problems| I
    A[App Portfolio] -->|Migration or retirement work| I
    I -->|Product owner drafts and reviews| D[Draft backlog]
    D -->|Human approval| B[Backlog and roadmap]
    B -->|Read-only roadmap| L
```

Each inbox item includes a link to its source. A product owner can dismiss a request or draft work for approval. Only approved work can reach the configured tracker. Leadership Pilot can also propose personas for separate review in Backlog Pilot’s persona library.

**Verified locally** — All four source apps sent items to Backlog Pilot’s inbox. Each link opened its source page. Leadership Pilot retrieved the roadmap and submitted a new persona for review. All four bundled Backlog Pilot scenarios produced drafts. These checks used no live enterprise services.

## Running the suite

Start with one app. For example, to try Backlog Pilot on macOS or Linux with Python 3.12 and Git, run these commands in a terminal.

```bash
git clone https://github.com/aenealabs/backlog-pilot.git
cd backlog-pilot
python3.12 -m venv .venv
.venv/bin/python -m pip install -e ".[dev]"
cp .env.example .env
.venv/bin/python -m backlog_pilot.app
```

Open [Backlog Pilot locally](http://127.0.0.1:8000), select **ECO approvals are too slow**, and choose **Draft backlog**. Use the scenario as written to match its recorded response.

<details>
<summary><strong>Connect all five apps locally</strong></summary>

Follow each app’s setup instructions and run each in a separate terminal. The [shared package](https://github.com/aenealabs/mission-control-common) supplies the menu, Help pages, and styling.

**Navigation.** Set the same `MISSION_CONTROL_APPS` value in each app’s local `.env` file. This adds menu links.

```dotenv
MISSION_CONTROL_APPS="Backlog Pilot=http://127.0.0.1:8000, Leadership Pilot=http://127.0.0.1:8010, PLM Insight=http://127.0.0.1:8020, Support Pilot=http://127.0.0.1:8030, App Portfolio=http://127.0.0.1:8040"
```

**Data exchange.** Set the token variables below to the same private value in their respective local environments. Keep the value out of version control. The four sending apps also need Backlog Pilot’s address.

| App | Local port | Token variable | Connection setting |
| --- | --- | --- | --- |
| Backlog Pilot | 8000 | `BP_SUITE_TOKEN` | `BP_LEADERSHIP_URL=http://127.0.0.1:8010` for links back to Leadership Pilot |
| Leadership Pilot | 8010 | `LP_SUITE_TOKEN` | `LP_BACKLOG_URL=http://127.0.0.1:8000` |
| PLM Insight | 8020 | `PI_SUITE_TOKEN` | `PI_BACKLOG_URL=http://127.0.0.1:8000` |
| Support Pilot | 8030 | `SP_SUITE_TOKEN` | `SP_BACKLOG_URL=http://127.0.0.1:8000` |
| App Portfolio | 8040 | `AP_SUITE_TOKEN` | `AP_BACKLOG_URL=http://127.0.0.1:8000` |

Set each sender’s `*_PUBLIC_URL` to its own address if you change the ports. Restart the apps after changing the settings. To check the connection, send a recurring problem from Support Pilot and look for it in Backlog Pilot’s inbox.

</details>

## A tour

<details>
<summary><strong>Leadership Pilot</strong> · 3 screenshots</summary>

![Interview themes ranked by stakeholder feedback](docs/screenshots/leadership-synthesis.png)

*Interview themes ranked by stakeholder feedback.*

![Product status and the rules behind each warning](docs/screenshots/leadership-status.png)

*Product status and the rules behind each warning.*

![Weekly update with citations for review](docs/screenshots/leadership-update.png)

*Weekly update with citations for review.*

</details>

<details>
<summary><strong>PLM Insight</strong> · 2 screenshots</summary>

![Reasons approvers returned engineering changes](docs/screenshots/plm-ecos.png)

*Reasons approvers returned engineering changes.*

![Duplicate parts with conflicting export classifications routed to Trade Compliance](docs/screenshots/plm-duplicate.png)

*Duplicate parts with conflicting export classifications routed to Trade Compliance.*

</details>

<details>
<summary><strong>Support Pilot</strong> · 3 screenshots</summary>

![Recurring ticket groups and gaps in the knowledge base](docs/screenshots/support-problems.png)

*Recurring ticket groups and gaps in the knowledge base.*

![Proposed cause with supporting ticket quotes](docs/screenshots/support-problem.png)

*Proposed cause with supporting ticket quotes.*

![Answer with citations to knowledge base articles](docs/screenshots/support-ask.png)

*Answer with citations to knowledge base articles.*

</details>

<details>
<summary><strong>App Portfolio</strong> · 4 screenshots</summary>

![Business and technical fit across the application inventory](docs/screenshots/portfolio-2x2.png)

*Business and technical fit across the application inventory.*

![Renewal notice deadlines from checked contract terms](docs/screenshots/portfolio-licenses.png)

*Renewal notice deadlines from checked contract terms.*

![Review of a proposal to retire PartFinder](docs/screenshots/portfolio-app.png)

*Review of a proposal to retire PartFinder.*

![Access group counts from the fictional directory](docs/screenshots/portfolio-directory.png)

*Access group counts from the fictional directory.*

</details>

<details>
<summary><strong>Backlog Pilot</strong> · 3 screenshots</summary>

![Incoming requests from all four source apps](docs/screenshots/backlog-inbox.png)

*Incoming requests from all four source apps.*

![Draft stories linked to the original request](docs/screenshots/backlog-review.png)

*Draft stories linked to the original request.*

![Quarterly roadmap based on priority and available capacity](docs/screenshots/backlog-roadmap.png)

*Quarterly roadmap based on priority and available capacity.*

</details>

<details>
<summary><strong>Across the suite</strong> · 3 screenshots</summary>

![Navigation between the five apps](docs/screenshots/suite-menu.png)

*Navigation between the five apps.*

![Help page with rules drawn from the code](docs/screenshots/help-reference.png)

*Help page with rules drawn from the code.*

![Portfolio view in the dark theme](docs/screenshots/dark-portfolio.png)

*Portfolio view in the dark theme.*

</details>

## Screenshots and video

The [capture script](scripts/capture_screenshots.py) and [suite recorder](scripts/record_mission_control_suite.py) expect the five app repositories side by side under `~/mission-control-suite/`, each with its own `.venv`. The recorder uses the [Backlog Pilot video helpers](https://github.com/aenealabs/backlog-pilot/blob/main/scripts/record_demo_video.py).

[Caption timing](scripts/check_captions.py) · [Highlight reel](scripts/make_highlights.py) · [Social clip](scripts/make_social_clip.py)

## Data, attribution, and license

The demo uses fictional people, applications, parts, contracts, tickets, and figures. The apps use Brightlayer UI colors and theme values under BSD-3-Clause. This is an independent project with no affiliation with or endorsement from Eaton.

[Contributing](CONTRIBUTING.md) · [Security policy](SECURITY.md) · [MIT license](LICENSE)

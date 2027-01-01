# Content decisions

Sources:
- Three résumés in `Resumes/` (not committed): **SWE.pdf**, **Quant.pdf** and **Finance.pdf**. "All three" means the fact appears in every version.
- Sean's answers to the open questions, marked **Sean** below.

## Simplified (v2) redesign

- The site is now one page (Figma "Simplified (v2)"). Copy that only exists in that Figma page was added to the data files: the headline, the three About paragraphs and the experience tag lines.
- Stop 2 of the journey is **Fairfax, Virginia (IAD)**, replacing Washington DC (**Sean**).
- Names stay as in the résumés where Figma shortens them (e.g. "Korn Ferry International", "Pairs Trading Engine with Kalman Filter").

## Positioning

- **Headline (v1, replaced by the v2 headline):** "I work where software, data and finance meet."
  - The Figma placeholder was "I design and build product interfaces." None of the résumés mention design work, so it was replaced.
  - Sean asked for a broad, non-job-specific headline.
  - The three résumés target software, quant and finance roles, and the experience spans AI engineering, investment analysis and quant projects. The headline names that common thread.
- **Availability line:** "Open to co-op and internship roles." No résumé states a target term, and Sean chose to leave it that way.
- **Contact sentence:** "co-op and internship roles in software, data and finance." This matches the three résumé targets.

## Résumé download

- `public/sean-kim-resume.pdf` is Sean's **IB résumé** (`Kim_Sean_Resumé.pdf`, Jan 2027). It replaced the Dec 2026 master résumé.
- To swap it, replace the file.
- The PDF includes Sean's phone number. Sean chose to leave it as is.

## Profile facts

| Fact | Value on site | Source |
|---|---|---|
| School | University of Waterloo | All three |
| Program | Honours Bachelor of Mathematics in Statistics | Quant and Finance (SWE just says "Honours Bachelor of Mathematics") |
| Minor | Economic Theory | IB résumé (Jan 2027); the CS minor was dropped (**Sean**) |
| Graduation | 2029 (expected) | All three |
| Cumulative average | 90.29% | **Sean**. The IB résumé gives the same figure. |
| Honours | President’s Scholarship of Distinction; Term Distinction in every term | IB résumé |
| Nationality | Republic of Korea | **Sean** ("I'm South Korean") |
| Based in | Toronto, ON | All current roles are in Toronto |
| Email | sean.kim@uwaterloo.ca | Master résumé (Dec 2026) |
| LinkedIn | linkedin.com/in/k-sean | All three |
| GitHub | github.com/maplekimchii | SWE and Quant (as a PDF link) |
| Languages | English, Korean, French (intermediate) | IB résumé |
| Seven cities, four continents; city list and distances | As in the brief | **Project brief**, not the résumés. Sean chose not to show years for each city. |

## Experience

Since Jan 2027 the source is the **IB résumé** (`Kim_Sean_Resumé.pdf`). 10 entries, newest first. Every role, title, organisation, date and figure follows it. The Experience section comes before Selected work (**Sean**).

- **Left out on purpose:** AIMCo (Incoming Summer Analyst, Public Equities, Summer 2027) and FARMSA (Incoming Equity Research Analyst, from Jan 2027). Sean asked not to show incoming roles on the site. Both are still in the résumé PDF.
- **Removed:** President, Waterloo/Laurier Double Degree Club. It isn't in the résumé.
- **Same Sky Capital** (Dec 2026 – Present) and **Korean Finance and Investment Network** (Co-founder & Director, Jun 2026 – Present) were added.
- **AXL** ended Dec 2026 (was "AXL Labs, Present"). **Aleph Lab** valuation is $1M (the master résumé said US$10M). **UW Finance Association** ended Aug 2026.
- The home page shows only role, organisation, dates and tags. `details` (max 2) hold the résumé bullets, lightly rewritten.

**Role types:**
- "Internship", "Startup", "Military service" as before.
- "Student club" (UW Finance Association) and "Extracurricular" (KFIN) both put a role under "Leadership & activities".
- Left blank for Same Sky, AXL, both RBC roles and Hanwha.

**Term codes** follow Waterloo's term calendar, based on each start month: Jan–Apr = Winter, May–Aug = Summer, Sep–Dec = Fall.

## Projects

The 4 Figma projects (Korean Air Sky-Design Engine, Incheon Cargo Tracking Hub, Passport Stamp Generator System, Terminal-7 Wayfinding Interface) were placeholders. None appears in a résumé, so all four were removed.

| Code | Project | Source | Featured on Home |
|---|---|---|---|
| SK-101 | TripScape | SWE, Quant | Yes |
| SK-102 | NewsChecker | SWE, Quant | Yes |
| SK-103 | Pairs Trading Engine with Kalman Filter | Quant | Yes |
| SK-104 | Market Regime Detection & Strategy Switching | Quant | No |

- **Repo links:** the GitHub links for TripScape and NewsChecker come from the hyperlinks embedded in SWE.pdf. The quant projects have no links.
- **Case studies:** each one uses only résumé bullets, rewritten. The "problem" lines restate what the bullets describe. No new facts were added.
- **Roles** ("Full-stack build and deploy" and so on) summarise the bullets. No résumé says whether a project was solo or a team effort.
- **Year and context:** not in any résumé, so the year is hidden. Deferred to the backlog.
- **Project type:** shows the domain (Full-stack, Machine learning, Quant research), not where the project came from.

## Skills

- Groups: **Build**, **Data & ML** and **Finance**.
  - Figma's "Design" group was dropped because no résumé lists design skills.
  - The Finance group is justified by Finance.pdf (Financial Modelling, Valuations, Market Research) and the RBC roles (asset-liability management, Bloomberg API).
- Home shows 8: Python, TypeScript, React, FastAPI, SQL, PyTorch, Pandas and Financial modelling.
- Left out:
  - "Infrastructure" from Finance.pdf's skills list, because it's ambiguous on its own.
  - Win32Com and OpenPyXL, which are too narrow.

## Interests

- Six bags: Formula 1, Drumming, Golf, Defence industry, Poker and Bartending. All six appear in all three résumés; confirmed by **Sean**.
- Left out, for space: Robotics and Public Policy (SWE, Quant), and Traveling (Finance).
- No blurbs. The résumés don't say why each interest matters, and writing one would invent it.

## Thoughts

- The 4 posts in the Figma file aren't real (confirmed by **Sean**), so they were deleted.
- With no posts, the G05 nav item, the `/thoughts` routes and the Home "Latest thoughts" section are hidden.
- They reappear automatically once a post without `draft: true` is added to `src/content/posts/`.

## Privacy

- Not published on the site: phone number, street address, date of birth.
- The About page's passport card shows "Based in: Toronto, ON" instead of a date of birth.
- Nationality (Republic of Korea) is shown because Sean confirmed it.

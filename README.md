# Bay College Decision Tool

An AI-assisted college comparison tool for Bay School students and college counselors. Add schools by name, and Claude estimates a 1 to 5 score on 12 factors with a one-sentence reason for each. Two more factors are worked out on the page from the student's own choices: Admission fit compares the student's GPA and SAT with each school's averages, and School size match compares each school's undergraduate enrollment with the sizes the student prefers. Students set weights, add their own ratings, and can generate a short narrative summary.

Scores, school averages and enrollment figures are AI estimates from Claude's general knowledge. The tool does not look up live data.

Build: 2026-12-20.2

## Files

```
/
├── index.html                        # The whole page (single file)
├── netlify.toml                      # Netlify routing config (unchanged)
├── README.md                         # This file
└── netlify/
    └── functions/
        └── claude-proxy.js           # Scoring service: writes the prompts and calls Anthropic
```

`index.html` and `claude-proxy.js` belong together. Each carries the same build date and the same scoring guide. Always upload both from the same build. If they don't match, the page shows a red note saying so.

## Updating the live site

1. In the GitHub repo, replace `index.html` at the root.
2. Replace `netlify/functions/claude-proxy.js`.
3. Replace `README.md` (optional).
4. Netlify redeploys on its own in about a minute.
5. Open the site, enter a GPA, pick a Preferred school size, add one school, and click it. Confirm it has a score out of 100, an Admission fit reason and a School size match reason.

`netlify.toml` has not changed.

## Netlify settings

Site configuration > Environment variables:

| Variable | Required | What it does |
|----------|----------|--------------|
| `ANTHROPIC_API_KEY` | Yes | The Anthropic API key (`sk-ant-...`). |
| `ANTHROPIC_MODEL` | No | The Claude model to use. Defaults to `claude-sonnet-5-5`. |

When Anthropic retires a model, lookups stop with the message "The AI model this tool uses is no longer available." To fix it, set `ANTHROPIC_MODEL` to a current model ID from Anthropic's models page and redeploy. No code change is needed. The retirement schedule is at https://platform.claude.com/docs/en/about-claude/model-deprecations.

Also set a monthly spend limit for the API key in the Anthropic Console, so a mistake or misuse cannot run up a bill.

## How scoring works

- Each school's overall score is the weighted average of every factor (1 to 5), shown from 0 to 100.
- The student's own ratings and custom factors count like any other factor. An unrated one counts as a neutral 3.
- "4-yr grad rate" and "Close to home" are placed on the scale by the service from the figure Claude reports, so the score always matches the stated reason.
- Changing the major updates only "Academic focus match". Other scores are left alone.
- The student is assumed to live in San Francisco and to be a California resident.

### Admission fit (GPA and SAT)

- The student enters an unweighted GPA (0 to 4.0), an SAT total (400 to 1600), or both, in Student info.
- When a school is looked up, Claude also reports its average GPA, average SAT, middle 50% SAT range and test policy (required, optional or test-blind).
- The page compares the student's numbers with those averages. Each entered score gets 1 to 5: 5 well above (SAT 60+ points or GPA 0.15+ higher), 4 at or slightly above, 3 slightly below, 2 below (SAT 60 to 150 or GPA 0.15 to 0.35 lower), 1 well below. The two are averaged, halves rounding up.
- SAT is ignored at test-blind schools (for example the UCs). A school whose averages Claude doesn't know counts as a neutral 3.
- Clicking a school shows a bar for GPA and for SAT: the five fit bands around the school's average, the SAT middle 50% range, and a marker for the student's number.
- Once a GPA or SAT is entered, the ranking splits into two sections, each ranked by overall score: **Likely to admit** (Admission fit 4 or 5, numbers at or above the school's average) and **Stretch** (3 or lower). Schools with no averages to compare against go in a third section, "Not sorted yet". The CSV has an "Admission group" column.
- The factor does not count at all until the student enters a GPA or SAT.
- Schools added before this factor existed have no averages. When a GPA or SAT is entered, a yellow bar offers "Look up admission averages", which fetches only those figures.
- The student's GPA and SAT never leave the browser. The narrative receives only the 1 to 5 Admission fit score.

### School size match (undergraduate enrollment)

- The student picks up to three sizes under Preferred school size in Student info. There are five sizes, by number of undergraduates:

  | Size | Undergraduates | Typical examples |
  |------|----------------|------------------|
  | Very small | Under 2,000 | Most small liberal arts colleges |
  | Small | 2,000 to 5,000 | Larger liberal arts colleges, small universities |
  | Medium | 5,000 to 15,000 | Most private research universities |
  | Large | 15,000 to 30,000 | Large privates, mid-sized state universities |
  | Very large | Over 30,000 | The biggest state flagships |

  The 5,000 and 15,000 cut-offs follow College Board's BigFuture, which calls a school small under 5,000 students and large over 15,000. The 2,000 line separates the small liberal arts colleges, and the 30,000 line separates the biggest state flagships from other large schools.
- When a school is looked up, Claude also reports its approximate undergraduate enrollment. The page rounds it (to the nearest 100) and places the school in a size.
- The score is 5 when the school is a size the student picked, and drops one point for each size away from the nearest pick: 4 one size away, 3 two away, 2 three away, 1 four away. Picking more sizes gives more schools a 5, so the factor separates schools less. A school whose enrollment Claude doesn't know counts as a neutral 3.
- The factor does not count at all until the student picks a size. The reason line still shows each school's enrollment and size.
- Schools added before build 2026-12-20.1 have no enrollment figure. When a size is picked, a yellow bar offers "Look up school sizes", which fetches only that figure.
- Graduate students are left out. A school just either side of a cut-off can land in either size, because the figure is an estimate.

The scoring guide (what each factor considers and its 1 to 5 scale) is the `RUBRIC` list. It appears once in `index.html` and once in `claude-proxy.js`, and the two copies must be identical. Admission fit and School size match are marked `local` there: the service does not ask Claude to score them. Admission fit's cut-off points (`bands`), the five sizes (`sizes`) and the number a student can pick (`maxChoices`) sit next to their scales, so changing one is a one-line edit made in both files. `scoring_glossary.docx` does not yet include Admission fit or School size match.

## What the service accepts

The page never sends a prompt. It sends one of five requests, and the service writes the prompt itself:

- `score`: a school name and a major
- `focus`: a school name and a major (re-scores Academic focus only)
- `admit`: a school name (admission averages only)
- `size`: a school name (undergraduate enrollment only)
- `narrative`: the weights, scores and ratings already on the page, and the preferred sizes as labels such as "Medium"

Names are cut to 120 characters, answer length is fixed by the service, and requests from other websites are refused. The student's name, GPA and SAT are never sent; the page fills the name into the narrative locally.

## Where data lives

- The list, weights, ratings, preferred sizes, GPA, SAT and narrative are saved in the browser (localStorage) on that one computer. "Start over" erases them.
- "Download results as CSV" saves everything except the student's name, GPA, SAT and preferred sizes, and can be loaded back with "Upload CSV" without new lookups. Each school's enrollment is in an "Undergraduates" column. Results files from earlier builds still load; their schools get the "Look up admission averages" and "Look up school sizes" bars.
- Nothing is stored on a server.

## Known limits

- Scores, averages and enrollment figures come from the model's memory and can be out of date or wrong. The tap/hover text on each factor says where to verify it (for Admission fit, the school's Common Data Set, section C; for School size match, section B1).
- At test-optional schools the published SAT average covers only students who sent scores, so it runs high.
- A lookup must finish within Netlify's 30-second function limit. If Claude is slow, the page says so and the lookup can be retried.
- Saved work does not follow the student to another browser or computer. Use the CSV for that.

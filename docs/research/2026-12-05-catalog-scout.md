# Three approaches to generic writing and design

## Scope and baseline

Live research as of December 5, 2026, in America/Edmonton. The three requested GitHub repositories were the scope of this comparison. The [November art-direction scout](2026-11-21-catalog-scout.md), [Novel Design decision](../decisions.md#70-add-a-skill-for-creating-novel-designs-2026-11-21), and [frontend design options](../frontend-design-options.md) establish the baseline and retain their wider queues.

There are three jobs here. Editing protects the meaning of an existing text. Creative direction helps select a premise before composing. Interface refinement improves an existing screen and checks the path people use. A shared anti-pattern list would give each job less specific guidance.

## Coverage and observations

Read the public GitHub pages and cloned the repositories into temporary storage for pinned inspection. Read each entrypoint and the licenses. The individual records describe the scope of the supporting source inspection. Upstream installers and scripts were inspected as source where indicated. No upstream code, model evaluations, or install commands ran.

GitHub displayed approximately [3.0k stars for unslop-anything](https://github.com/erkamyaman/unslop-anything), [1.2k for STE80 Humanizer](https://github.com/Dodaios/ste80-humanizer), and [1.2k for antialgorithm](https://github.com/mankidev/antialgorithm) on December 5. These are rounded repository totals. Independent adoption and time-windowed installation counts were outside the scope of the comparison.

[Claude Code's bundled skills](https://code.claude.com/docs/en/skills#bundled-skills) include running and verifying an app, and [OpenAI's skill guidance](https://learn.chatgpt.com/docs/build-skills) covers packaging repeatable instructions. Ordinary copyediting and host frontend design guidance provide meaningful baselines. The new entries specify what to preserve or compare on top of those capabilities.

## Recommend adding

1. [Edit Prose](../../entries/skills/edit-prose/SKILL.md) fills a gap in editing developer-facing drafts. Its two-way comparison checks for omitted meaning and new claims. A short, standalone method suits this job.
2. [Refine Interface](../../entries/skills/refine-interface/SKILL.md) covers a scoped diagnosis, repair, and recheck of an existing screen. It sits between first-pass frontend guidance and more specialized or engine-backed reviews.

Both were implemented as catalog-authored adaptations. Their [prose assessment](../reviews/2026-12-05-edit-prose.md) and [interface assessment](../reviews/2026-12-05-refine-interface.md) record the seven qualitative tradeoffs and curator grades.

### STE80 Humanizer

[Entrypoint](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/SKILL.md) and repository HEAD are at `dc94757522792c4af70371a81a01465a6079ec28` (November 24). Read the entrypoint and changelog, sampled the five references, and inspected the README's installation and evaluation guidance and the checker's fidelity implementation. The four fixture directories and checker tests were inventoried. Their graders and test behavior were outside the review. See the [MIT license](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/LICENSE) and [upstream notices](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/THIRD_PARTY_NOTICES.md), which credit blader/humanizer for the pattern catalog.

The best part is the workflow around the rewrite. Inventory claims and protected details, remove rhetorical staging, then fix sentence structure and check against the source. The light and voice-sample paths recognize that pacing and register depend on the author. The skill also has an optional Python checker with no third-party packages. Its `--compare` mode detects certain dropped literals with token counts. The implementation checks for any remaining hedge anywhere in the rewrite, so a hedge about a cache can mask a certainty change in a separate claim about an API. The comparison loops over source anchors and can miss an invented claim even when every old token survives. This limits what a passing result establishes. [Checker source](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/scripts/ste_check.py)

The reference examples illustrate the risk. One prose rewrite supplies a destination for a forwarded request where the source gives none. Another turns advice to keep a configuration file in version control into an imperative. The catalog version checks both the underlying assertion and the force of the instruction. [Structural examples](https://github.com/Dodaios/ste80-humanizer/blob/dc94757522792c4af70371a81a01465a6079ec28/references/ste80-rules.md)

The 80% name denotes a writing heuristic. ASD-STE100 Issue 9 uses a controlled dictionary and usage rules that the optional checker does not implement end to end. Its official maintainers distinguish plausible prose from verified compliance. The upstream strict reference recognizes this boundary. Its long catalogs, default rule-number reporting, and punctuation bans add effort for everyday edits and can flatten register. The adaptation retains reader, voice, and factual fidelity checks and leaves the official standard to requests that specifically require it. [ASD-STE100 downloads and AI guidance](https://www.asd-ste100.org/STE_downloads.html)

### unslop-anything

[Skill subtree](https://github.com/erkamyaman/unslop-anything/tree/26eb8bef4d701793f81ba5ed744ee8870d7418a1/skills/unslop-anything) and HEAD are at `26eb8bef4d701793f81ba5ed744ee8870d7418a1` (December 5). The entrypoint last changed at `45e97c36979db0db2af9d9946197d18574b6d358` (December 2). Reviewed the entrypoint, report and treatment guides, README, QuizHub report excerpts, research method and limits, root package and MIT license. Inspected runtime effect sites in the Node CLI and detector, alongside the role of the DOM probe. Per-stack and style recipes, the detector's individual rules, research pipeline and fixtures were outside the audit. Its [root license](https://github.com/erkamyaman/unslop-anything/blob/26eb8bef4d701793f81ba5ed744ee8870d7418a1/LICENSE) is MIT. The [entrypoint credits](https://github.com/erkamyaman/unslop-anything/blob/26eb8bef4d701793f81ba5ed744ee8870d7418a1/skills/unslop-anything/SKILL.md#credits) identify Impeccable, Hallmark, Unslop and idnd, including Unslop's CC BY 4.0 terms.

The strongest decision is the order of the work. Inspect the product task before running a detector, put inaccessible controls and misleading states before styling, then identify how much of the design actually needs changing. The report’s worked QuizHub case distinguishes a failed topic request from an empty list. It also reports a skill score rising from 10 to 18 out of 24 and detector flags falling from 39 to zero. These are author-reported outcomes for one surface, and the report documents unverified behavior. The separate review study sampled top-chart apps. Each reference review had one Claude label and no human adjudication. It supplies context for prioritizing functional friction and does not estimate the treatment's effect. [QuizHub case](https://github.com/erkamyaman/unslop-anything/tree/26eb8bef4d701793f81ba5ed744ee8870d7418a1/docs/examples/quizhub), [study method and limits](https://github.com/erkamyaman/unslop-anything/blob/26eb8bef4d701793f81ba5ed744ee8870d7418a1/research/README.md#limits)

The broader tool offers native, web, and cross-platform references, a Node 18+ detector, and a browser DOM probe. These can add coverage and also introduce platform-specific false positives and verification effort. The default review writes a visit unless disabled, and the first write can merge and delete the old `.unslopovich/` directory. The CLI also contains legacy cleanup and staged replacement paths. One fixed 24-point score combines visual and interaction judgments with different evidence requirements. The adaptation keeps task-first observation, proportional repairs, honest coverage, and comparable rechecks. It uses available project tools, with no bundled scanner, prescribed score, persona, chart, or history migration.

## Review next

Compare both adapted skills with direct requests under the same inputs. For prose, check protected literals, clause-level certainty, voice, and additions as well as omissions. For interface work, compare a fixable empty-versus-error problem and an already-healthy screen. Record whether the workflow improves the main task or creates unnecessary changes. These are proposed evaluation cases, with current evidence at `reviewed`.

## Watch, hold, or skip

Skip packaging these upstream repositories for this task. As a reconsideration criterion, a separate linked detector option would need a specific project need, a full relevant runtime review, and representative precision checks. A separate writing linter would need a need for repeatable checks over many documents, an agreed ruleset, and an assessment of false positives and fidelity coverage. A standalone creative tool would need a demonstrated job outside the existing visual direction skill, such as repeated naming or ideation where direct prompting underperforms.

## Revisit existing entries

### antialgorithm and Novel Design

[Reviewed entrypoint](https://github.com/mankidev/antialgorithm/blob/573a3f0d07f40d5ed36ca72d6e36a3149e4edd59/SKILL.md), [visual guidance](https://github.com/mankidev/antialgorithm/blob/573a3f0d07f40d5ed36ca72d6e36a3149e4edd59/visuals.md), and repository HEAD are at `573a3f0d07f40d5ed36ca72d6e36a3149e4edd59` (December 2). The entrypoint last changed at `5578f7202fcf6c60981368fe33223b038e886840` (November 26). Inspected the entrypoint, visual guide, MIT license, Python dependency metadata, local history module, and persistence and renderer call sites. The full geometry and raster checking algorithms, translated READMEs, and rendered examples were outside the audit. [MIT license](https://github.com/mankidev/antialgorithm/blob/573a3f0d07f40d5ed36ca72d6e36a3149e4edd59/LICENSE)

Its best move is to make the agent articulate the readily available option before choosing a direction. The brief can supply a better starting point, and the skill explicitly notices that one fashionable escape can become the next cliché. It also respects the client's established rules. This is a practical judgment exercise. The first option generated by a model is only a proxy for what the audience has seen.

The seeded fallback can help thin briefs, but a place, material, or verb drawn at random may steer work away from actual context. The visual machinery has a real adoption cost. The SVG checker uses NumPy, Pillow, and either `rsvg-convert` or CairoSVG with native Cairo. It cannot judge text drawn as paths by its text checks. The seed and move scripts use local history by default. The optional `--no-log` skips a new seed record, while loading history can still migrate a legacy file. [Dependency configuration](https://github.com/mankidev/antialgorithm/blob/573a3f0d07f40d5ed36ca72d6e36a3149e4edd59/scripts/pyproject.toml), [history implementation](https://github.com/mankidev/antialgorithm/blob/573a3f0d07f40d5ed36ca72d6e36a3149e4edd59/scripts/history.py)

Novel Design already develops project-specific visual concepts and compares alternatives at equal fidelity. Its [revised entrypoint](../../entries/skills/novel-design/SKILL.md) and browser prompt add the first-option check and preserve established conventions where they help. This keeps a narrow visual trigger and a prose-only bundle. The [follow-up assessment](../reviews/2026-12-05-novel-design.md) carries forward the existing grades. A future trial could compare designs from a thin brief and an asset-rich brief using the same task and constraints.

## Changes since baseline

The previous art-direction pass contributed reference abstraction, expression scaled to the task, and constrained visual checks. This pass adds a way to surface the first plausible direction before applying those methods. It also adds separate jobs for revising prose and refining an existing screen. Earlier upstream holds remain in the [November report](2026-11-21-catalog-scout.md) and its linked queues.

## Top priorities

1. Use Edit Prose where an edit must preserve technical details, conditions, and voice.
2. Use Refine Interface when a specific screen needs a better task path and a comparable recheck.
3. Use the updated Novel Design when the user has left a visual decision open. Preserve a familiar convention when the task benefits from it.
4. Compare outcomes against direct requests before raising any evidence level.

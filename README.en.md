# Procedural / Straussian Grounded Theory Skill

**🌐 English | [简体中文](./README.md)**

> A **Procedural / Straussian Grounded Theory (Strauss & Corbin / Corbin & Strauss)** methodology skill for **Claude Code / Claude Agent**. Not generic grounded theory, and not the classic Glaserian or constructivist Charmazian variants — it does one thing: **help you build a structured, explanatory theory from qualitative data using a systematic set of coding procedures (open → axial → selective) and two analytic tools (the coding paradigm and the conditional/consequential matrix).**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
![Lang](https://img.shields.io/badge/lang-中文%20|%20English-blue)
![Type](https://img.shields.io/badge/Claude-Skill-8A2BE2)
![Refs](https://img.shields.io/badge/refs-60+%20annotated-orange)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen)

> Core stance (throughout): **the coding paradigm (causal conditions—phenomenon—context—intervening conditions—action/interaction—consequences) is a heuristic scaffold for seeing relationships in your data, not a template to force data into. Relationships must grow from the data.** (Strauss & Corbin, 1998; Corbin & Strauss, 2015)

## ✨ What it is / the pain it solves

Straussian grounded theory is one of the most widely used — and most often *mis*done — GT variants. Common failures this skill guards against:

- Doing **thematic analysis** but dressing it as "open/axial/selective coding," with no core category or theory as output;
- Open coding that **labels** data instead of *conceptualizing* it with **properties and dimensions**;
- Axial coding that **sorts** open codes into big drawers instead of building relationships;
- **Forcing** data into the paradigm's six boxes — exactly Glaser's critique;
- Theoretical sampling reduced to "I recruited a few more people," saturation to "no new topics";
- Mixing schools: a Strauss & Corbin title with Charmaz's relativist co-construction language.

Every stage ships with concrete decision criteria, before/after rewrites, probing checklists, reusable templates, and a **60+ entry annotated bibliography** (classic + recent, including recent SSCI application anchors).

## 🆚 Where it sits in the GT family

| | Generic GT skill | Constructivist GT skill | **This · Procedural GT** |
| --- | --- | --- | --- |
| Scope | all three schools | Charmaz only | **Strauss & Corbin only**, in depth |
| Coding | school-agnostic | initial–focused–theoretical, **no axial** | **open–axial–selective**, **uses the paradigm** |
| Epistemology | all three | relativist, co-construction | **post-positivist → pragmatist**, allows moderate verification |
| Unique | school comparison | reflexivity, situational analysis, 4 criteria | **coding paradigm**, **conditional matrix**, **properties & dimensions**, **story line**, **anti-forcing** |

> Use them together: go **deep** with this skill, **broad** with the generic one. Prefer Charmaz (no axial coding)? Use the [Constructivist GT skill](https://github.com/maydengximin-sketch/constructivist-grounded-theory-skill). Choosing among schools? Use the [generic GT skill](https://github.com/maydengximin-sketch/grounded-theory-skill).

## 📂 Structure

```
procedural-grounded-theory/
├── SKILL.md                 # entry point (auto-read by Claude)
├── references/00–12 + bibliography.md   # 13 methodology docs (read on demand)
├── diagrams/procedural-gt-flow.md       # 6 Mermaid diagrams
├── templates/               # paradigm worksheet · 3-level coding table · conditional matrix · memo · methods chapter
└── README.md / README.en.md / LICENSE
```

Reference map: 00 should-you-use · 01 stance & lineage (emergence vs forcing, version evolution) · 02 research question, theoretical sensitivity & literature · 03 open coding (properties & dimensions) · 04 axial coding (the paradigm) · 05 selective coding (core category, story line) · 06 paradigm & conditional matrix (+ anti-forcing checklist) · 07 memos & integrative diagrams · 08 theoretical sampling & saturation · 09 constant comparison & verification · 10 model & writing · 11 quality & viva · 12 case library (+ recent SSCI) · bibliography (60+).

## 🚀 Install

```bash
git clone https://github.com/maydengximin-sketch/procedural-grounded-theory-skill.git \
  ~/.claude/skills/procedural-grounded-theory
```

Then just tell Claude what you need — e.g. "rewrite my open codes from labels to concepts with properties & dimensions," "is axial coding just sorting?", "a reviewer says I'm forcing — how do I respond?", "how do I justify my core category," "write my methods chapter."

## 🎯 Eight myth-busting principles

1. Decide whether procedural GT even fits — don't dress thematic analysis as three-level coding.
2. State your stance and keep it consistent across the whole paper.
3. The coding paradigm is a tool, not law — filling all six boxes is forcing.
4. Open coding = conceptualizing + properties & dimensions, not relabeling.
5. Axial coding builds relationships, not categories.
6. The core category must pass six criteria — not just be the most frequent code.
7. Theoretical sampling fills dimensional gaps; saturation is a stable explanation — neither is a number you pick.
8. Memos + constant comparison + diagrams are what separate procedural GT from mechanical box-filling.

## 📚 Key sources

Full 60+ in [`references/bibliography.md`](./references/bibliography.md). Core: Strauss & Corbin (1990/1998); Corbin & Strauss (2008/2015); Glaser (1992); Glaser & Strauss (1967); Kelle (2005); Kendall (1999); Vollstedt & Rezat (2019); Scott & Howell (2008); Suddaby (2006).

## ⚠️ Disclaimer

A methodology aid — not a substitute for your academic judgment, supervisor, or target journal's requirements. All codes, categories, and theory must be generated from **your own data**; the case skeletons are illustrative only. Verify page numbers/editions against originals, and replace the recent-SSCI anchors with current studies from your own field. Respect research ethics and data compliance (`.gitignore` ignores common data files by default).

## 📄 License

[MIT](./LICENSE).

---

If this skill saved you from a few procedural-GT pitfalls, a ⭐ Star is very welcome. Donation QR codes (Alipay/WeChat) are in the Chinese [README](./README.md).

# Two files, one skill name, one repository

A lookup for `execution-summary` in one repository can return either a 4,081-byte file or a 12,404-byte file. Both appear in the [SkillHub license index](https://raw.githubusercontent.com/NVlabs/Skill2Env/a99ad513b438021ed384c60b0a6bdf650afe0a2a/SkillHub/skillhub_source_licenses.csv) published with [Skill2Env](https://arxiv.org/abs/2612.31936).

The [automation file](https://raw.githubusercontent.com/NVlabs/Skill2Env/a99ad513b438021ed384c60b0a6bdf650afe0a2a/SkillHub/skills/red-hat/rh-automation/skills/execution-summary/SKILL.md) and [SRE file](https://raw.githubusercontent.com/NVlabs/Skill2Env/a99ad513b438021ed384c60b0a6bdf650afe0a2a/SkillHub/skills/red-hat/rh-sre/skills/execution-summary/SKILL.md) share the same source link, group and ID. Their contents differ.

## Reverse the import order

Read all 2,396 CSV rows. For each key below, store the local path, letting the last row win. Repeat in reverse order. Count keys that now point to a different path.

| Key | Keys retained | Paths lost | Winners changed |
|---|---:|---:|---:|
| Skill ID | 2,357 | 39 | 38 |
| Source link and skill ID | 2,395 | 1 | 1 |
| Group and skill ID | 2,395 | 1 | 1 |
| Local path | 2,396 | 0 | 0 |

The 38 repeated names account for 77 rows. One name appears three times, which explains why 39 paths disappear.

## Keep both choices visible

Within a pinned snapshot, index by relative path. Keep the skill name searchable and show matching paths when a name is ambiguous. Across snapshots, include the collection and revision so a replay can resolve the same file.

This tests a hypothetical importer on a public license inventory. It does not establish how the authors load skills or whether training and evaluation share sources.

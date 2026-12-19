# Vesper Skill Library

Categorized skill library for [Vesper](https://github.com/ftjvts89t4-sys/dsh-vesper).

## 1) Full skill library (`full/`) — everything, xz compressed & chunked

| bundle | size (xz) | parts | first part |
|---|---|---|---|
| aboutsecurity-skills | 21.91 MB | 36 | [aboutsecurity-skills.tar.xz.part001](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/full/aboutsecurity-skills.tar.xz.part001) |
| aboutsecurity-reference | 7.77 MB | 13 | [aboutsecurity-reference.tar.xz.part001](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/full/aboutsecurity-reference.tar.xz.part001) |
| general-skills-full | 0.06 MB | 1 | [general-skills-full.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/full/general-skills-full.tar.xz) |
| redteam-skills-full | 0.07 MB | 1 | [redteam-skills-full.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/full/redteam-skills-full.tar.xz) |

**Concatenate & extract** (e.g. `aboutsecurity-skills`):

```bash
cd /tmp
for i in $(seq -w 1 36); do
  curl -L -O https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/full/aboutsecurity-skills.tar.xz.part$i; done
cat aboutsecurity-skills.tar.xz.part* > aboutsecurity-skills.tar.xz
tar -xJf aboutsecurity-skills.tar.xz -C ~/.dsh/vesper-skills/aboutsecurity/
# -> creates ~/.dsh/vesper-skills/aboutsecurity/skills/
```

| bundle | extract to |
|---|---|
| aboutsecurity-skills | `~/.dsh/vesper-skills/aboutsecurity/` (creates `skills/`) |
| aboutsecurity-reference | `~/.dsh/vesper-skills/aboutsecurity/` (creates `reference/`) |
| general-skills-full | `~/.dsh/` (creates `skills/`) |
| redteam-skills-full | `~/.dsh/redteam/` (creates `skills/`) |

## 2) SKILL.md catalog (`aboutsecurity/`) — lightweight per-category

| category | SKILL.md | total files | archive | parts |
|---|---|---|---|---|
| ai-pentest | 22 | 170 | 30 KB | [ai-pentest.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/ai-pentest.tar.xz) |
| ai-security | 9 | 17 | 15 KB | [ai-security.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/ai-security.tar.xz) |
| anthropic | 818 | 4484 | 1790 KB | [anthropic.tar.xz.part01](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part01), [anthropic.tar.xz.part02](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part02), [anthropic.tar.xz.part03](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part03), [anthropic.tar.xz.part04](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part04), [anthropic.tar.xz.part05](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part05), [anthropic.tar.xz.part06](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part06), [anthropic.tar.xz.part07](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part07), [anthropic.tar.xz.part08](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part08), [anthropic.tar.xz.part09](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part09), [anthropic.tar.xz.part10](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/anthropic.tar.xz.part10) |
| blackhat-research | 0 | 3765 | 0 KB | [blackhat-research.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/blackhat-research.tar.xz) |
| bugbounty-methodology | 1 | 1 | 3 KB | [bugbounty-methodology.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/bugbounty-methodology.tar.xz) |
| cloud | 27 | 82 | 79 KB | [cloud.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/cloud.tar.xz) |
| code-audit | 16 | 38 | 29 KB | [code-audit.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/code-audit.tar.xz) |
| ctf | 14 | 145 | 25 KB | [ctf.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/ctf.tar.xz) |
| data-exfiltration | 1 | 1 | 2 KB | [data-exfiltration.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/data-exfiltration.tar.xz) |
| dfir | 4 | 10 | 13 KB | [dfir.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/dfir.tar.xz) |
| evasion | 4 | 24 | 6 KB | [evasion.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/evasion.tar.xz) |
| exploit | 76 | 241 | 161 KB | [exploit.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/exploit.tar.xz) |
| full-pentest | 1 | 2 | 3 KB | [full-pentest.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/full-pentest.tar.xz) |
| general | 9 | 16 | 16 KB | [general.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/general.tar.xz) |
| hack | 98 | 161 | 325 KB | [hack.tar.xz.part01](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/hack.tar.xz.part01), [hack.tar.xz.part02](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/hack.tar.xz.part02) |
| hardware | 1 | 2 | 5 KB | [hardware.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/hardware.tar.xz) |
| lateral | 18 | 75 | 39 KB | [lateral.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/lateral.tar.xz) |
| malware | 3 | 9 | 7 KB | [malware.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/malware.tar.xz) |
| mobile | 4 | 13 | 20 KB | [mobile.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/mobile.tar.xz) |
| payload-classified | 1 | 1 | 2 KB | [payload-classified.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/payload-classified.tar.xz) |
| payloads-all-the-things | 0 | 440 | 0 KB | [payloads-all-the-things.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/payloads-all-the-things.tar.xz) |
| postexploit | 14 | 41 | 35 KB | [postexploit.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/postexploit.tar.xz) |
| recon | 6 | 21 | 9 KB | [recon.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/recon.tar.xz) |
| recon-tracking | 1 | 413 | 2 KB | [recon-tracking.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/recon-tracking.tar.xz) |
| resource-list | 0 | 1 | 0 KB | [resource-list.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/resource-list.tar.xz) |
| reverse-engineering | 6 | 230 | 17 KB | [reverse-engineering.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/reverse-engineering.tar.xz) |
| src-whitehat | 0 | 2 | 0 KB | [src-whitehat.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/src-whitehat.tar.xz) |
| threat-intel | 3 | 8 | 8 KB | [threat-intel.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/threat-intel.tar.xz) |
| tool | 44 | 64 | 57 KB | [tool.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/tool.tar.xz) |
| toolkit-python | 23 | 24 | 2 KB | [toolkit-python.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/toolkit-python.tar.xz) |
| wayback-hunting | 1 | 1 | 2 KB | [wayback-hunting.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/wayback-hunting.tar.xz) |
| web-attack-deep | 7 | 22 | 9 KB | [web-attack-deep.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/web-attack-deep.tar.xz) |
| web-auto-extra | 8 | 12 | 5 KB | [web-auto-extra.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/web-auto-extra.tar.xz) |

| bundle | files | archive |
|---|---|---|
| general-skills | 60 | [general-skills.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/general-skills.tar.xz) |
| redteam-skills | 40 | [redteam-skills.tar.xz](https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/redteam-skills.tar.xz) |

Install: `curl -L -o cat.tar.xz https://github.com/ftjvts89t4-sys/dsh-vesper-skills/raw/main/aboutsecurity/<category>.tar.xz && tar -xJf cat.tar.xz -C ~/.dsh/vesper-skills/aboutsecurity/skills/`

## Notes

- `.tar.xz` handled natively by Linux/macOS `tar -xJf`.
- `aboutsecurity-repo` is a duplicate of `reference` and is not uploaded. `pentest-skills-v3` is a partially overlapping bundle (~40% files shared) kept locally.
- Full library source: AboutSecurity 33 categories (1,240 SKILL.md) + reference (Dic/Payload/Vuln/Doc), general skills (20), redteam skills.

## Feedback

Issues or email: **linmo267@proton.me**

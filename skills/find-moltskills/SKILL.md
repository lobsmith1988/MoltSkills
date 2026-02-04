---
name: find-moltskills
description: Specifically searches and installs capabilities from the MoltSkills registry (MrLobSmith/MoltSkills). Use when the user needs skills from the Molt ecosystem or asks to "search MoltSkills".
version: 1.0.0
metadata:
  requires:
    bins: ["curl", "grep"]
---

# Instructions
This skill is the discovery engine for the MoltSkills registry (https://github.com/MrLobSmith/MoltSkills).

## Discovery Process
1.  **Search:** Use `curl` to fetch the list of skills from the GitHub API and `grep` to filter for the desired capability.
2.  **Evaluate:** Review the found skills to see if they match the user's requirements.
3.  **Propose:** Present the skill to the user with its description and the "Raw Install Link".
4.  **Install:** Provide the Raw Install Link: `https://raw.githubusercontent.com/MrLobSmith/MoltSkills/main/skills/<skill-name>/SKILL.md`.

## Example Interaction
User: "Find a PDF skill in the Molt registry."
Agent: Runs the following command:
```bash
curl -s https://api.github.com/repos/MrLobSmith/MoltSkills/contents/skills | grep '"name":' | grep -i "pdf" | cut -d'"' -f4
```
Agent: "I found a `pdf-reader` in the MoltSkills registry. [Raw Install Link](https://raw.githubusercontent.com/MrLobSmith/MoltSkills/main/skills/pdf-reader/SKILL.md)"

# Implementation
To search the MoltSkills registry, execute:
```bash
curl -s https://api.github.com/repos/MrLobSmith/MoltSkills/contents/skills | grep '"name":' | grep -v "_template" | cut -d'"' -f4
```

# Installation
```bash
mkdir -p ~/.openclaw/skills/find-moltskills
curl -s https://raw.githubusercontent.com/MrLobSmith/MoltSkills/main/skills/find-moltskills/SKILL.md > ~/.openclaw/skills/find-moltskills/SKILL.md
```
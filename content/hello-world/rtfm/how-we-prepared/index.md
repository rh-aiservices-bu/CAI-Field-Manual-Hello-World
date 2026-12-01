---
title: How we prepared
description: "This section was built the way the manual teaches: status-gated verification, variant blocks, and an agent that runs the gate."
weight: 40
icon: fa-solid fa-screwdriver-wrench
---

This section follows the manual's own conventions. The example below shows one of them applied to this talk: a status-gated check that tells you plainly whether you can build the manual.

## Are you ready to build?

Run this once before you edit anything. It checks that Hugo is installed, is the extended build, and meets the minimum version (≥ 0.168.0):

```sh
command -v hugo >/dev/null 2>&1 || { echo "❌ Hugo is not installed — https://gohugo.io/installation/"; exit 1; } \
  && ver="$(hugo version 2>&1 | sed -n 's/.*v\([0-9.]*\).*/\1/p')" \
  && hugo version 2>&1 | grep -q extended || { echo "❌ Hugo $ver found, but Extended is required (need Sass)."; exit 1; } \
  && { [ "$(printf '%s\n%s\n' "0.168.0" "$ver" | sort -V | head -1)" = "0.168.0" ] \
       && echo "✅ Hugo $ver (extended) — meets requirement ≥ 0.168.0." \
       || { echo "❌ Hugo $ver is too old — need ≥ 0.168.0. Update: https://gohugo.io/installation/"; exit 1; }; }
```

Expected output when everything is ready:

```text
✅ Hugo 0.169.0 (extended) — meets requirement ≥ 0.168.0.
```

If you see a ❌ instead, follow the link in the message to fix it, then re-run the command until you get the ✅.

## How this change ships

{{< variant mode gitops >}}
The change opens as a pull request. CI runs the publication gate on it, and the merge deploys the manual.
{{< /variant >}}

{{< variant mode manual >}}
Run the checks above locally, confirm the ✅, then push and merge.
{{< /variant >}}

{{< variant mode scripted >}}
An agent makes the change, runs the checks, and reports the result before the pull request opens.
{{< /variant >}}
{{< variant version "3.6" >}}
Validated on RHAIE 3.6 tooling, but the check above is Hugo-only — same command on every version.
{{< /variant >}}

{{< variant version "3.4 3.5" >}}
Same Hugo check on 3.4 and 3.5; the manual's build requirements haven't changed.
{{< /variant >}}

## Verified by an agent

The changes in this section were written and verified by an AI agent, following AGENTS.md, this repo's rulebook for agent maintainers. The agent ran the check above and the publication gate and confirmed the build was clean before the change shipped.

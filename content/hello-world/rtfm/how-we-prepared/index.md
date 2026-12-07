---
title: How we prepared
description: "This section was built the way the manual teaches: status-gated verification, variant blocks, and an agent that runs the gate."
weight: 40
icon: fa-solid fa-screwdriver-wrench
---

{{< slide >}}
## Prepared the way the manual teaches

Status-gated checks. Variant blocks. An agent that runs the gate.

Same conventions as every other page you've seen.
{{< /slide >}}

## Are you ready to build?

Run this once before you edit anything. It checks that Hugo Extended (≥ 0.168.0) and Go (≥ 1.27) are installed and meet the minimum versions — the same prerequisites listed in [Editing]({{< relref "/hello-world/editing" >}}). Paste the block as-is; the parentheses run it in a subshell, so a failed check stops the check, not your terminal.

{{% details summary="Show the check" %}}

```sh
(
command -v hugo >/dev/null \
  || { echo "❌ Hugo not found — install Hugo Extended ≥ 0.168.0: https://gohugo.io/installation/"; exit 1; }
hugo version | grep -q extended \
  || { echo "❌ Hugo found, but Extended is required (need Sass). Install the extended build: https://gohugo.io/installation/"; exit 1; }
hugo version | grep -Eq 'v0\.(16[8-9]|1[7-9][0-9]|[2-9][0-9]{2,})|v[1-9]' \
  || { echo "❌ Hugo is too old — need ≥ 0.168.0. Update: https://gohugo.io/installation/"; exit 1; }
echo "✅ Hugo $(hugo version | sed -n 's/.*v\([0-9.]*\).*/\1/p') (extended) — meets requirement ≥ 0.168.0."
go version | grep -Eq 'go1\.(2[7-9]|[3-9][0-9])' \
  || { echo "❌ Go is missing or too old — need ≥ 1.27. Install from https://go.dev/dl/"; exit 1; }
echo "✅ Go $(go version | sed -n 's/.*go\([0-9.]*\).*/\1/p') — meets requirement ≥ 1.27."
)
```

Expected output when everything is ready:

```text
✅ Hugo 0.169.0 (extended) — meets requirement ≥ 0.168.0.
✅ Go 1.27.3 — meets requirement ≥ 1.27.
```

If you see a ❌ instead, follow the link in the message to fix it, then re-run the command until you get the ✅.

{{% /details %}}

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

## Where to go next

[Call to action]({{< relref "/hello-world/rtfm/call-to-action" >}}) — three things to do with this.

{{% speaker-notes summary="Speaker notes" %}}

One thing the audience cares about: the changes in this section were written and verified by an AI agent, following AGENTS.md, this repo's rulebook for agent maintainers. The agent ran the check above and the publication gate and confirmed the build was clean before the change shipped.

{{% /speaker-notes %}}

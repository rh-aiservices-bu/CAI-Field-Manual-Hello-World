---
title: How we prepared
description: "This section was built the way the manual teaches: status-gated verification, variant blocks, and an agent that runs the gate."
weight: 30
icon: fa-solid fa-screwdriver-wrench
---

This section follows the manual's own conventions. This page shows three of them applied to the talk itself.

## The publication gate

Every change to this manual is checked by one command before it ships:

```sh
hugo --cleanDestinationDir --gc --minify --environment production \
  --printPathWarnings 2>&1 | grep -i warn | grep -v "css.Sass: libsass"
```

Re-run it and confirm there is no output. Expected output:

```text
(no output)
```

No output means the build is clean.

## How this change ships

{{< variant mode gitops >}}
The change opens as a pull request. CI runs the publication gate on it, and the merge deploys the manual.
{{< /variant >}}

{{< variant mode manual >}}
Run the publication gate locally, confirm there is no output, then push and merge.
{{< /variant >}}

{{< variant mode scripted >}}
An agent makes the change, runs the publication gate, and reports the result before the pull request opens.
{{< /variant >}}

{{< variant version "3.6" >}}
This talk's examples were validated on RHAIE 3.6.
{{< /variant >}}

{{< variant version "3.4 3.5" >}}
On 3.4 or 3.5, expect small command differences; the flow is the same.
{{< /variant >}}

## Verified by an agent

The changes in this section were written and verified by an AI agent, following AGENTS.md, this repo's rulebook for agent maintainers. The agent ran the publication gate above and confirmed the build was clean before the change shipped.

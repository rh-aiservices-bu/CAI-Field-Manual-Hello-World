# Arcade walkthrough — RTFM section

Recording script for the RTFM section of the Hello World field manual. One
chapter per page, in pager order. Pace ~15 seconds per chapter, ~2 minutes total.

**Setup before recording**

- Shipped defaults in the Customize form (`a-customer`, `.ocp.abcd.sandbox1234.opentlc.com`, Show all, 3.6, Speaker 1, Speaker 2, Example Event).
- Browser storage cleared for the site (or use a fresh profile) so the form starts at defaults.
- Build: `hugo --environment production` and serve `public/`, or use the dev server at `/CAI-Field-Manual-Hello-World/`.
- Record at 1280×720 or larger; the `.td-slide` blocks are full-width centered.

**Global rules**

- One action per screen; let the transition finish before narrating.
- Speaker notes are collapsed — do not open them on camera.
- Anything outside this site (ChatGPT, GitHub) is either cut to a pre-recorded take or captioned "link in description".

---

## Chapter 1 — Run The Field Manual (RTFM)  · `/hello-world/rtfm/`

**Screen:** title slide only.

- Hotspot: none. Hold 3s.
- Caption: "You don't read the manual. You and your agent run it."
- Note: the "The arc, in order" list at the bottom is the roadmap — scroll to it for one second to show the five parts, then scroll back up.

## Chapter 2 — Not a replacement  · `/hello-world/rtfm/not-a-replacement/`

**Screen:** "Field Manual != Documentation" slide.

- Hotspot: none. Hold 3s.
- Caption: "Not a replacement for the docs. A continuation — examples from the field."
- Optional: scroll to "Is the field manual a replacement?" and back. Skip if pace is tight.

## Chapter 3 — Your manual, your values  · `/hello-world/rtfm/your-manual-your-values/`

**Screen:** the Customize form (top), then the "A presentation for …" slide below it.

Steps:

1. Hotspot on the **Your name** field. Type a real name (e.g. `Jane`). Every token on the page updates live.
2. Hotspot on the **Event** field. Type `KubeCon`.
3. Scroll down to the slide; hotspot the line **A presentation for Jane**.
   - Caption: "No reload. The page is the presentation."
4. Hotspot **By Speaker 1 and Speaker 2** → optional: edit Speaker 1/2.
5. Hotspot **Welcome to KubeCon**, then the **Working on …** line below it (hold 2s — same form, same tokens, no reload). If pace allows, scroll back up and hotspot the **Cluster** field that feeds it.

Reset the form to defaults after recording (or do this chapter in a scratch profile).

## Chapter 4 — Ask the agent  · `/hello-world/rtfm/ask-the-agent/`

**Screen:** "Ask the agent" slide, then the prompt block.

Steps:

1. Hotspot the slide. Caption: "Same page, second reader."
2. Scroll to **Step 1 — copy this prompt**. Hotspot the copy button / code block.
3. **This is the only non-deterministic step.** Either:
   - cut to a pre-recorded take of the agent answering "Say hi… this field manual" strictly from the page, or
   - caption: "Paste into any agent that can read the page — see link in description."
4. Scroll to **Step 3 — same prompt, real manual**. Hotspot the MaaS link. Caption: "Same contract, real manual: status-gated phases, manifests, verification."

## Chapter 5 — Scripts, YAML, and skills  · `/hello-world/rtfm/scripts-and-skills/`

**Screen:** "Scripts and YAML, not just prose" slide, then "Skills wrap the scripts" slide. Everything else lives inside the **Speaker notes** disclosure.

Steps:

1. Hotspot the first slide. Caption: "The manual ships the automation."
2. Hotspot the second slide. Caption: "The skills call the same scripts."
3. Click the **Speaker notes** disclosure open. Scroll to **The manual ships the automation**; hotspot the `scripts/setup-maas.sh` bullet, then the quick-start screenshot. Caption: "Clone, run the script, read the gate."
4. Scroll to **The skills are thin wrappers**. Hotspot the AI-assisted screenshot. Caption: "The skills call the same scripts."
5. Scroll to **Not meant to improvise new code**. Caption: "The agent drives the automation. It invents nothing the run depends on."

## Chapter 6 — Call to action  · `/hello-world/rtfm/call-to-action/`

**Screen:** "Adopt. Build. Expand / `red.ht/caifm`" slide with QR code, then "Where to go next".

Steps:

1. Hotspot the slide. Hold 3s.
2. Scroll to **Where to go next**. Hotspot each of the three bullets in turn:
   - Duplicate this manual (GitHub link)
   - Read the real MaaS manual
   - Pull requests welcome
3. End card: repo URL + "PRs welcome".

---

**Pre-flight checklist (before hitting record)**

- [ ] `hugo --cleanDestinationDir --gc --minify --environment production --printPathWarnings 2>&1 | grep -i warn | grep -v "css.Sass: libsass"` prints nothing
- [ ] Pager walks forward 1 → 6 through the section without dead ends
- [ ] Customize form edits re-render the "A presentation for …" slide with no reload
- [ ] MaaS link and repo link both load in a fresh tab
- [ ] Browser-storage reset so values ship at defaults

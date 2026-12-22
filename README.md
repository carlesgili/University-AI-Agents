> 🌐 **Languages:** **English** · [Català](README.ca.md)

# University-AI-Agents

Architecture of a **Grok Bot** multi-agent teaching ecosystem for intensive university and business-school workshops, illustrated with a 5-session Google Ads format.

> This repository documents *how the teaching multi-agent ecosystem is architected and operated*. It contains no student data, grades, account IDs, credentials, or internal university documents.

---

## 1. What this repository is and the problem it solves

University lecturers spend a large share of each course edition on academic bureaucracy and repetitive operations: updating slides when a platform interface changes, exporting student packs, publishing materials without flooding the LMS, preparing practice accounts, crossing classroom notes with deliverables and technical evidence, transferring grades, and closing the course with academic coordination.

This repository describes a teaching multi-agent ecosystem that absorbs that operational load so lecturers can stay focused on teaching. A professor leads the system. Grok Bot agents prepare, verify, and wait. Nothing academic, communicative, or billable leaves the loop without explicit professor approval.

The architecture is institution-agnostic. It applies to any university or business school that runs intensive practical workshops — for example a 5-session university Google Ads workshop — without depending on one institution’s internal procedures.

---

## 2. Ecosystem architecture

The ecosystem is organised into **four non-overlapping functional pillars**. Each pillar has a bounded job. Shared platforms (Google Workspace, Moodle, Google Ads) are used by more than one pillar, but each capability lives in only one place.

| Pillar | What it does | Status |
|---|---|---|
| **1. Google Ads Practice Sandbox & Technical Audit** | Creates a Google Ads test Manager Account (MCC) and **9 team practice sub-accounts** so student teams can experiment with real campaign setups and zero ad spend. Audits account configurations in read-only mode against professor-defined evaluation parameters. | Active |
| **2. Curriculum Renewal (2026) & Silent LMS Publishing** | Keeps the master Google Slides deck aligned with 2026 UI and campaign changes. Adds official-docs speaker notes, real read-only UI screenshots, and mandatory visual render verification. Exports session-by-session student packs without speaker notes, produces clean PDF briefs, and uploads to Moodle with notifications disabled and no forum posts. | Active |
| **3. Multimodal Grading Calibration & Academic Admin Closure** | Cross-checks live professor classroom notes, student PDF deliverables, and read-only Google Ads technical audits. Proposes calibrated grades and personalised constructive feedback. After explicit professor approval, writes verified formulas to the master Google Sheet, enters grades, feedback, and attendance into the Moodle gradebook (verified after page reload), and prepares editable closure email drafts for academic coordination. | Active |
| **4. Audiovisual Production & R&D Pipeline** | Turns professor notes into reviewed training videos through a local-first pipeline: `Qwen3-TTS`, phonetic preprocessing, `faster-whisper` QA, `-14 LUFS` normalisation, didactic slides, selective avatar lip-sync, `FFmpeg` assembly at exact 25 fps, SRT subtitles, and unlisted YouTube upload. A brand-profile layer (`Base Comuna - Veu i Vídeo`) keeps the engine reusable across courses and a personal brand. | Active |

### Overview

Human leadership sits above the four Grok Bot layers. The layers operate the teaching platforms. Drafts, proposals, and verification results return to the professor.

```mermaid
flowchart TD
    P["Professor<br/>human leadership and final approval"]

    subgraph GB["Grok Bot · multi-agent teaching layers"]
        A1["Pillar 1<br/>Google Ads practice sandbox<br/>and technical audit"]
        A2["Pillar 2<br/>Curriculum renewal 2026<br/>and silent LMS publishing"]
        A3["Pillar 3<br/>Multimodal grading calibration<br/>and academic admin closure"]
        A4["Pillar 4<br/>Audiovisual production<br/>and R&D pipeline"]
    end

    subgraph T["Tools and platforms"]
        ADS[("Google Ads MCC<br/>plus 9 practice sub-accounts")]
        GW[("Google Workspace")]
        LMS[("Moodle LMS")]
        AV[("Local voice and video pipeline")]
        YT[("YouTube")]
    end

    P --> GB
    A1 --> ADS
    A2 --> GW
    A2 --> LMS
    A2 -.-> ADS
    A3 --> GW
    A3 --> LMS
    A3 -.-> ADS
    A4 --> AV
    A4 --> YT
    A4 -.-> ADS
    GB -->|"drafts, proposals, and verification"| P
```

Pillar 1 owns the practice sandbox and the technical audit. Pillars 2, 3, and 4 consume that sandbox only as a read-only source: live UI screenshots for the curriculum, campaign evidence for grading, and clean practice-account captures for training videos.

---

## 3. Core operational workflows

### Workflow 1. Curriculum renewal, visual QA, and silent LMS publishing

The professor requests a content change, a format adjustment, or the materials for a session. The curriculum layer reads the live master deck so any manual professor edits are preserved. When the Google Ads interface has moved, it takes real screenshots from the practice sandbox in strict read-only mode and writes speaker notes from official documentation. It then updates the master deck, exports session packs without speaker notes, and produces clean PDF briefs. Every modified slide and PDF is rendered and inspected for overlap, clipped text, and layout errors before the professor sees it. After approval, materials are uploaded to Moodle with notifications disabled and with no automatic forum posts.

```mermaid
flowchart LR
    A["Professor request<br/>content, format, or session pack"] --> B["Read the live master deck"]
    B --> C["Read-only UI screenshots<br/>and official documentation"]
    C --> D["Update master deck<br/>session exports and PDF briefs"]
    D --> E["Mandatory visual render QA"]
    E --> F{"Professor validation"}
    F -->|"Adjustments"| B
    F -->|"Approved"| G["Silent Moodle upload<br/>notifications off, no forum posts"]
```

### Workflow 2. Multimodal grading calibration, Moodle gradebook, and academic closure

Before presentations, the grading layer adapts the master evaluation sheet from the previous edition: criteria, average formulas, group-grade inheritance, and the link to the final-grade tab. During classroom presentations the professor sends short unstructured notes, student PDF deliverables, and read-only Google Ads technical audits. The layer contrasts what was presented with what is actually configured, flags strengths, gaps, and contradictions, and proposes a calibrated score plus constructive feedback for each team. The professor reviews, adjusts, and approves. Only then are verified formulas and grades written to the master Google Sheet, grades, feedback, and attendance entered in the Moodle gradebook and checked after a page reload, and an editable closure email draft prepared for academic coordination. The professor reviews and sends that draft.

```mermaid
flowchart TD
    A["Live professor notes<br/>student PDFs and read-only Ads audits"] --> B["Cross-check and inconsistency detection"]
    B --> C["Calibrated grade proposal<br/>and constructive feedback"]
    C --> D{"Professor validation and adjustments"}
    D -->|"Adjustments"| C
    D -->|"Approved"| E["Verified formulas and grades<br/>in the master Google Sheet"]
    E --> F["Moodle gradebook entry<br/>grades, feedback, attendance"]
    F --> G["Verify gradebook after page reload"]
    G --> H["Editable closure email draft<br/>for academic coordination"]
    H --> I{"Professor review and send"}
```

### Workflow 3. Local-first audiovisual production and R&D pipeline

The professor provides the didactic goal, the block structure, and, when needed, a short reference recording or clean practice-account captures. Pre-production checks current Google Ads terminology, drafts a spoken script and a scene-by-scene storyboard, and proposes title options. After approval, the common engine synthesises the voice locally with `Qwen3-TTS` after phonetic preprocessing, checks the take with `faster-whisper` against the script, and normalises loudness to `-14 LUFS`. Visuals come from cleaned screenshots and programmatic `Python/Pillow` didactic slides. Avatar lip-sync is used only on the intro and outro. Local `MuseTalk` and `SadTalker` benches support R&D. `FFmpeg` assembles the video at exact 25 fps, with SRT subtitles, a contact sheet, and A/B thumbnail proposals. After the professor approves publication and chooses a thumbnail, the video is uploaded to YouTube as unlisted, with chapters and playlist placement. The brand-profile layer (`Base Comuna - Veu i Vídeo`) stores colours, type, logos, thumbnail style, and destination channel so the same engine can serve a course channel or a personal brand.

```mermaid
flowchart TD
    A["Professor notes and reference captures"] --> B["2026 research, script, and storyboard"]
    B --> C{"Professor validation"}
    C -->|"Adjustments"| B
    C -->|"Approved"| D["Local Qwen3-TTS<br/>and phonetic preprocessing"]
    D --> E["faster-whisper QA<br/>and -14 LUFS normalisation"]
    E --> F["Clean screenshots<br/>and Python/Pillow slides"]
    E --> G["Selective intro and outro avatar<br/>plus local MuseTalk and SadTalker R&D"]
    F --> H["FFmpeg assembly at exact 25 fps<br/>SRT, contact sheet, A/B thumbnails"]
    G --> H
    H --> I{"Final review and publication OK"}
    I -->|"Approved"| J["Unlisted YouTube upload<br/>chapters and playlists"]
```

On machines with **16 GB RAM**, local voice synthesis and local transcription are not run at the same time.

---

## 4. Human-in-the-loop governance

The professor remains the academic authority. Agents prepare reversible work. Irreversible, communicative, evaluative, or billable actions wait for explicit approval.

| Autonomous reversible preparation | Requires explicit professor approval |
|---|---|
| Read live slides, sheets, PDFs, Moodle configuration, and practice-account structure | Write final grades, compensations, or attendance outcomes to the master sheet or Moodle |
| Take read-only Google Ads UI screenshots and audit configurations against professor parameters | Publish materials to the LMS, even in silent mode |
| Draft slide edits, speaker notes, session exports, PDF briefs, scripts, and storyboards | Send any email, LMS message, or student notification |
| Render slides, PDFs, contact sheets, and thumbnails, and report visual or formula errors | Change Google Ads access roles, invite or revoke users, or grant permissions above standard student level |
| Propose calibrated grades and constructive feedback | Save, publish, or activate campaigns, or generate any ad spend |
| Run local voice synthesis, `faster-whisper` QA, `FFmpeg` assembly, and local lip-sync benches | Upload, edit, publish, or delete a YouTube video; approved uploads stay unlisted by default |
| Prepare editable email drafts and structured handover packs | Approve cloud avatar-animation credits or any paid service after a cost estimate |
| Re-check formulas, Moodle gradebook state after reload, and saved LMS resources after an authorised write | Resolve an unexpected Moodle scale or a doubtful gradebook configuration before any change |

Privacy-first boundaries:

- Teaching work runs on a **dedicated isolated teaching account**, separate from personal or agency accounts.
- Credentials stay in a **vault**. They are never pasted into chat, committed to the repository, or stored in shared folders.
- This public documentation exposes **zero student data**, grades, account IDs, or internal university documents.
- **Zero unapproved grades or emails** leave the system.
- Practice accounts operate with **zero ad spend**.
- Student Google Ads permissions stay at **standard** as the maximum.
- YouTube uploads are **unlisted by default**.
- Original voice recordings stay **local-only**.

---

## 5. Tools, stack, and privacy architecture

- **Grok Bot** — bounded teaching agents, persistent course memory, reusable skills, and on-demand operation during intensive sessions.
- **Google Workspace** — Drive, Slides, Sheets, Docs, and Gmail on the dedicated teaching account. Live files are the source of truth.
- **Google Ads MCC** — one test Manager Account and 9 team practice sub-accounts, used for real campaign practice, read-only audit, and live UI capture, with zero ad spend.
- **Moodle LMS** — silent material publishing and verified gradebook entry through authenticated browser automation, with credentials held in the vault.
- **Qwen3-TTS** — local voice synthesis with phonetic preprocessing, so original recordings never leave the machine.
- **faster-whisper** — local script-versus-audio QA, regenerating only the fragments with diction errors.
- **FFmpeg** — `-14 LUFS` loudness normalisation, exact 25 fps assembly, and SRT subtitle generation.
- **Python + Pillow** — didactic slides, cleaned screenshots, contact sheets, and thumbnail proposals.
- **YouTube Data API** — unlisted upload, thumbnails, caption tracks, chapters, and course playlists, only after professor approval.
- **Local lip-sync R&D** — selective intro and outro avatar animation, with `MuseTalk` and `SadTalker` benches in separate local environments.

Privacy architecture follows the same split as the rest of the ecosystem. Course operations stay on the isolated teaching account. Practice evidence is collected read-only. Voice and transcription stay local. Shared brand documentation (`Base Comuna - Veu i Vídeo`) holds scripts, JSON brand profiles, and change logs, and never holds credentials.

---

## 6. Current status and roadmap

**In production today**

- A Google Ads test MCC with 9 team practice sub-accounts, standard-max student permissions, and zero ad spend.
- Read-only audit of practice-account configurations, plus real UI screenshots for curriculum and video work.
- Master-deck maintenance against current Google Ads UI, with official-docs speaker notes, mandatory visual QA, session-by-session student exports without speaker notes, and clean PDF briefs.
- Silent Moodle publishing of session materials and briefs.
- Cross-check of live classroom notes, student PDFs, and technical audits, with calibrated grade proposals and personalised feedback.
- After professor approval: verified master-sheet formulas, Moodle gradebook entry checked after reload, and editable academic-closure email drafts.
- End-to-end local-first video production: `Qwen3-TTS`, `faster-whisper` QA, `-14 LUFS`, exact 25 fps, SRT, contact sheet, A/B thumbnails, and unlisted YouTube upload with chapters and playlists.
- Modular split between the common production engine and the `Base Comuna - Veu i Vídeo` brand-profile layer.

**Next steps for upcoming course editions**

1. Configure direct read-only connector access to the current edition’s practice MCC, so campaign checks during presentations do not depend on manually exported audits.
2. Run a pre-course Moodle structure review (activities, scales, weights, and roster) so the master sheet and the LMS are aligned from the first session.
3. Add pre-session control routines: practice-account permissions, live curriculum links, and published session materials.
4. Produce a structured pre-audit of each practice sub-account against the professor’s checklist (campaign structure, match types, negative keywords, extensions) as support for human marking.
5. After the closure notice, watch academic-coordination mail only for concrete milestones: grade-publication confirmation, review-period opening, and records ready for signature.

**Next steps for future university courses**

1. Keep a living map that links each slide and training video both to the intensive classroom sessions and to the modules of an asynchronous online course, so a Google Ads change raises an update on both formats.
2. Reuse the same four pillars for other intensive workshops: swap the practice platform, keep the human-in-the-loop rules, and keep the silent LMS and grading-closure pattern.
3. Reduce avatar-animation cost per video with a reusable pre-animated channel outro, animating only the intro, and evaluate pay-per-use avatar APIs.
4. Extend local and hybrid lip-sync for short clips where a lighter animation is enough.
5. Parameterise multi-brand templates so palette, type, intro and outro style, and thumbnails switch from a single configuration file per channel or course.

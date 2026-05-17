# Appendix. Extra work
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
List here all what can be consired as extra work.
</bloquote>

</details>

---

The following features go beyond the minimum requirements of the assignment.

---

## 1. Flashcard Quiz Mode

**Location:** `client-tui/screens/quiz.py`

The TUI client includes an interactive self-assessment session driven by the AI-generated flashcards. After opening a document and loading its materials, the student can press `Q` to enter Quiz Mode.

How it works:
1. Cards are presented one at a time — the question is shown with an accent-bordered box.
2. The student presses `Space` (or the Reveal button) to flip the card and see the answer.
3. They mark themselves: **Y** = I knew it · **N** = I need more practice.
4. After all cards, a score summary is displayed: percentage correct, an emoji verdict, and a "Retry" option.
5. Pressing `R` reshuffles and restarts the deck.

This feature is entirely client-side (no additional API calls after materials are loaded) and extends the TUI beyond simple CRUD into active learning.

---

## 2. Clipboard Copy for New API Keys

**Location:** `client-tui/screens/api_keys.py` — `KeyCreatedModal`

When a new API key is created, the full plaintext key is shown in a `KeyCreatedModal` dialog. A **Copy to Clipboard** button copies the key to the system clipboard using the platform-native command:
- macOS: `pbcopy`
- Linux: `xclip -selection clipboard`
- Windows: `clip`

Because API keys are shown only once, this prevents transcription errors and improves security (no need to manually select text in a terminal).

---

## 3. Anki Export via Auxiliary Service

**Location:** `python-services/export-service/src/formatters/anki_csv.py`

The export-service supports exporting flashcards as an **Anki-importable TSV deck** in addition to Markdown and plain text. The exported `.txt` file includes the standard Anki import headers (`#separator:tab`, `#html:false`) and one `question<TAB>answer` line per flashcard.

Students can import the file directly into Anki via *File → Import* without any manual formatting. This bridges the Learnia AI pipeline with the most widely used spaced-repetition software, enabling students to use Learnia-generated flashcards in their existing Anki study workflow.

---

# Use of AI

**Claude Code (Anthropic)** was used to draft this wiki section and to implement the three extra features listed above (quiz screen, clipboard integration, Anki formatter). All generated code was reviewed and tested by the team.

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Flashcard Quiz Mode implementation | Seyedehsahar Fatemi Abhari | 6h |
| Clipboard copy for API keys | Seyedehsahar Fatemi Abhari | 1h |
| Anki export formatter + tests | Seyedehsahar Fatemi Abhari | 3h |
| Wiki documentation for extra work section | Seyedehsahar Fatemi Abhari | 1h |

# dsh-issue-evidence

Screenshots referenced from issue reports in `zhu1090093659/dsh-web`.

## mobile-enter-content-loss
- `frame1.png` — composer with three lines before pressing Enter
- `frame2.png` — caret at the end of the second line
- `frame3-loss.png` — after the old `onKeydownCapture` path ran `execCommand("insertText", false, "\n")`: the paragraphs are merged/reordered and the first line's text is lost (Lexical reconciles the out-of-band DOM change back from its own state)

Captured with CDP device emulation (400x800, mobile, touch) against a local `dsh web` profile where the mobile adaptation was forced on; the composer element carries `data-lexical-text="true"`.

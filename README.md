# Rattle vs Python Visual Demo

Simple interactive HTML animation showing the core difference:

- **Python**: out-of-bounds list access throws `IndexError` at **runtime** (red crash).
- **Rattle**: same access is a proof obligation. The program **does not build** until you prove the index is in bounds (green blocked / proof required).

## View it

Open the live file:
- [index.html on GitHub](https://github.com/paappraiser/rattle-python-visual/blob/main/index.html) → click the **Raw** button, or
- Enable GitHub Pages (Settings → Pages → Deploy from main branch / root) then visit `https://paappraiser.github.io/rattle-python-visual/`

Click **Run Demo** to see both sides animate.

Rattle is Anthropic’s research-preview dependently-typed language (Rust-like syntax + AnTT proofs, verified down to x86). This is just a visual illustration of the idea, not actual Rattle code.

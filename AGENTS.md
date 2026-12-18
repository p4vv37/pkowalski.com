# Article defaults for pkowalski.com

Apply these defaults to new posts, translations and edits unless the author asks otherwise. Keep changes scoped to the article. For post setup, asset paths, drafts and language variants, follow [Write a post](README.md#write-a-post).

## Writing

- Open with the author's motivation and what was tried. Use first person for the author's own decisions and observations, and “we” or the model, code or device as the subject when explaining a mechanism. Keep the tone of a personal engineering notebook in both Polish and English.
- Name sections after the technique or experiment. For a commit-by-commit walkthrough, keep the step identifiers and titles, and put a direct diff against the previous step under each heading. Summarize the idea in the article and link to the implementation and detailed results.
- Explain what changes, what stays fixed and why the difference matters. Distinguish measured results from estimates and illustrative calculations. End with a concrete observation or a short personal conclusion.

## Figures and demos

Use [the minGPT article](src/content/posts/mingpt-beyond-the-basics.mdx) and [its demos](src/components/MinGPTDemo.astro) as the reference for scope and presentation.

- Choose a static side-by-side figure when simultaneous comparison makes the point, as in RoPE. Use interactive controls when changing an input teaches something, as at a page boundary. For a cover, prefer one clear technical diagram that works at thumbnail size.
- Introduce the experiment in the prose and interpret the result afterwards. Let the section heading do the work: omit numbered widget headers, repeated titles and decorative controls. Give the diagram or form an accessible name. Make simple changes reversible in place; reserve reset controls for state that is hard to restore.
- Keep illustrations in the text flow, on the article background with thin horizontal rules and 0–3 px corner radii. Inherit the site's Ubuntu typography and natural spacing. Use Ubuntu Mono for code, numeric data, formulas and technical identifiers. Scope illustration-specific CSS to the component.
- Use the existing palette by meaning: green for allocated/reused, neutral for free, orange for recomputed. A distinct comparison color such as violet for keys in RoPE is fine. Pair swatches with short labels describing the state, not the color. Use labels, outlines or patterns so color is not the only cue.
- For calculators, show the live calculation with units and emphasize only the result, e.g. `Allocated memory: 3 × 2.25 MiB = 6.75 MiB`. Use plain-language labels and align related values.

## Before handoff

Check each figure in context on narrow mobile and desktop layouts. Verify alt text, legibility, keyboard operation and visible focus for controls. Exercise boundary cases and check the displayed arithmetic. Confirm that the explanation still makes sense without JavaScript and that links point to the intended code and results.

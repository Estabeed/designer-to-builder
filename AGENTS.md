# Repository instructions

This repository supports a beginner-friendly webinar showing designers how to build from Figma with a coding agent.

## Source of truth

Use the supplied Figma file and the selected Figma node as the source of truth for structure, content, states, spacing, typography, colour, and other visual decisions.

## Implementation rules

- Use semantic HTML and CSS only.
- Do not add JavaScript, a framework, a build tool, or third-party dependencies unless explicitly requested.
- Place component styles in `src/components`.
- Place design tokens as CSS custom properties in `src/tokens`.
- Prefer native HTML behaviour and accessibility semantics. For the accordion, use `details` and `summary`.
- Keep the implementation easy for designers with no coding experience to follow during a live session.
- Do not add unrelated files, features, tooling, or abstractions.

## My additions (3rd December 2026)

These rules sit beside the ones above. They do not replace them.

- The home page, `index.html`, uses the Estabeed tokens and components in `src/estabeed`. The accordion preview and `token-check.html` keep the Figma file's own tokens in `src/tokens`. Do not mix the two token sets in one page.
- `src/estabeed` holds copies from the Estabeed design system. Change the values in that repository, then copy the files again. Do not edit them here.
- Still no JavaScript, framework, build tool or third-party dependency. Use native elements, such as `details` for the cards.
- Vercel settings live in `vercel.json`. Keep the file small and explain each change in the pull request.
- Say plainly what is built and what is planned. Do not show a component as finished until it exists in `src/components` with a Figma link.

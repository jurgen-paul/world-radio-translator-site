# World Radio Translator — Launch Checklist

## Positioning and copy

The page positions World Radio Translator as a way to “turn the world’s airwaves into your language.” The primary conversion goal is to move visitors from the hero into the live radio explorer, with a secondary path to understand the three-step experience: find a frequency, listen with context, and save what matters.

## Visual direction

The landing page uses a clean editorial interface with a warm off-white canvas, deep broadcast-green surfaces, emerald and cyan signal accents, Space Grotesk display typography, Inter body copy, a subtle broadcast-grid texture, rounded cards, and restrained motion. The visual language is intended to feel like a calm instrument panel rather than a generic SaaS template.

## Implemented sections

| Section | Purpose | Status |
|---|---|---|
| Sticky header | Brand recognition, page anchors, account access | Complete |
| Hero | Explain value quickly and present the primary CTA | Complete |
| Live translation preview | Make the experience tangible without requiring interaction | Complete |
| Feature strip | Reinforce the three strongest product benefits | Complete |
| How it works | Reduce uncertainty with a three-step explanation | Complete |
| Radio explorer | Preserve and surface the existing live radio product experience | Complete |
| Sticky audio player | Keep playback controls accessible while browsing | Preserved |

## Quality checks

- `npm run lint` passes.
- `npm run build` passes.
- The browser title is `World Radio Translator · Listen beyond borders`.
- The browser description and theme color metadata are set.
- Hero CTA links to `#explorer`.
- Header links resolve to the visible `#how-it-works`, `#features`, and `#explorer` sections.
- The existing station discovery, live translation, favorites, map, and audio player UI remain rendered below the landing page.
- The layout is responsive through mobile-first Tailwind classes and collapses the desktop navigation on smaller screens.
- Reduced-motion preferences disable the decorative waveform and scanline animations.

## Before public launch

- Configure the required Gemini and Firebase environment variables in the deployment environment.
- Confirm the production radio stream proxy and station API behavior.
- Test Google sign-in and Firestore favorites with production credentials.
- Test live translation permissions, browser audio behavior, and transcript downloads in supported browsers.
- Replace the illustrative hero preview strings with live data if the marketing preview should mirror an active session.
- Confirm legal, privacy, and third-party radio stream attribution requirements.

## Asset note

No new binary assets were added. The landing-page art is built with CSS texture, gradients, icons already present in the repository, and an animated waveform so the page remains lightweight and easy to deploy.

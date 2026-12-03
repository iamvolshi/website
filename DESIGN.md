# DESIGN.md — volshi.com

Design rules for every page on volshi.com. Any agent building or editing
these pages reads this file first and follows it. The look is deliberate:
a dark, quiet, editorial surface with one gold accent. It should feel
like a printed record, not a SaaS landing page.

## Color

| Token | Value | Role |
|---|---|---|
| `primary` | `#e6c364` | The gold. Accent, links, primary buttons, key numbers. Used sparingly. |
| `ground-deep` | `#060607` | Page ground. Near black, warm, never pure `#000`. |
| `paper-light` | `#F5F2ED` | Light sections and light-mode paper. Warm off-white. |
| `on-surface` | `#e5e2e1` | Primary text on dark. |
| `on-surface-variant` | `#d0c5b2` | Secondary text on dark. Warm gray, never blue-gray. |
| pale gold | `#f5e6b8` | Highlights inside gold elements, hover tints. |
| deep gold | `#c9a84c` | Borders and rules on gold elements. |

Dark is the default. Gold is an accent, not a fill for large areas.
One gold element per view is usually enough; the number that matters
gets the gold.

## Typography

- **Headlines: Newsreader** (serif). Editorial, calm, large. Display
  sizes run 42px to 68px. Headlines carry the argument; keep them short.
- **Body: Inter** (sans-serif). Plain, readable, no decoration.
- **Labels and telemetry: IBM Plex Mono**, uppercase, letter-spacing
  0.14em to 0.22em, 11px to 12px. Kickers, badges, stat labels, and
  anything that reads like an instrument readout use this. If it looks
  like data, it is set in mono.

Never substitute a generic system stack for these three. Serif for the
voice, sans for the reading, mono for the numbers.

## Layout

- Content sits in a `max-w-7xl` container, centered. Padding goes on
  the container (`px-6 lg:px-12`), never on the full-width section
  around it.
- Sections are full-width bands on `ground-deep`. Alternate with
  `paper-light` only when a section needs to feel like a document page.
- The desktop header is ONE template shared by home, katie, the-system,
  and research. A header change on one page is carried to all four in
  the same commit.
- Generous vertical space. The page breathes; nothing is crammed.

## Shape and controls

- Corners are square or nearly square. `rounded-full` is reserved for
  pills and status dots. No soft 16px-plus card radii.
- Primary button: gold fill, dark text, hover at 80% opacity
  (`bg-primary/80`). Secondary actions are text links or hairline
  bordered buttons, never a second filled color.
- Hairline borders in deep gold or a low-opacity surface tone. No drop
  shadows doing decorative work; separation comes from space and rules.
- No purple gradients, no glassmorphism, no glow effects, no emoji as
  icons. If a mark is needed, draw it or set it in type.

## Imagery

- Real things over stock: the record, the numbers, the machine, the
  work. Charts are drawn from measured data and labeled in mono.
- No generic robot hands, no glowing brains, no abstract mesh art.

## Copy rules that shape the design

- Capability first. The record is the mechanism, not the hook.
- Every number on the page is measured and current. Gains are stated
  in percentages. No invented claims, no placeholder copy: if a slot
  has nothing real to say, it stays empty or says something true.
- No em-dashes. No compliance framing. Plain words, eighth-grade first
  read, depth underneath.
- VOLSHi is spelled with a lowercase i. KATIE, KTN, and K-time keep
  their exact forms.

## The test

Before shipping a page change, ask: does this look like a record a
serious person would trust, or like every other AI site? If it could
be swapped onto a competitor's homepage without anyone noticing, it is
wrong. Redo it in this system.

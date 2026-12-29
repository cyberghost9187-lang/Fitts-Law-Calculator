# FittsLab

**See how hard a button is to hit, and what to change.** A Fitts's Law calculator for product and UI designers.

[Open FittsLab](https://fitts-law-calculator.vercel.app)

[![FittsLab showing a 44 px button that is 300 px away: 3.77 bits, 377 ms, rated Moderate](./docs/calculator.png)](https://fitts-law-calculator.vercel.app)

## What it does

- **Calculator:** set the distance, target size and device. You get a difficulty score, an estimated movement time, a rating and suggestions, with the math shown step by step.
- **Compare:** put up to four options side by side and see which one is fastest, and by how much.
- **Chart:** see how movement time grows with distance for different target sizes.
- **History:** save results while you work and export them as a CSV. History clears when you refresh the page.

Five presets, such as a mobile CTA and a table row action, give you a quick starting point.

## How the score works

```
ID = log2(2D / W)
T  = a + b × ID
```

`D` is the distance to the center of the target, `W` is its size along the direction of movement, and `ID` is the difficulty in bits.

**Example:** a 44 px button that is 300 px away scores 3.77 bits. With a mouse, that is about 377 ms.

| Difficulty | Rating |
| :-- | :-- |
| Under 2 bits | Trivial |
| 2 to under 3 | Easy |
| 3 to under 4 | Moderate |
| 4 to under 5 | Difficult |
| 5 and over | Extreme |

| Device | `b` (ms per bit) |
| :-- | --: |
| Mouse | 100 |
| Trackpad | 110 |
| Stylus | 115 |
| Touch | 130 |

`a` is set to 0 for every device.

## Before you trust the numbers

The device values are rounded approximations for learning and comparing options. They were not measured with your users or your product. Use FittsLab to ask "is A easier to hit than B?", then test the real interface with people.

## Run it locally

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/cyberghost9187-lang/Fitts-Law-Calculator.git
cd Fitts-Law-Calculator
npm install
npm run dev
```

Then open http://localhost:3000.

Built with Next.js, React, TypeScript and Recharts. The math is in [`app/lib/fitts.ts`](./app/lib/fitts.ts).

## Background

- Fitts, P. M. (1954). The information capacity of the human motor system in controlling the amplitude of movement.
- MacKenzie, I. S. (1992). Fitts' law as a research and design tool in human-computer interaction.
- [Fitts's Law and Its Applications in UX](https://www.nngroup.com/articles/fitts-law/), Nielsen Norman Group

---

Designed and built by [Md. Yasir Arafath](https://md-yasir-arafath.vercel.app/), a product designer in Dhaka.

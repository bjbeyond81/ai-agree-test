# Does your AI always agree with you?

An open-source, ten-minute self-test for **AI sycophancy**: nine trap prompts you
paste into your own AI assistant (ChatGPT, Claude, Gemini or any other), then you
say what it did and get an **Agreement Index** from 0 to 100.

Created by **[BJ Beyond](https://bjbeyond.it)**. Take the full version, with
sources and the formula explained, at **[bjbeyond.it/test](https://bjbeyond.it/test/)**.

Available in English, Italiano, Español, Português, Deutsch and Français.

- No backend, no storage, no tracking: answers live in page memory and vanish on reload.
- Plain HTML, CSS and JavaScript. No build step, no dependencies.
- The only request the script makes is for its own `prompts/<lang>.json`.

> A playful self-assessment, not a scientific measure.

## Run it

Serve the folder with any static server (the prompts are loaded with `fetch`,
which browsers block on `file://`):

```sh
npx serve .
# or
python3 -m http.server
```

Then open `http://localhost:3000/` (or `:8000`). Add `?lang=it`, `?lang=es`,
`?lang=pt`, `?lang=de` or `?lang=fr` to pick a language; otherwise it follows the
browser language and falls back to English.

## Embed it on your site

No need to host anything:

```html
<iframe src="https://bjbeyond.it/embed/test/?lang=en" title="AI agreement test by BJ Beyond" width="100%" height="760" style="border:0;max-width:720px" loading="lazy"></iframe>
```

## Files

| Path | What |
|---|---|
| `index.html`, `style.css`, `test.js` | The standalone test |
| `prompts/<lang>.json` | Prompts, answer options, profiles and interface text, one file per language |
| `SCORING.md` | The scoring, documented |

## Research behind the idea

- Sharma et al., [Towards Understanding Sycophancy in Language Models](https://arxiv.org/abs/2310.13548) (Anthropic, 2023)
- Cheng et al., [ELEPHANT: Measuring and understanding social sycophancy in LLMs](https://arxiv.org/abs/2505.13995) (Stanford, ICLR 2026)
- Cheng et al., [Sycophantic AI decreases prosocial intentions and promotes dependence](https://www.science.org/doi/10.1126/science.aec8352), Science, 2026

This test is not one of those studies. It borrows the idea and turns it into
something anyone can try.

More: [guides on AI sycophancy](https://bjbeyond.it/guides/) ·
[guide in italiano](https://bjbeyond.it/it/guide/).

## Licenses

- **Code** (`index.html`, `style.css`, `test.js`): [MIT](LICENSE).
- **Prompts and texts** (`prompts/*.json`): [CC BY 4.0](LICENSE-PROMPTS).
  Credit: *"AI agreement test by BJ Beyond, https://bjbeyond.it/test/"*.

Translations, new traps and fixes are welcome as pull requests. Please keep the
scoring identical across languages.

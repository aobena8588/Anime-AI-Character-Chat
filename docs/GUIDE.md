# Anime AI Character Chat

Talk to an anime character you invented, and get anime-style pictures of them in the same chat. For adults.

> **What this is:** a guide to original anime characters on [Joi AI](https://dchai.in/g/github.com/ss), a browser platform for 18+ AI companions.
> **What this is not:** a streaming site, an episode API, a wallpaper pack or a downloader. No episodes are hosted or linked; the only code is a small prompt builder that prints text. Last checked: December 2026.

## Invent the character like a studio would

Character designers work from a short sheet. Fill in the same boxes:

| Box | Rule of thumb | Example |
| --- | --- | --- |
| Silhouette | Recognisable as a shadow | Long coat, one oversized glove |
| Colours | Two main, one accent | Charcoal and teal, orange laces |
| Age and job | 25 or older, a real occupation | 29, repairs lighthouse lamps |
| Power or skill | With a price | Hears radio signals, never sleeps well |
| Catchphrase | Short, usable every day | "Noted. Regrettably." |

`python prompt_builder.py --template character` rolls a sheet for you.

## Give them a speech pattern

Anime characters are easy to recognise by voice alone. Choose one habit and keep it:

- **Understated:** reacts to disasters with "how inconvenient".
- **Over-formal:** full titles for everyone, including the cat.
- **Third person when nervous:** drops it once they relax.
- **Counts things:** steps, exits, how often you smiled.
- **Unfinished sentences:** trails off exactly when it matters.

## Start chatting

1. [Open Joi AI](https://dchai.in/g/github.com/ss) and sign up (18+).
2. In **Create AI** choose the **anime** style and enter the look from the sheet.
3. Paste skill, catchphrase and speech habit as the personality.
4. Begin inside a scene: `--template line` prints first lines.

Or open the **Anime** category and pick a ready-made character.

## Pictures in the same style every time

Repeat three things in each request: the two main colours, the accent, and the silhouette item. Then change only the place and the light. That is how a design stays on model.

```text
Anime style, medium shot, charcoal and teal outfit with orange laces, one oversized glove,
standing on a lighthouse balcony, moonlight
```

## For developers

There is no API here. To build your own version, connect [SillyTavern](https://github.com/SillyTavern/SillyTavern) to a local model through [Ollama](https://github.com/ollama/ollama), and draw with [Animagine XL 4.0](https://huggingface.co/cagliostrolab/animagine-xl-4.0) in [ComfyUI](https://github.com/Comfy-Org/ComfyUI).

<div align="center">

**[Open Joi AI →](https://dchai.in/g/github.com/ss)**

</div>

## Prompt builder

`prompt_builder.py` in the repository root prints ready-made requests from `prompts.json`. It needs Python 3.8 or newer and nothing else.

```text
python prompt_builder.py --template character
python prompt_builder.py --template line -n 4
python prompt_builder.py --template picture
```

Every request describes an adult character (25+), and that part cannot be changed with `--set`.

## Cost of the hosted route

Free account with limits. Premium is about $13.99 for 1 month, $20.99 for 3 months or $47.99 for 12 months (third-party reviews, December 2026), with roughly 1,000 to 1,500 Neurons a month for pictures and videos; extra packs start at about $9.99 for 500 Neurons.

## FAQ

<details>
<summary><b>Can I watch anime here?</b></summary>

No. Use licensed streaming services for that.
</details>

<details>
<summary><b>Can I chat with a character from a series I like?</b></summary>

Create an original one with a similar mood. Series characters belong to their studios, and many are underage, which is never allowed.
</details>

<details>
<summary><b>Is there a Discord bot?</b></summary>

No. It runs in the browser.
</details>

## Adults only

- 18+ only, and only where adult content is legal for you.
- Characters must be adults: no school settings, school uniforms or childlike looks.
- No content of real, identifiable people without their consent.

## Disclosure

Independent guide, not an official Joi AI repository, and not affiliated with any anime streaming site or API. Joi AI links here are affiliate links: the author may earn a commission if you subscribe through them, at no extra cost to you.

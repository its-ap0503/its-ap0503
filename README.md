<img src="assets/banner.svg" width="100%" alt="Alok Pandey, backend developer. A portrait of Alok drawn entirely in binary digits.">

I'm a final-year computer science student at BIT Mesra who likes the part of an app nobody sees: the queue, the cache, the webhook, and what happens when one of them falls over. I'm **open to learning and to good opportunities**, whether that's a software engineering internship or a full-time role.

[Email](mailto:alokpandey.bitm@gmail.com) · [LinkedIn](https://www.linkedin.com/in/alokpandey05) · [X](https://x.com/pandeyalok05)

## Things I've built

### [Summer-Rise](https://github.com/its-ap0503/Summer-Rise-Youtube-Video-Summariser) · [try it live](https://summer-rise.techwithap.site)

Paste a YouTube lecture and get timestamped notes you can click, plus a quiz. It handles anything from a 5-minute explainer to a 6-hour course.

<img src="assets/summer-rise.svg" width="100%" alt="A 3-hour lecture is split into 15 parts of 12 minutes, summarised 8 at a time, then combined into timestamped notes and a quiz.">

- **The hard part:** a 3-hour transcript fits into one AI request, but the answer doesn't fit back out. So the work runs as a background job that splits the lecture, summarises the parts in parallel and combines them.
- **Fifty people, one job:** a Redis lock means the same link pasted many times is only processed once.
- **It bends before it breaks:** if Redis goes down, summaries still work, just without the fast path.

`FastAPI` `Redis` `PostgreSQL` `Gemini` `pytest`

### [MailFlow](https://github.com/its-ap0503/Tempmail-MailFlow) · [try it live](https://tempmail-mailflow.onrender.com)

A disposable inbox that deletes itself after three minutes. The demo sleeps when nobody is using it, so give it a minute to wake up.

<img src="assets/mailflow.svg" width="100%" alt="An email goes to a Cloudflare Worker, then a Flask webhook that checks a secret, then Redis for 180 seconds, then the browser.">

- **No mail server to run:** a Cloudflare Worker catches the email and hands the raw message to a Flask webhook.
- **No clean-up code:** Redis expires each inbox by itself, so there is nothing to sweep and nothing left behind.
- **Closed by default:** the webhook checks a shared secret in constant time and turns away mail for expired inboxes before parsing it.

`Flask` `Redis` `Cloudflare Workers` `JavaScript`

### [House Design Studio](https://github.com/its-ap0503/house-design-studio) · [download for Windows](https://github.com/its-ap0503/house-design-studio/releases/latest)

A free, open-source Windows app that takes a house from floor plan to structure, blueprints and photoreal pictures. Start from one of 1,060 furnished homes or an empty plot.

<img src="assets/house-design-studio.webp" width="100%" alt="House Design Studio with a furnished floor plan on the left and the same house in 3D on the right.">

- **Structure in one press:** it sets out columns, beams, slabs and footings, then checks them against Indian, American or European codes. These are early estimates, so an engineer still has to confirm them.
- **Pictures without a graphics card:** its own path tracer is written in C and runs as WebAssembly, with a WebGPU version for PCs that have a card.
- **Nothing leaves the PC:** no account, no tracking, and it works offline.

I built it with Claude as my AI coding partner.

`TypeScript` `React` `three.js` `Electron` `C` `WebGPU`

### [Solar System Simulator](https://github.com/its-ap0503/solar-system-simulator) · [download for Windows, Mac or Linux](https://github.com/its-ap0503/solar-system-simulator#download)

A real-time solar system for Windows, Mac and Linux where nothing runs on rails. 52 bodies pull on each other with their real masses, so you can drop in a black hole and watch everything react.

<img src="assets/solar-system-simulator.webp" width="100%" alt="A black hole in the simulator, with its glowing disc bent over the top by gravity.">

- **Checked against real data:** after 10 simulated years, Earth is within 600 km of its position in NASA/JPL's DE421 data. That is less than a tenth of Earth's radius.
- **Einstein included:** Mercury's orbit shifts by 42.98 arcseconds a century, as general relativity predicts.
- **Runs on ordinary PCs:** a graphics card gives the sharpest picture, but it works without one.

I brought the idea and set the direction, and Claude wrote the C++. Milky Way image by Axel Mellinger.

`C++17` `OpenGL` `CMake`

### Smaller things

| Project | What it does |
| --- | --- |
| [MediCare](https://github.com/variablePotato/microland_Hackathon) | Team hackathon app that helps older people take their medicine on time. I integrated the Android version, mobile interface and voice assistant. |
| [BitMitra](https://github.com/its-ap0503/SIH_NEW2025) · [live](https://bitmitra.vercel.app/) | Campus helper that answers in 5 languages. I led the team to 5th place in our college round. |
| [ConvertX](https://github.com/its-ap0503/ConvertX-The-Ultimate-Converter) | Converts between PDF, Word and text files. |
| [File Organiser](https://github.com/its-ap0503/File-Organiser-Script) | Sorts a messy folder into 10 categories, with no dependencies. |

## What I work with

- **Languages:** Python, C++, JavaScript, Bash
- **Backend:** FastAPI, Flask, REST APIs, webhooks, background jobs
- **Data:** Redis, PostgreSQL
- **Infrastructure:** Docker, Linux, Cloudflare Workers, Git
- **Next to learn:** Go, Node.js, Express, Django, MongoDB

## Education

**B.Tech, Computer Science and Engineering**, Birla Institute of Technology, Mesra (2023 to 2027)<br>
**C++ Essentials 1**, Cisco Networking Academy, May 2026 ([credential](https://www.credly.com/badges/e8147484-6db0-491f-8064-95cf66dc2cee))

<details>
<summary><b>Psst: my face says something</b></summary>
<br>

The 0s and 1s in my portrait aren't random. They are ASCII, eight bits to a letter, read left to right. Run this in a clone of [this repo](https://github.com/its-ap0503/its-ap0503) to read them:

```python
import re

svg = open("assets/banner.svg", encoding="utf-8").read()
cells = {}
for path in re.findall(r'<path class="b\d" d="([^"]+)"', svg):
    for x, y, shape in re.findall(r"M([\d.]+) ([\d.]+)([vh])", path):
        cells[round((float(y) - 0.55) / 3.9), float(x)] = "1" if shape == "v" else "0"

bits = "".join(cells[k] for k in sorted(cells))
print(bytes(int(bits[i:i + 8], 2) for i in range(0, len(bits) // 8 * 8, 8)).decode())
```

</details>

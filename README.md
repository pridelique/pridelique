# Chanantida Tanasansomboon (Belle)

**Computer Engineering student at Chulalongkorn University · I build web apps and AI systems, and I security-test what I build.**

[Portfolio](https://pridelique.vercel.app) · [Résumé](https://pridelique.vercel.app/assets/media/resume.pdf) · [3-min intro video](https://pridelique.vercel.app/#intro) · bellechanantida@gmail.com

I'm a first-year CEDT student (Computer Engineering and Digital Technology) in Bangkok. Most of my projects start from a real problem: a shop that needed online orders, a school that needed room booking, my own struggle with Mandarin tones. I care about whether a thing actually works, so I test my models on data they have never seen, report the weak spots, and attack my own apps before anyone else does.

- **Looking for:** a 2027 internship in software engineering, AI/ML or security
- **Right now:** improving my deepfake detection research, and tone signal project
- **Languages:** Thai (native) · English (C1, EF SET) · Chinese (beginner)

---

## Featured projects

### [Minxag](https://github.com/pridelique/Minxag) · [live](https://minxag.vercel.app)
A scrapbook-style planner with 12 pages (focus timer, to-do, calendar, habits, projects and more) and an AI assistant you can talk to in Thai or English. The assistant reads your data and acts for you through **32 tools**.
`React` `TypeScript` `Supabase` `Edge Functions` `Groq LLM` `Web Speech API`

### [Audio-visual deepfake detection](https://github.com/pridelique/audio-visual-deepfake-detection) · [demo notebook](https://colab.research.google.com/github/pridelique/audio-visual-deepfake-detection/blob/main/notebooks/03_demo.ipynb)
Research question: does a deepfake detector still work on a dataset it has never seen? Every model is trained on one dataset and tested on another, for both the voice and the face. On voice, my frozen XLS-R model with a small classifier made **43% fewer errors** than a standard detector.
`Python` `PyTorch` `XLS-R` `CLIP` `EfficientNet`

### [Security-RAG](https://github.com/pridelique/Security-RAG) · [live](https://security-rag.vercel.app)
Answers web security questions in Thai or English and cites every source it used: my own notes, CTF writeups and audits, plus OWASP and MITRE CWE. I compared **12 search methods** and chose the one that won on questions written after tuning, so the result isn't fitted to the test.
`Python` `bge-m3` `BM25` `PyThaiNLP` `Cloudflare Workers AI`

### [Tone Signal](https://github.com/pridelique/tone-signal-zh-th) · [live](https://tone-signal.vercel.app)
Helps Thai speakers practise Mandarin tones. It draws your pitch over the shape the tone should have and explains what to fix in Thai. Pitch detection (YIN) runs in the browser, so your voice never leaves your device. In a pilot on 48 of my own recordings, accuracy went **from 40% to 75%** after I fixed how it reads each speaker's pitch range (one speaker only, so it's a pilot, not a final result).
`TypeScript` `Web Audio` `AudioWorklet` `YIN` `React` `Vitest`

### [Mirai Ordering System](https://github.com/pridelique/Mirai-Ordering-System) · [live](https://mirai-ordering.vercel.app)
**Client project** for a textile company. Customers order yarn, fabric and clothing, pay by PromptPay QR and upload the slip; the owner checks slips and chats with customers from an admin page. I security-tested it with Burp Suite and **fixed 9 issues** before handing it over.
`Next.js` `TypeScript` `Auth.js` `Supabase` `next-intl`

### [Roomsible](https://github.com/pridelique/Roomsible) · [live](https://roomsible.vercel.app)
Room booking for my high school: a live campus map shows which rooms are free each period, and students check in by scanning a QR code at the door.
`Next.js` `Supabase` `Tailwind CSS`

---

## Security

| Repo | What's inside |
|---|---|
| [CTF-writeups](https://github.com/pridelique/CTF-writeups) | 29 writeups from TUCTF 2026 and practice labs (web, pwn, crypto) |
| [Security-Assessments](https://github.com/pridelique/Security-Assessments) | Audits of my own live apps, with formal reports, working notes and evidence |
| [Security-Notes](https://github.com/pridelique/Security-Notes) | What I learn about web security and binary exploitation, in my own words |

---

## Highlights

- 🥉 **Thailand Olympiad in Informatics:** bronze medal at TOI 20 (2024) and TOI 21 (2025)
- 🚩 **TUCTF 2026:** 37th of 748 teams overall, 23rd in the university bracket
- 🛡️ **Women Thailand Cyber Top Talent 2025**
- 🚀 5 web apps live in production, 1 built for a real client

<details>
<summary><b>More awards, leadership and certificates</b></summary>

<br>

**Awards**
- Student Arts and Crafts Fair, Bangkok area: gold medal and 1st place, two years in a row (game development 2024, computer-aided product design 2025)
- Change Innovation Awards 2025: silver medal, engineering and robotics category
- Bangmod Hackathon 2024 (KMUTT): final round, top 36 teams

**Leadership and teaching**
- Teaching assistant, POSN computer camp at KMITL (2026)
- Lead organiser, SW Decoder C (2026)
- President, Robotics and AI Club
- Projects committee, Student Council

**Certificates**
- Fortinet NGFW
- Fortinet Cybersecurity and Cloud Fundamentals
- EF SET English: C1 Advanced

</details>

---

## Tools

**Languages:** C · C++ · Python · TypeScript · JavaScript · SQL
**Web:** React · Next.js · Tailwind CSS · Supabase · Auth.js · Vercel · Cloudflare Workers
**AI / ML:** PyTorch · scikit-learn · LLM agents · RAG · audio signal processing
**Security:** Burp Suite · web pentesting · CTF

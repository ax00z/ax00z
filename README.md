# Amir

I build tools for looking into things: chat exports, suspicious files, photos and insurance claims. I'm a Computer Science graduate in Dubai, looking for a first role in KYC, fraud, digital forensics or data quality. I speak Arabic, English and Farsi.

[**Website**](https://ax00z.github.io) &nbsp;·&nbsp; [**Email**](mailto:a77ranjbar@gmail.com)

## Investigation projects

These are personal projects. The people, chats and claims in them are made up.

<p>
<a href="https://github.com/ax00z/Threadline"><img src="assets/threadline.png" width="49%" alt="Threadline: five people from a made-up scam chat, with lines showing who talks to whom"></a>
<a href="https://ax00z.github.io/bye-exif/"><img src="assets/bye-exif.png" width="49%" alt="ByeExif: a photo turned over to show the place, date and phone recorded inside it"></a>
</p>

**Threadline** turns a long WhatsApp, Telegram or CSV export into a searchable timeline, and shows who talks to whom. It reads Arabic chats and records the original file's SHA-256, so you can tell if the file changes later.

[Code](https://github.com/ax00z/Threadline) &nbsp;·&nbsp; [Practice case: a parcel-fee scam](https://github.com/ax00z/Threadline/tree/main/case-study)<br>
<sub>Python, FastAPI, DuckDB, SvelteKit, Rust</sub>

**ByeExif** shows what a photo gives away, like where and when it was taken, and finds old thumbnails that still show what was cropped out. Then it saves a clean copy. Nothing is uploaded.

[Try it](https://ax00z.github.io/bye-exif/) &nbsp;·&nbsp; [Code](https://github.com/ax00z/bye-exif)<br>
<sub>JavaScript</sub>

**ClaimGuard** checks car insurance claims against 12 fraud rules, and gives a plain reason for every flag.

[Code](https://github.com/ax00z/claimguard)<br>
<sub>Python, pandas, Streamlit</sub>

**Prust** checks Windows programs for suspicious traits without running them, and compares them with a public list of vulnerable and malicious drivers.

[Code](https://github.com/ax00z/Prust)<br>
<sub>Rust</sub>

**SandTrap** tests whether a banking chatbot can be talked into things it should refuse, like a refund over the limit. It has 12 attacks in English, and the same 12 in Arabic or a mix.

[Code](https://github.com/ax00z/SandTrap) &nbsp;·&nbsp; [Why I built it](https://ax00z.github.io/blog/arabic-bank-bots/)<br>
<sub>Python, LLM security</sub>

## Data and automation

- [**Locktrace**](https://ax00z.github.io/Locktrace/) maps reported car and bike thefts in Toronto, from police open data. [Code](https://github.com/ax00z/Locktrace)<br><sub>Python, React, TypeScript, GitHub Actions</sub>
- **Order Desk** takes orders by chat, in Arabic, English or Arabizi, and puts them into Odoo. [Watch the demo](https://ax00z.github.io/order-desk.mp4) or read [how I built it](https://ax00z.github.io/blog/building-order-desk/)<br><sub>Python, FastAPI, Odoo, SQLite, Docker</sub>

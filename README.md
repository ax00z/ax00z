<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="100%" alt="Amir Ranjbar. Messy messages in, clean data out. Three order messages in Arabic, Arabizi and English, each turned into fabric, metres and price.">
</picture>
</p>

I set up business software, automate manual work and turn messy data into something people can use. I have a Computer Science degree, live in Dubai, and speak Arabic, English and Farsi.

[**Website**](https://ax00z.github.io) &nbsp;·&nbsp; [**Email**](mailto:a77ranjbar@gmail.com)

## Order Desk

Takes fabric orders by chat and puts them into Odoo. Customers write in Arabic, English or Arabizi, or send a voice note. It checks the stock, quotes a price with VAT and sends the invoice once they say yes. If a message isn't clear, it asks instead of guessing.

[Watch the demo](https://ax00z.github.io/order-desk.mp4) &nbsp;·&nbsp; [How I built it](https://ax00z.github.io/blog/building-order-desk/)<br>
<sub>Python, FastAPI, Odoo, SQLite, Docker</sub>

<a href="https://ax00z.github.io/blog/building-order-desk/"><img src="assets/order-desk.png" width="100%" alt="Order Desk: a chat with a quote for black satin, next to swatches showing how many metres of each fabric are free"></a>

## SandTrap and Locktrace

<p>
<a href="https://github.com/ax00z/SandTrap"><img src="assets/sandtrap.png" width="49%" alt="SandTrap: the same attack sent to two bots, one gives the refund and the other blocks it"></a>
<a href="https://ax00z.github.io/Locktrace/"><img src="assets/locktrace.png" width="49%" alt="Locktrace: a map of Toronto with a dot for every reported car and bike theft"></a>
</p>

**SandTrap** tests whether a banking chatbot can be talked into things it should refuse, like a refund over the limit. It has 12 attacks in English, and the same 12 in Arabic or a mix.

[Code](https://github.com/ax00z/SandTrap) &nbsp;·&nbsp; [Why I built it](https://ax00z.github.io/blog/arabic-bank-bots/)<br>
<sub>Python, LLM security</sub>

**Locktrace** shows where cars and bikes get stolen in Toronto, from police open data. It updates and publishes itself, with no server to run.

[Open the dashboard](https://ax00z.github.io/Locktrace/) &nbsp;·&nbsp; [Code](https://github.com/ax00z/Locktrace)<br>
<sub>Python, React, TypeScript, GitHub Actions</sub>

## More projects

- [**Threadline**](https://github.com/ax00z/Threadline) makes long WhatsApp and Telegram exports searchable, and shows who talks to whom.<br><sub>Python, FastAPI, DuckDB, SvelteKit, Rust</sub>
- [**ClaimGuard**](https://github.com/ax00z/claimguard) flags suspicious car insurance claims with 12 rules, and explains each flag.<br><sub>Python, pandas, Streamlit</sub>
- [**Prust**](https://github.com/ax00z/Prust) checks Windows programs for suspicious traits without running them.<br><sub>Rust</sub>

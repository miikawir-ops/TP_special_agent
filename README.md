TP Special Agent
Daily transfer pricing & international tax intelligence — powered by Gemini (gemini-3.5-flash-lite by default; override with the GEMINI_MODEL environment variable), published via GitHub Pages.
Live report: https://miikawir-ops.github.io/TP_special_agent/tp_report.html
Run stats: https://miikawir-ops.github.io/TP_special_agent/run_stats.json — Gemini vs. fallback item counts, retries and 503 errors for the latest run (failed Gemini calls are retried with backoff)
Sister agent: AI Valuechain Agent

What it does
Every morning at 07:00 EET (05:00 UTC), a GitHub Actions workflow:

Pulls TP/tax news from specialist RSS feeds (OECD, MNE Tax, EU Tax Observatory, ITR, and more)
Scrapes targeted sources without RSS (KHO, EUR-Lex)
Filters to confirmed transfer pricing & taxation content only
Classifies each item with Gemini: assigns a TP lens, importance score (1–5), and AI summary
Checks whether article URLs are openly accessible (no paywall)
Renders a static HTML report and commits it to GitHub Pages


TP focus lenses
All content is transfer pricing and taxation. Lenses are secondary tags:

Intangibles & IP
Business restructuring
Finance & treasury
PE & attribution
AI & digital economy
Court decisions
Pillar Two / GloBE
Dispute resolution / MAP
Documentation & CbCR
General TP


Setup
1. Create the repository
bashgit clone https://github.com/miikawir-ops/TP_special_agent
cd TP_special_agent
2. Add your Gemini API key
Go to Settings → Secrets and variables → Actions → New repository secret

Name: GEMINI_API_KEY
Value: your key from Google AI Studio

3. Enable GitHub Pages
Go to Settings → Pages

Source: Deploy from a branch
Branch: main / / (root)

4. Trigger the first run
Go to Actions → Daily TP Special Agent Report → Run workflow
The report will be live at https://miikawir-ops.github.io/TP_special_agent/tp_report.html

Local development
bashpip install -r requirements.txt
export GEMINI_API_KEY=your_key_here
python scripts/run_agent.py
open tp_report.html

Cost

GitHub Actions: free (public repo, well within 2,000 min/month limit)
Gemini API: free tier (limits depend on the model and Google's current quotas; a daily run makes about 10 requests, plus retries)
GitHub Pages: free

Total: $0/month



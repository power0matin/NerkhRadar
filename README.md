<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8%2B-blue?logo=python" />
  <img src="https://img.shields.io/badge/aiogram-3.8.0-brightgreen" />
  <img src="https://img.shields.io/badge/License-MIT-yellow" />
  <img src="https://img.shields.io/badge/Status-Active-green" />
</p>

**NerkhRadar** (نرخ‌ردار) is a powerful **Telegram bot** built with Python and `aiogram` to deliver **real-time market data** for dollar 💵, gold 🪙, and cryptocurrencies 🪙.
It includes features like **price alerts**, **daily/weekly reports**, **charts**, **price history**, and a **Flask web app** for visualization — all in a modular and extensible architecture.

<p align="center">
  <a href="https://matinshahabadi.ir/projects/nerkhradar/"><img src="https://img.shields.io/badge/Portfolio-View%20project-0EA5E9?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="View project on Matin Shahabadi's portfolio"></a>
</p>

## 🚀 Features

| Command                                 | Description                                                                                  |
| --------------------------------------- | -------------------------------------------------------------------------------------------- |
| `/dollar`                               | Real-time dollar price in Toman (from [tgju.org](https://www.tgju.org/)).                    |
| `/gold`                                 | Prices for gram of gold, gold coin, and global ounce.                                        |
| `/crypto`                               | Cryptocurrency prices (BTC, ETH, SOL) via [CoinGecko API](https://www.coingecko.com/en/api). |
| `/coin <symbol>`                        | Price of a specific coin (e.g., `/coin btc`).                                                |
| `/chart <asset> <daily/weekly>`         | Generate and send a chart using Matplotlib.                                                  |
| `/history <asset>`                      | Price history for the past 7 days.                                                           |
| `/convert <amount> <asset> to <target>` | Convert between currencies (e.g., `/convert 100 usdt to toman`).                             |
| `/alert <asset> <condition> <value>`    | Set custom alerts (e.g., `/alert btc >110000`).                                              |
| `/settings`                             | Manage preferences (currency, report time, crypto list).                                     |
| `/settime HH:MM`                        | Set custom time for daily reports.                                                           |
| `/setcurrency <toman/dollar/tether>`    | Set preferred currency.                                                                      |
| `/setcrypto <coin1,coin2,...>`          | Customize watchlist.                                                                         |

✨ **Extra capabilities:**

* 🕒 Daily reports at configurable time
* 📢 Alerts for >3% price changes or custom values
* 📊 Weekly PDF reports
* 🌐 Flask-based dashboard (`http://localhost:5000`)

## 📂 Project Structure

```plaintext
nerkhradar/
├── bot.py               # Main bot logic
├── handlers/            # Command handlers
│   ├── commands.py      # /dollar, /gold, /crypto, /coin
│   ├── alerts.py        # Price alerts
│   ├── charts.py        # Chart generation
│   ├── history.py       # Price history
│   ├── conversions.py   # Currency conversion
│   ├── settings.py      # User settings
├── utils/
│   ├── data_fetcher.py  # APIs & scraping
│   ├── pdf_generator.py # PDF report generation
├── scheduler.py         # Task scheduling
├── database.py          # SQLite management
├── templates/
│   ├── report_template.html
├── web/
│   ├── app.py           # Flask web app
├── requirements.txt
├── README.md
├── TODO.md
```

## 🛠️ Installation

### Prerequisites

* Python 3.8+
* Git
* Telegram bot token (from [BotFather](https://t.me/BotFather))

### Steps

```bash
<h1 align="center">1. Clone the repository</h1>

<!-- repo-badges:start -->
<p align="center">
  <a href="https://hits.sh/github.com/power0matin/NerkhRadar/"><img src="https://hits.sh/github.com/power0matin/NerkhRadar.svg?style=flat-square&amp;label=Views&amp;labelColor=18181B&amp;color=0EA5E9&amp;logo=github" alt="Repository Views"/></a>
  <a href="https://github.com/power0matin/NerkhRadar/stargazers"><img src="https://img.shields.io/github/stars/power0matin/NerkhRadar?style=flat-square&amp;label=Stars&amp;labelColor=18181B&amp;color=F59E0B&amp;logo=github&amp;logoColor=white" alt="GitHub Stars"/></a>
  <a href="https://github.com/power0matin/NerkhRadar/forks"><img src="https://img.shields.io/github/forks/power0matin/NerkhRadar?style=flat-square&amp;label=Forks&amp;labelColor=18181B&amp;color=6366F1&amp;logo=github&amp;logoColor=white" alt="GitHub Forks"/></a>
  <a href="https://github.com/power0matin/NerkhRadar/issues"><img src="https://img.shields.io/github/issues/power0matin/NerkhRadar?style=flat-square&amp;label=Issues&amp;labelColor=18181B&amp;color=22C55E&amp;logo=github&amp;logoColor=white" alt="GitHub Issues"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/power0matin/NerkhRadar?style=flat-square&amp;label=License&amp;labelColor=18181B&amp;color=EF4444&amp;logo=github&amp;logoColor=white" alt="GitHub License"/></a>
</p>
<!-- repo-badges:end -->

git clone https://github.com/power0matin/nerkhradar.git
cd nerkhradar

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate    # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure the bot token (never commit .env)
cp .env.example .env
# Edit .env and set TELEGRAM_BOT_TOKEN, then load it into the shell:
set -a
source .env
set +a

# 5. Run the bot
python bot.py
```

Optional — **Run the web app**:

```bash
cd web
python app.py
```

Visit: [http://localhost:5000](http://localhost:5000)

## 📚 Dependencies

Main packages:

* `aiogram==3.8.0` — Telegram bot framework
* `aiohttp==3.9.5` — Async HTTP requests
* `beautifulsoup4==4.12.3` — Web scraping
* `matplotlib==3.9.1` — Chart generation
* `fpdf==1.7.2` — PDF generation
* `apscheduler==3.10.4` — Scheduling
* `flask==3.0.3` — Web app

See `requirements.txt` for the full list.

## 🌐 Data Sources

* 💵 **Dollar & Gold** → [tgju.org](https://www.tgju.org/) (scraping via `data_fetcher.py`)
* 🪙 **Crypto** → [CoinGecko API](https://www.coingecko.com/en/api) (no auth required)
* 📰 **News** → planned (Bloomberg & other sources)

## ⚙️ Usage

### 1. Start the bot

Run:

```bash
python bot.py
```

Then use commands like `/dollar` or `/chart btc daily`.

### 2. Web dashboard

```bash
python web/app.py
```

View real-time market data on your browser.

### 3. Database

* All settings and alerts stored in `bot.db` (SQLite)
* Auto-initialized on first run.

## 🔍 Notes

<details>
<summary>📌 Important Considerations</summary>

* 🧭 **Scraping**: Update `tgju.org` selectors if page structure changes.
* 🌍 **Language**: Persian is default; English support planned.
* 📱 **Mobile app**: Future plan (e.g., with Kivy or Flutter).
* ⏳ **Rate limits**: CoinGecko API has call limits.
* 🛡 **Error handling**: Add robust handling in production.

</details>

## 🤝 Contributing

Contributions are welcome 🧑‍💻

1. Fork the repo
2. Create a branch `git checkout -b feature-name`
3. Commit changes `git commit -m "Add feature"`
4. Push `git push origin feature-name`
5. Open a Pull Request

See [`TODO.md`](docs/TODO.md) for open tasks.

## 📜 License

This project is licensed under the [Apache-2.0 License](LICENSE).

## 📬 Contact

**Matin Shahabadi (متین شاه‌آبادی / متین شاه آبادی)**

* Website: [matinshahabadi.ir](https://matinshahabadi.ir)
* Email: [me@matinshahabadi.ir](mailto:me@matinshahabadi.ir)
* GitHub: [power0matin](https://github.com/power0matin)
* LinkedIn: [matin-shahabadi](https://www.linkedin.com/in/matin-shahabadi)

<!-- Copy-paste in your Readme.md file -->
<p align="center">
  <a href="https://next.ossinsight.io/widgets/official/analyze-repo-stars-history?repo_id=1031258005" target="_blank" style="display: block" align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://next.ossinsight.io/widgets/official/analyze-repo-stars-history/thumbnail.png?repo_id=1031258005&amp;image_size=auto&amp;color_scheme=dark" width="721" height="auto">
      <img alt="Star History of power0matin/NerkhRadar" src="https://next.ossinsight.io/widgets/official/analyze-repo-stars-history/thumbnail.png?repo_id=1031258005&amp;image_size=auto&amp;color_scheme=light" width="721" height="auto">
    </picture>
  </a>
</p>

<!-- Made with [OSS Insight](https://ossinsight.io/) -->

<p align="center">
  Created by <a href="https://github.com/power0matin">power0matin</a>
</p>

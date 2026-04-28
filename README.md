BMC1-Pol-Trader

A lightweight Polygon-based cryptocurrency paper trading terminal built in Python. This tool provides real-time raw data feeds, manual trading controls (buy/sell), and a compact terminal 
dashboard for fast decision-making.
---

🚀 Features

Live price feed 
(Polygon tokens via DexScreener)

Manual trading (paper trading only)

Fixed $50 trade size
Compact terminal dashboard (no charts)
15-line rolling live feed 
(latest always on top)
Real-time PnL, ROI, trade stats

Keyboard controls:

b → Buy
s → Sell
x → Exit


Contract address validation 
(Polygon only)

JSON trade logging with 
auto-archive at 10,000 records
---

🧱 Project Structure

BMC1-Pol-Trader/
│
├── main.py       # Entry point + UI + input handling
├── data_feed.py  # Live price data (DexScreener)
├── trader.py     # Paper trading logic
├── storage.py    # Save/load trades (JSON)
│
├── data/
│   ├── trades_current.json
│   └── archive/
│
└── README.md

---
⚙️ Requirements

Install Python packages:
   pip install rich requests keyboard
---
🛠️ PowerShell Setup (Simple)
Run these commands step-by-step:
     mkdir BMC1-Pol-Trader
     cd BMC1-Pol-Trader

mkdir data
mkdir data\archive

ni main.py
ni data_feed.py
ni trader.py
ni storage.py
ni README.md
ni data\trades_current.json
---
▶️ How It Will Work
1. Run the app:
        python main.py
2. Enter a Polygon contract address
3. If valid:
         Dashboard starts
          Live feed begins
4. Use keyboard:
          Press b to BUY
          Press s to SELL
          Press x to EXIT
---
📊 Dashboard Layout

BAL:1000 | PnL:+25 | ROI:+2.5% | T:12 | W:8 | L:4 | Vol:600
LAST: BUY @0.00210 $50 | NEXT: SELL @0.00235 +5.95

TIME     PRICE     Δ        %        TREND
12:01:05 0.00231  +0.0001  +2.1%    BULL
...
(15 rows max, newest on top)
---

⚠️ Notes:  This is a paper trading tool 
            (no real money)
            Data feed is near real-time 
            (milliseconds, not microseconds)

Requires internet connection
---
🎯 Next Steps

After setup, build modules in this order:
1. main.py (UI + contract validation)
2. data_feed.py (live price)
3. trader.py (buy/sell logic)
4. storage.py (JSON logging)


---

Keep it simple. Build it working first, then improve.

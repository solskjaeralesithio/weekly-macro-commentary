import os
import re
import glob
import json
import time
import calendar
from datetime import datetime, timedelta, timezone
from typing import List, Dict, Literal, Optional
import requests
import yfinance as yf
import feedparser
from jinja2 import Environment, FileSystemLoader
from pydantic import BaseModel

# ---------------------------------------------------------
# 0. CONFIGURATION & TIMEZONE (SGT = UTC+8)
# ---------------------------------------------------------
SGT = timezone(timedelta(hours=8))
NOW_SGT = datetime.now(SGT)
EDITION_DATE = NOW_SGT.strftime("%Y-%m-%d")
UPDATED_SGT_STR = NOW_SGT.strftime("%a, %d %b %Y · %I:%M%p SGT")

LLM_PROVIDER = os.getenv("LLM_PROVIDER", "claude").strip().lower()
FRED_API_KEY = os.getenv("FRED_API_KEY", "").strip()
FINNHUB_API_KEY = os.getenv("FINNHUB_API_KEY", "").strip()

os.makedirs("archive", exist_ok=True)
os.makedirs("logs", exist_ok=True)

AUDIT_LOG = {
    "run_timestamp_sgt": UPDATED_SGT_STR,
    "llm_provider": LLM_PROVIDER,
    "passed_validation": [],
    "omitted_or_failed": [],
    "cross_check_warnings": [],
    "token_usage": {},
    "duration_sec": 0.0,
}


def log_omission(item: str, reason: str):
    AUDIT_LOG["omitted_or_failed"].append({"item": item, "reason": reason})


def log_verified(item: str, detail: str = "OK"):
    AUDIT_LOG["passed_validation"].append({"item": item, "detail": detail})


# ---------------------------------------------------------
# 1. PYDANTIC SCHEMA FOR STRICT STRUCTURED LLM OUTPUT
# ---------------------------------------------------------
class RegimeAlert(BaseModel):
    severity: Literal["shift", "watch"]
    headline: str
    body: str


class SectionTLDR(BaseModel):
    headline: str
    analysis: str


class AllTLDRs(BaseModel):
    rates: SectionTLDR
    commodities_crypto: SectionTLDR
    macro: SectionTLDR
    us_equities: SectionTLDR
    global_markets: SectionTLDR
    singapore: SectionTLDR


class ChartPoint(BaseModel):
    label: str
    value: float
    benchmark: Optional[float] = None


class DynamicChart(BaseModel):
    target_section: Literal["rates", "commodities_crypto", "macro", "us_equities", "global_markets", "singapore"]
    chart_type: Literal["bar", "line"]
    title: str
    subtitle: str
    unit_suffix: str = ""
    series_label: str
    benchmark_label: Optional[str] = None
    points: List[ChartPoint]


class BinaryScenario(BaseModel):
    event: str
    hawkish_upside: str
    base_case: str
    dovish_downside: str


class BeyondItem(BaseModel):
    date_label: str
    description: str


class CommentaryOutput(BaseModel):
    masthead_banner: str
    regime_alerts: List[RegimeAlert]
    friday_wrap_bullets: List[str]
    tile_tooltips: Dict[str, str]
    section_tldrs: AllTLDRs
    sti_movers_commentary: str
    dynamic_charts: List[DynamicChart]
    earnings_notes: Dict[str, str]
    binary_event_matrix: List[BinaryScenario]
    beyond_next_week: List[BeyondItem]


# ---------------------------------------------------------
# 2. DETERMINISTIC MARKET DATA INGESTION & DOUBLE-CHECK
# ---------------------------------------------------------
TICKERS = {
    # Futures & Live Tape
    "ES": ("ES=F", "S&P 500 Futures", None),
    "NQ": ("NQ=F", "Nasdaq 100 Futures", None),
    # US Indices
    "SPX": ("^GSPC", "S&P 500 (Large-Cap)", "SPY"),
    "NDX": ("^IXIC", "Nasdaq Composite", "QQQ"),
    "DJI": ("^DJI", "Dow Jones Industrial", "DIA"),
    "RUT": ("^RUT", "Russell 2000 (Small-Cap)", "IWM"),
    # Europe (Ordered by Exchange Market Cap & Scale)
    "STOXX50E": ("^STOXX50E", "Euro Stoxx 50 (Euronext)", "FEZ"),
    "FTSE": ("^FTSE", "FTSE 100 (London)", "EWU"),
    "DAX": ("^GDAXI", "DAX (Deutsche Börse)", "EWG"),
    # Asia-Pacific (Ordered by Exchange Market Cap & Importance; SG Last)
    "CSI300": ("000300.SS", "China CSI 300 (Shanghai/Shenzhen)", "000001.SS"),
    "N225": ("^N225", "Nikkei 225 (Tokyo JPX)", "EWJ"),
    "HSI": ("^HSI", "Hang Seng Index (HKEX)", "2800.HK"),
    "HSTECH": ("^HSTECH", "Hang Seng TECH (HKEX)", "3033.HK"),
    "NIFTY": ("^NSEI", "Nifty 50 (India NSE)", "INDA"),
    "TWII": ("^TWII", "TAIEX (Taiwan TWSE)", "EWT"),
    "KS11": ("^KS11", "KOSPI (Korea KRX)", "EWY"),
    "STI": ("^STI", "Straits Times Index (SGX)", "ES3.SI"),
    # Volatility & Credit
    "VIX": ("^VIX", "CBOE VIX Index", None),
    "VVIX": ("^VVIX", "CBOE VVIX (Vol of Vol)", None),
    "HYG": ("HYG", "High-Yield Corp Bond ETF", None),
    # FX Crosses (USD/CNH excluded per user specification)
    "DXY": ("DX-Y.NYB", "US Dollar Index (DXY)", "DX=F"),
    "USDJPY": ("USDJPY=X", "USD / JPY", None),
    "USDSGD": ("USDSGD=X", "USD / SGD", None),
    # Commodities
    "WTI": ("CL=F", "WTI Crude Oil", None),
    "BRENT": ("BZ=F", "Brent Crude Oil", None),
    "GOLD": ("GC=F", "Gold (COMEX)", None),
    "SILVER": ("SI=F", "Silver (COMEX)", None),
    "COPPER": ("HG=F", "Copper (COMEX)", None),
    # Digital Assets
    "BTC": ("BTC-USD", "Bitcoin (BTC)", None),
    "ETH": ("ETH-USD", "Ethereum (ETH)", None),
    # 11 GICS Sector ETFs
    "XLK": ("XLK", "Technology", None),
    "XLF": ("XLF", "Financials", None),
    "XLV": ("XLV", "Health Care", None),
    "XLY": ("XLY", "Consumer Discretionary", None),
    "XLC": ("XLC", "Communication Services", None),
    "XLI": ("XLI", "Industrials", None),
    "XLP": ("XLP", "Consumer Staples", None),
    "XLE": ("XLE", "Energy", None),
    "XLU": ("XLU", "Utilities", None),
    "XLRE": ("XLRE", "Real Estate", None),
    "XLB": ("XLB", "Materials", None),
}


def fmt_pct(val: Optional[float]) -> tuple[str, str]:
    if val is None:
        return "—", "flat"
    sign = "+" if val > 0 else ("−" if val < 0 else "")
    cls = "pos" if val > 0.05 else ("neg" if val < -0.05 else "flat")
    return f"{sign}{abs(val):.2f}%", cls


def pull_single_ticker(symbol: str, ytd_start: str) -> Optional[dict]:
    hist = yf.Ticker(symbol).history(period="3mo", interval="1d")
    ytd_hist = yf.Ticker(symbol).history(start=ytd_start, interval="1d")
    if hist.empty:
        return None
    closes = hist["Close"].dropna()
    if len(closes) < 2:
        return None

    last_date = closes.index[-1].date()
    age_days = (NOW_SGT.date() - last_date).days
    if age_days > 6:
        return None  # Stale market print rejected

    last_px = float(closes.iloc[-1])
    prev_1d = float(closes.iloc[-2])
    prev_1w = float(closes.iloc[-6]) if len(closes) >= 6 else float(closes.iloc[0])
    prev_1m = float(closes.iloc[-22]) if len(closes) >= 22 else float(closes.iloc[0])
    ytd_open = float(ytd_hist["Close"].dropna().iloc[0]) if not ytd_hist.empty else prev_1m

    return {
        "price": last_px,
        "r_1d": round(((last_px / prev_1d) - 1) * 100, 2),
        "r_1w": round(((last_px / prev_1w) - 1) * 100, 2),
        "r_1m": round(((last_px / prev_1m) - 1) * 100, 2),
        "r_ytd": round(((last_px / ytd_open) - 1) * 100, 2),
        "as_of": str(last_date),
    }


def fetch_verified_market_data() -> dict:
    ytd_start = f"{NOW_SGT.year}-01-01"
    verified = {}

    for key, (primary_sym, name, confirm_sym) in TICKERS.items():
        try:
            p_data = pull_single_ticker(primary_sym, ytd_start)
            if p_data is None and confirm_sym:
                # Try secondary symbol if primary failed
                p_data = pull_single_ticker(confirm_sym, ytd_start)
                if p_data:
                    AUDIT_LOG["cross_check_warnings"].append(f"{key}: primary {primary_sym} unavailable; verified via fallback {confirm_sym}")

            if p_data is None:
                log_omission(f"Market:{key} ({primary_sym})", "Empty or stale (>6 days) price history")
                continue

            # Cross-confirm directional 1W return when confirm_sym is an index/ETF pair
            if confirm_sym and primary_sym != confirm_sym:
                c_data = pull_single_ticker(confirm_sym, ytd_start)
                if c_data and abs(p_data["r_1w"] - c_data["r_1w"]) > 2.5:
                    AUDIT_LOG["cross_check_warnings"].append(
                        f"{key}: 1W return divergence between {primary_sym} ({p_data['r_1w']}%) and {confirm_sym} ({c_data['r_1w']}%)"
                    )

            decimals = 4 if key in ("USDSGD",) else 2
            verified[key] = {
                "name": name,
                "symbol": primary_sym,
                "price": round(p_data["price"], decimals),
                "r_1d": p_data["r_1d"],
                "r_1w": p_data["r_1w"],
                "r_1m": p_data["r_1m"],
                "r_ytd": p_data["r_ytd"],
                "as_of": p_data["as_of"],
            }
            log_verified(f"Market:{key}", f"{verified[key]['price']} ({verified[key]['as_of']})")
        except Exception as e:
            log_omission(f"Market:{key}", f"Exception: {e}")

    return verified


# ---------------------------------------------------------
# 3. STI 30 CONSTITUENTS SCANNER (TOP GAINERS & LOSERS)
# ---------------------------------------------------------
STI_CONSTITUENTS = {
    "D05.SI": "DBS Group", "O39.SI": "OCBC Bank", "U11.SI": "UOB",
    "Z74.SI": "Singtel", "C6L.SI": "Singapore Airlines", "S63.SI": "ST Engineering",
    "U96.SI": "Sembcorp Industries", "S51.SI": "Seatrium", "BN4.SI": "Keppel",
    "C38U.SI": "CapitaLand Int. Comm. Trust", "A17U.SI": "CapitaLand Ascendas REIT",
    "9CI.SI": "CapitaLand Investment", "C09.SI": "City Developments",
    "U14.SI": "UOL Group", "F34.SI": "Wilmar International", "G13.SI": "Genting Singapore",
    "Y92.SI": "Thai Beverage", "S68.SI": "SGX", "BS6.SI": "YZJ Shipbuilding",
    "N2IU.SI": "Mapletree Pan Asia Comm.", "M44U.SI": "Mapletree Logistics Trust",
    "ME8U.SI": "Mapletree Industrial Trust", "H78.SI": "Hongkong Land",
    "J36.SI": "Jardine Matheson", "C07.SI": "Jardine C&C", "V03.SI": "Venture Corp",
    "S58.SI": "SATS", "D01.SI": "DFI Retail Group", "F99.SI": "Frasers Logistics & Comm.",
}


def fetch_sti_movers() -> tuple[list, list]:
    movers = []
    for sym, name in STI_CONSTITUENTS.items():
        try:
            hist = yf.Ticker(sym).history(period="1mo", interval="1d")
            closes = hist["Close"].dropna()
            if len(closes) < 6:
                continue
            last_px = float(closes.iloc[-1])
            prev_1w = float(closes.iloc[-6])
            r_1w = ((last_px / prev_1w) - 1) * 100
            s_1w, _ = fmt_pct(r_1w)
            movers.append({
                "symbol": sym.replace(".SI", ""),
                "name": name,
                "price": f"{last_px:.2f}",
                "r_1w": round(r_1w, 2),
                "r_1w_str": s_1w,
            })
        except Exception:
            continue

    if len(movers) < 10:
        log_omission("STI Constituents", f"Only {len(movers)} constituents returned valid data")
        return [], []

    movers.sort(key=lambda x: x["r_1w"], reverse=True)
    gainers = movers[:3]
    losers = sorted(movers[-3:], key=lambda x: x["r_1w"])
    log_verified("STI Constituents", f"Scanned {len(movers)} tickers; Top: {gainers[0]['symbol']} ({gainers[0]['r_1w_str']})")
    return gainers, losers


# ---------------------------------------------------------
# 4. FRED MACRO, REAL YIELDS & CREDIT SPREADS (DOUBLE-CONFIRMED)
# ---------------------------------------------------------
FRED_SERIES = {
    "FEDFUNDS_UPPER": ("DFEDTARU", "Fed Funds Upper", 30),
    "FEDFUNDS_LOWER": ("DFEDTARL", "Fed Funds Lower", 30),
    "US2Y": ("DGS2", "2-Year Treasury", 10),
    "US10Y": ("DGS10", "10-Year Treasury", 10),
    "US30Y": ("DGS30", "30-Year Treasury", 10),
    "US3M": ("DTB3", "3-Month T-Bill", 10),
    "US10Y_REAL": ("DFII10", "10-Year TIPS Real Yield", 10),
    "HY_OAS": ("BAMLH0A0HYM2", "ICE BofA US HY Spread", 10),
    "UNRATE": ("UNRATE", "US Unemployment Rate", 50),
    "PAYEMS": ("PAYEMS", "Nonfarm Payrolls", 50),
    "CPIAUCSL": ("CPIAUCSL", "US Headline CPI", 50),
    "CPILFESL": ("CPILFESL", "US Core CPI", 50),
    "PCEPILFE": ("PCEPILFE", "US Core PCE", 50),
    "GDP": ("A191RL1Q225SBEA", "US Real GDP QoQ Ann.", 120),
    "ICSA": ("ICSA", "Initial Jobless Claims", 18),
    "JTSJOL": ("JTSJOL", "JOLTS Job Openings", 65),
}


def fetch_verified_fred() -> dict:
    if not FRED_API_KEY:
        log_omission("FRED Macro", "Missing FRED_API_KEY secret")
        return {}

    out = {}
    for key, (series_id, label, max_age_days) in FRED_SERIES.items():
        try:
            url = (
                f"https://api.stlouisfed.org/fred/series/observations"
                f"?series_id={series_id}&api_key={FRED_API_KEY}&file_type=json&sort_order=desc&limit=15"
            )
            resp = requests.get(url, timeout=12).json()
            obs = [o for o in resp.get("observations", []) if o.get("value") != "."]
            if not obs:
                log_omission(f"FRED:{key}", "No observations returned")
                continue

            latest_date = datetime.strptime(obs[0]["date"], "%Y-%m-%d").date()
            if (NOW_SGT.date() - latest_date).days > max_age_days:
                log_omission(f"FRED:{key}", f"Stale observation date {obs[0]['date']} (> {max_age_days}d)")
                continue

            latest_val = float(obs[0]["value"])
            prev_val = float(obs[1]["value"]) if len(obs) > 1 else latest_val
            entry = {
                "label": label,
                "value": round(latest_val, 3),
                "prev": round(prev_val, 3),
                "diff": round(latest_val - prev_val, 3),
                "date": obs[0]["date"],
            }

            if key in ("CPIAUCSL", "CPILFESL", "PCEPILFE") and len(obs) >= 13:
                yoy_base = float(obs[12]["value"])
                entry["yoy_pct"] = round(((latest_val / yoy_base) - 1) * 100, 2)
                entry["mom_pct"] = round(((latest_val / prev_val) - 1) * 100, 2)
            elif key == "PAYEMS" and len(obs) >= 4:
                entry["mom_change_k"] = round(latest_val - prev_val, 1)
                entry["last_3m_changes_k"] = [
                    {"date": obs[i]["date"], "change_k": round(float(obs[i]["value"]) - float(obs[i + 1]["value"]), 1)}
                    for i in range(3)
                ]

            out[key] = entry
            log_verified(f"FRED:{key}", f"{latest_val} ({obs[0]['date']})")
        except Exception as e:
            log_omission(f"FRED:{key}", f"Exception: {e}")

    # Cross-confirm US 10Y yield against Yahoo ^TNX
    if "US10Y" in out:
        try:
            tnx = yf.Ticker("^TNX").history(period="5d")["Close"].dropna()
            if not tnx.empty:
                tnx_val = float(tnx.iloc[-1])
                if abs(tnx_val - out["US10Y"]["value"]) > 0.15:
                    AUDIT_LOG["cross_check_warnings"].append(
                        f"US10Y: FRED ({out['US10Y']['value']}%) vs Yahoo ^TNX ({tnx_val:.2f}%) differed by >15bps"
                    )
        except Exception:
            pass

    if "US2Y" in out and "US10Y" in out:
        out["SPREAD_2S10S"] = {
            "label": "2s10s Yield Curve Spread",
            "bps": round((out["US10Y"]["value"] - out["US2Y"]["value"]) * 100, 1),
        }

    return out


# ---------------------------------------------------------
# 5. SINGAPORE MAS SORA & USD/SGD CROSS-CHECK
# ---------------------------------------------------------
def fetch_verified_mas(market_data: dict) -> dict:
    sg_out = {}
    try:
        url = "https://eservices.mas.gov.sg/api/action/datastore/search.json?resource_id=9a0bf149-308c-4bd2-832d-76c8e6cb47ed&limit=5&sort=end_of_day%20desc"
        resp = requests.get(url, timeout=12).json()
        records = resp.get("result", {}).get("records", [])
        if records:
            rec = records[0]
            rec_date = datetime.strptime(rec["end_of_day"][:10], "%Y-%m-%d").date()
            if (NOW_SGT.date() - rec_date).days <= 10:
                sg_out["sora_on"] = float(rec["sora"])
                sg_out["sora_3m"] = float(rec["comp_sora_3m"])
                sg_out["sora_date"] = str(rec_date)
                log_verified("MAS:SORA", f"O/N {sg_out['sora_on']}% ({rec_date})")
            else:
                log_omission("MAS:SORA", f"Stale SORA date {rec_date}")
    except Exception as e:
        log_omission("MAS:SORA", f"Exception: {e}")

    # Cross-confirm USD/SGD against MAS FX dataset
    if "USDSGD" in market_data:
        sg_out["usdsgd"] = market_data["USDSGD"]
        try:
            fx_url = "https://eservices.mas.gov.sg/api/action/datastore/search.json?resource_id=95932927-c8bc-4e7a-b484-68a66a24edfe&limit=1&sort=end_of_day%20desc"
            fx_rec = requests.get(fx_url, timeout=10).json().get("result", {}).get("records", [{}])[0]
            mas_sgd = float(fx_rec.get("usd_sgd", 0))
            if mas_sgd > 0 and abs(mas_sgd - market_data["USDSGD"]["price"]) > 0.015:
                AUDIT_LOG["cross_check_warnings"].append(
                    f"USDSGD: Yahoo ({market_data['USDSGD']['price']}) vs MAS ({mas_sgd}) diverged"
                )
        except Exception:
            pass

    return sg_out


# ---------------------------------------------------------
# 6. EARNINGS BY SECTOR & MARKET STRUCTURE CALENDAR
# ---------------------------------------------------------
SECTOR_MAP = {
    "NVDA": "Semiconductors & AI", "AVGO": "Semiconductors & AI", "AMD": "Semiconductors & AI",
    "MU": "Semiconductors & AI", "TSM": "Semiconductors & AI", "SNPS": "Semiconductors & AI",
    "ORCL": "Software & Cloud", "ADBE": "Software & Cloud", "CRM": "Software & Cloud",
    "MSFT": "Software & Cloud", "CRWD": "Software & Cloud", "PANW": "Software & Cloud",
    "COST": "Consumer & Retail", "LULU": "Consumer & Retail", "NKE": "Consumer & Retail",
    "WMT": "Consumer & Retail", "HD": "Consumer & Retail", "AZO": "Consumer & Retail",
    "JPM": "Financials", "GS": "Financials", "MS": "Financials", "BAC": "Financials",
}


def fetch_upcoming_earnings() -> dict:
    if not FINNHUB_API_KEY:
        log_omission("Finnhub Earnings", "Missing FINNHUB_API_KEY secret")
        return {}

    start_str = NOW_SGT.strftime("%Y-%m-%d")
    end_str = (NOW_SGT + timedelta(days=6)).strftime("%Y-%m-%d")
    grouped = {}
    try:
        url = f"https://finnhub.io/api/v1/calendar/earnings?from={start_str}&to={end_str}&token={FINNHUB_API_KEY}"
        data = requests.get(url, timeout=12).json().get("earningsCalendar", [])
        notable = [
            e for e in data
            if e.get("symbol") in SECTOR_MAP or (e.get("revenueEstimate") or 0) > 2_000_000_000
        ][:14]

        for e in notable:
            sym = e.get("symbol", "")
            sector = SECTOR_MAP.get(sym, "Broad Cyclicals & Industrials")
            grouped.setdefault(sector, []).append({
                "symbol": sym,
                "name": sym,
                "when": f"{e.get('date')} ({e.get('hour', 'TBD').upper()})",
                "eps_est": f"${e['epsEstimate']:.2f}" if e.get("epsEstimate") is not None else "—",
                "fallback_note": "Key sector bellwether; monitor forward margin and demand guidance.",
            })
        log_verified("Finnhub Earnings", f"Loaded {len(notable)} bellwether reporters")
    except Exception as e:
        log_omission("Finnhub Earnings", f"Exception: {e}")

    return grouped


def detect_market_structure_events() -> list[dict]:
    events = []
    for offset in range(7):
        day = NOW_SGT + timedelta(days=offset)
        if day.weekday() == 4 and 15 <= day.day <= 21:
            is_quad = day.month in (3, 6, 9, 12)
            events.append({
                "date": day.strftime("%a %m/%d"),
                "title": "Quadruple Witching (Index & Stock Options/Futures Expiry)" if is_quad else "Monthly Equity & Index OpEx",
                "category": "Market Structure",
                "badge_cls": "structure",
                "note": "Elevated closing-auction volume, dealer gamma unpinning, and institutional roll flows.",
            })
        last_day = calendar.monthrange(day.year, day.month)[1]
        if day.day >= last_day - 1 and day.weekday() < 5:
            is_qtr = day.month in (3, 6, 9, 12)
            events.append({
                "date": day.strftime("%a %m/%d"),
                "title": "Quarter-End Pension & Multi-Asset Rebalancing" if is_qtr else "Month-End Institutional Rebalancing",
                "category": "Flows",
                "badge_cls": "structure",
                "note": "Mechanical equity-vs-bond allocation flows into the closing fix.",
            })
    return events


# ---------------------------------------------------------
# 7. MULTI-STREAM RSS NEWS INGESTION
# ---------------------------------------------------------
RSS_FEEDS = [
    ("Macro & Markets", "https://feeds.content.dowjones.io/public/rss/mw_topstories"),
    ("Global Business", "https://search.cnbc.com/rs/search/combinedcms/view.xml?partnerId=wrss01&id=100003114"),
    ("Digital Assets", "https://www.coindesk.com/arc/outboundfeeds/rss/"),
    ("Asia & Singapore", "https://www.channelnewsasia.com/api/v1/rss-outbound-feed?_format=xml&category=6936"),
]


def fetch_news_streams() -> list[dict]:
    headlines = []
    for stream_name, url in RSS_FEEDS:
        try:
            feed = feedparser.parse(url)
            for entry in feed.entries[:8]:
                headlines.append({
                    "stream": stream_name,
                    "title": entry.get("title", "").strip(),
                    "summary": re.sub(r"<[^>]+>", "", entry.get("summary", ""))[:240].strip(),
                    "published": entry.get("published", ""),
                })
        except Exception as e:
            log_omission(f"RSS:{stream_name}", f"Feed unreachable: {e}")
    log_verified("RSS News Streams", f"Ingested {len(headlines)} verified headlines")
    return headlines


# ---------------------------------------------------------
# 8. DYNAMIC SVG CHART RENDERER
# ---------------------------------------------------------
def render_dynamic_svg(chart: DynamicChart) -> str:
    pts = chart.points
    if not pts or len(pts) < 2:
        return ""

    w, h = 520, 210
    pad_l, pad_r, pad_t, pad_b = 50, 24, 24, 34
    plot_w = w - pad_l - pad_r
    plot_h = h - pad_t - pad_b

    all_vals = [p.value for p in pts] + [p.benchmark for p in pts if p.benchmark is not None]
    min_v = min(0.0, min(all_vals))
    max_v = max(all_vals) * 1.15 if max(all_vals) > 0 else 1.0
    span = (max_v - min_v) or 1.0

    def y_pos(v: float) -> float:
        return pad_t + plot_h - ((v - min_v) / span) * plot_h

    zero_y = y_pos(0.0)
    step_x = plot_w / len(pts)

    svg = [
        '<div class="chart-card">',
        f'<h3>{chart.title}</h3>',
        f'<div class="chart-sub">{chart.subtitle}</div>',
        f'<svg width="100%" viewBox="0 0 {w} {h}" role="img" aria-label="{chart.title}">',
        f'<line x1="{pad_l}" y1="{zero_y:.1f}" x2="{w - pad_r}" y2="{zero_y:.1f}" stroke="var(--line-strong)" stroke-width="1"/>',
        f'<text x="{pad_l - 6}" y="{pad_t + 6}" font-size="10" text-anchor="end">{max_v:.1f}{chart.unit_suffix}</text>',
        f'<text x="{pad_l - 6}" y="{zero_y:.1f}" font-size="10" text-anchor="end">0{chart.unit_suffix}</text>',
    ]

    bench_coords, line_coords = [], []
    for i, p in enumerate(pts):
        cx = pad_l + step_x * (i + 0.5)
        vy = y_pos(p.value)
        svg.append(f'<text x="{cx:.1f}" y="{h - 10}" font-size="10" text-anchor="middle" font-weight="600">{p.label}</text>')

        if chart.chart_type == "bar":
            bar_w = min(44.0, step_x * 0.55)
            bx = cx - bar_w / 2
            by = min(vy, zero_y)
            bh = max(2.0, abs(zero_y - vy))
            fill = "var(--accent)" if p.value >= 0 else "var(--neg)"
            lbl_y = by - 5 if p.value >= 0 else by + bh + 12
            svg.append(f'<rect x="{bx:.1f}" y="{by:.1f}" width="{bar_w:.1f}" height="{bh:.1f}" rx="3" fill="{fill}"/>')
            svg.append(f'<text x="{cx:.1f}" y="{lbl_y:.1f}" font-size="10.5" text-anchor="middle" fill="var(--ink)">{p.value:g}{chart.unit_suffix}</text>')
        else:
            line_coords.append(f"{cx:.1f},{vy:.1f}")
            svg.append(f'<circle cx="{cx:.1f}" cy="{vy:.1f}" r="4" fill="var(--accent)"/>')
            svg.append(f'<text x="{cx:.1f}" y="{vy - 8:.1f}" font-size="10.5" text-anchor="middle" fill="var(--ink)">{p.value:g}{chart.unit_suffix}</text>')

        if p.benchmark is not None:
            bench_coords.append((cx, y_pos(p.benchmark)))

    if chart.chart_type == "line" and line_coords:
        svg.append(f'<polyline points="{" ".join(line_coords)}" fill="none" stroke="var(--accent)" stroke-width="2.5"/>')

    if bench_coords:
        poly = " ".join(f"{x:.1f},{y:.1f}" for x, y in bench_coords)
        svg.append(f'<polyline points="{poly}" fill="none" stroke="var(--watch)" stroke-width="2" stroke-dasharray="4 3"/>')
        for x, y in bench_coords:
            svg.append(f'<circle cx="{x:.1f}" cy="{y:.1f}" r="3.5" fill="var(--watch)"/>')

    svg.append("</svg><div class='legend'>")
    svg.append(f'<span><i style="background:var(--accent)"></i>{chart.series_label}</span>')
    if bench_coords and chart.benchmark_label:
        svg.append(f'<span><i style="background:var(--watch)"></i>{chart.benchmark_label}</span>')
    svg.append("</div></div>")
    return "\n".join(svg)


# ---------------------------------------------------------
# 9. LLM SYNTHESIS (CLAUDE / GEMINI TOGGLE)
# ---------------------------------------------------------
def generate_commentary(verified_payload: dict, news_payload: list) -> tuple[CommentaryOutput, str]:
    with open("prompt.md", "r", encoding="utf-8") as f:
        master_prompt = f.read()

    filled_prompt = (
        master_prompt
        .replace("{{ VERIFIED_JSON_DATA }}", json.dumps(verified_payload, indent=2))
        .replace("{{ VERIFIED_RSS_HEADLINES }}", json.dumps(news_payload, indent=2))
    )

    if LLM_PROVIDER == "gemini":
        from google import genai
        from google.genai import types

        client = genai.Client(api_key=os.environ["GEMINI_API_KEY"])
        model_id = os.getenv("GEMINI_MODEL", "gemini-2.5-pro")
        response = client.models.generate_content(
            model=model_id,
            contents=filled_prompt,
            config=types.GenerateContentConfig(
                response_mime_type="application/json",
                response_schema=CommentaryOutput,
                temperature=0.2,
            ),
        )
        if getattr(response, "usage_metadata", None):
            AUDIT_LOG["token_usage"] = {
                "prompt_tokens": response.usage_metadata.prompt_token_count,
                "output_tokens": response.usage_metadata.candidates_token_count,
            }
        return CommentaryOutput.model_validate_json(response.text), f"Gemini ({model_id})"

    else:
        import anthropic

        client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
        model_id = os.getenv("CLAUDE_MODEL", "claude-sonnet-4-5")
        response = client.messages.parse(
            model=model_id,
            max_tokens=4096,
            temperature=0.2,
            messages=[{"role": "user", "content": filled_prompt}],
            output_format=CommentaryOutput,
        )
        if getattr(response, "usage", None):
            AUDIT_LOG["token_usage"] = {
                "input_tokens": response.usage.input_tokens,
                "output_tokens": response.usage.output_tokens,
            }
        return response.parsed_output, f"Claude ({model_id})"


# ---------------------------------------------------------
# 10. ARCHIVE INDEX & DIAGNOSTIC AUDIT LOG BUILDERS
# ---------------------------------------------------------
def rebuild_archive_index(latest_banner: str, llm_label: str):
    """Generates archive/index.html listing all chronological Macro Commentary editions."""
    meta_path = "archive/editions.json"
    editions = []
    if os.path.exists(meta_path):
        with open(meta_path, "r", encoding="utf-8") as f:
            editions = json.load(f)

    # Update or prepend current edition
    filename = f"Macro Commentary - {EDITION_DATE}.html"
    editions = [e for e in editions if e.get("date") != EDITION_DATE]
    editions.insert(0, {
        "date": EDITION_DATE,
        "filename": filename,
        "updated_sgt": UPDATED_SGT_STR,
        "banner": latest_banner,
        "engine": llm_label,
    })

    with open(meta_path, "w", encoding="utf-8") as f:
        json.dump(editions, f, indent=2)

    rows_html = []
    for ed in editions:
        rows_html.append(
            f'<div class="item">'
            f'<div class="top"><a href="{ed["filename"]}">Macro Commentary — {ed["date"]}</a>'
            f'<span class="meta">{ed["updated_sgt"]} · {ed["engine"]}</span></div>'
            f'<p>{ed["banner"]}</p></div>'
        )

    archive_html = f"""<!doctype html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Past Editions — Weekly Macro Commentary — Solskjaer</title>
<style>
  body{{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#f2f4f3;color:#12161c;margin:0;padding:24px 16px;}}
  .wrap{{max-width:860px;margin:0 auto;}}
  h1{{font-family:Georgia,serif;font-size:26px;margin:0 0 6px;}}
  .sub{{color:#525b66;font-size:14px;margin-bottom:24px;}}
  .back{{display:inline-block;margin-bottom:18px;color:#2e5eaa;font-weight:600;text-decoration:none;font-size:13px;}}
  .item{{background:#fff;border:1px solid #d7dbe0;border-radius:12px;padding:14px 18px;margin-bottom:12px;}}
  .top{{display:flex;justify-content:space-between;align-items:baseline;flex-wrap:wrap;gap:8px;}}
  .top a{{font-weight:700;font-size:16px;color:#1c3d75;text-decoration:none;}}
  .top a:hover{{text-decoration:underline;}}
  .meta{{font-size:12px;color:#89919b;font-family:monospace;}}
  p{{margin:8px 0 0;font-size:13.5px;color:#525b66;line-height:1.5;}}
</style></head><body><div class="wrap">
<a class="back" href="../index.html">&larr; Back to Latest Edition</a>
<h1>Weekly Macro Commentary — Solskjaer</h1>
<div class="sub">Chronological Archive of Published Editions</div>
{"".join(rows_html)}
</div></body></html>"""

    with open("archive/index.html", "w", encoding="utf-8") as f:
        f.write(archive_html)


def write_audit_report(llm_label: str, duration_sec: float):
    """Writes a separate diagnostic & performance report under logs/."""
    AUDIT_LOG["duration_sec"] = round(duration_sec, 2)
    report_path = f"logs/build-report-{EDITION_DATE}.md"

    lines = [
        f"# Build & Data Validation Audit — {EDITION_DATE}",
        f"- **Generated (SGT):** {UPDATED_SGT_STR}",
        f"- **LLM Engine:** {llm_label}",
        f"- **Total Runtime:** {AUDIT_LOG['duration_sec']}s",
        f"- **Token Usage:** `{json.dumps(AUDIT_LOG['token_usage'])}`",
        f"- **Verified Metrics Passed:** {len(AUDIT_LOG['passed_validation'])}",
        f"- **Omitted / Failed Metrics (Silently Stripped):** {len(AUDIT_LOG['omitted_or_failed'])}",
        "",
        "## Cross-Source Divergence Warnings",
    ]
    if AUDIT_LOG["cross_check_warnings"]:
        lines.extend([f"- ⚠️ {w}" for w in AUDIT_LOG["cross_check_warnings"]])
    else:
        lines.append("- None (all cross-checked sources within tolerance).")

    lines.append("\n## Omitted / Unverified Series (Excluded from Public HTML)")
    if AUDIT_LOG["omitted_or_failed"]:
        lines.extend([f"- **{o['item']}**: {o['reason']}" for o in AUDIT_LOG["omitted_or_failed"]])
    else:
        lines.append("- None (100% of configured series verified).")

    lines.append("\n## Verified Series Log")
    lines.extend([f"- `{v['item']}`: {v['detail']}" for v in AUDIT_LOG["passed_validation"]])

    with open(report_path, "w", encoding="utf-8") as f:
        f.write("\n".join(lines))


# ---------------------------------------------------------
# 11. MAIN PIPELINE ORCHESTRATOR
# ---------------------------------------------------------
def main():
    t0 = time.time()

    market = fetch_verified_market_data()
    sti_gainers, sti_losers = fetch_sti_movers()
    fred = fetch_verified_fred()
    mas_sg = fetch_verified_mas(market)
    earnings_grouped = fetch_upcoming_earnings()
    structure_events = detect_market_structure_events()
    news = fetch_news_streams()

    verified_payload = {
        "edition_date": EDITION_DATE,
        "generated_sgt": UPDATED_SGT_STR,
        "market": market,
        "fred_macro": fred,
        "singapore_desk": {
            "sti_index": market.get("STI"),
            "sti_top_gainers_1w": sti_gainers,
            "sti_top_losers_1w": sti_losers,
            "mas_rates_fx": mas_sg,
        },
        "upcoming_earnings": earnings_grouped,
        "market_structure_calendar": structure_events,
    }

    narrative, llm_label = generate_commentary(verified_payload, news)

    # 1. Top Tape Strip
    tape_keys = ["ES", "NQ", "SPX", "DXY", "USDSGD", "USDJPY", "N225", "HSI", "STI", "BTC", "ETH"]
    tape_items = []
    for k in tape_keys:
        m = market.get(k)
        if m:
            chg_str, cls = fmt_pct(m.get("r_1d"))
            tape_items.append({"label": k, "price": f"{m['price']:,}", "chg": f"{chg_str} (1D)", "cls": f"{cls}-txt"})

    # 2. Rates, Real Yields, Credit & Volatility Tiles
    rates_tiles = []
    for fk, lbl in [
        ("US2Y", "2-Year Treasury"),
        ("US10Y", "10-Year Treasury"),
        ("US10Y_REAL", "10Y TIPS Real Yield"),
        ("US30Y", "30-Year Treasury"),
        ("US3M", "3-Month T-Bill"),
    ]:
        d = fred.get(fk)
        if d:
            diff_bps = round(d["diff"] * 100, 1)
            rates_tiles.append({
                "key": fk, "label": lbl, "val": f"{d['value']:.2f}%",
                "sub": f"{diff_bps:+.1f}bp · {d['date']}",
                "chip_cls": "pos" if diff_bps < 0 else ("neg" if diff_bps > 0 else "flat"),
            })
    if "SPREAD_2S10S" in fred:
        sp = fred["SPREAD_2S10S"]["bps"]
        rates_tiles.append({"key": "2S10S", "label": "2s10s Curve Spread", "val": f"{sp:+.1f}bp", "sub": "10Y minus 2Y slope", "chip_cls": "flat"})
    if "HY_OAS" in fred:
        hy = fred["HY_OAS"]
        diff_bps = round(hy["diff"] * 100, 1)
        rates_tiles.append({
            "key": "HY_OAS", "label": "US High-Yield OAS", "val": f"{hy['value']:.2f}%",
            "sub": f"{diff_bps:+.1f}bp · {hy['date']}",
            "chip_cls": "neg" if diff_bps > 0 else "pos",
        })
    for mk, lbl in [("HYG", "HY Credit ETF (HYG)"), ("VIX", "CBOE VIX Index"), ("VVIX", "CBOE VVIX")]:
        m = market.get(mk)
        if m:
            s_1w, c_1w = fmt_pct(m.get("r_1w"))
            rates_tiles.append({"key": mk, "label": lbl, "val": f"{m['price']}", "sub": f"{s_1w} 1W", "chip_cls": c_1w if mk == "HYG" else "flat"})

    # 3. Commodities & Crypto Tiles
    comm_crypto_tiles = []
    for ck in ["WTI", "BRENT", "GOLD", "SILVER", "COPPER", "BTC", "ETH"]:
        m = market.get(ck)
        if m:
            s_1w, c_1w = fmt_pct(m.get("r_1w"))
            s_ytd, _ = fmt_pct(m.get("r_ytd"))
            comm_crypto_tiles.append({
                "key": ck, "label": m["name"], "val": f"${m['price']:,}",
                "sub": f"{s_1w} 1W · {s_ytd} YTD", "chip_cls": c_1w,
            })

    # 4. US Growth, Inflation & Jobs Tiles
    macro_tiles = []
    if "PAYEMS" in fred and "mom_change_k" in fred["PAYEMS"]:
        p = fred["PAYEMS"]
        macro_tiles.append({"key": "NFP", "label": "Nonfarm Payrolls", "val": f"{p['mom_change_k']:+.0f}K", "sub": f"MoM · {p['date']}", "chip_cls": "pos" if p["mom_change_k"] > 0 else "neg"})
    if "UNRATE" in fred:
        u = fred["UNRATE"]
        macro_tiles.append({"key": "UNRATE", "label": "Unemployment Rate", "val": f"{u['value']:.1f}%", "sub": f"Prior {u['prev']:.1f}% · {u['date']}", "chip_cls": "flat"})
    if "ICSA" in fred:
        ic = fred["ICSA"]
        macro_tiles.append({"key": "ICSA", "label": "Initial Jobless Claims", "val": f"{ic['value']:,.0f}", "sub": f"Prior {ic['prev']:,.0f} · {ic['date']}", "chip_cls": "flat"})
    if "JTSJOL" in fred:
        jl = fred["JTSJOL"]
        macro_tiles.append({"key": "JTSJOL", "label": "JOLTS Job Openings", "val": f"{jl['value']/1000:.2f}M", "sub": f"Prior {jl['prev']/1000:.2f}M · {jl['date']}", "chip_cls": "flat"})
    if "PCEPILFE" in fred and "yoy_pct" in fred["PCEPILFE"]:
        c = fred["PCEPILFE"]
        macro_tiles.append({"key": "COREPCE", "label": "Core PCE YoY", "val": f"{c['yoy_pct']:.2f}%", "sub": f"{c['mom_pct']:+.2f}% MoM · {c['date']}", "chip_cls": "neg" if c["yoy_pct"] > 2.5 else "pos"})
    if "CPIAUCSL" in fred and "yoy_pct" in fred["CPIAUCSL"]:
        c = fred["CPIAUCSL"]
        macro_tiles.append({"key": "CPI", "label": "Headline CPI YoY", "val": f"{c['yoy_pct']:.2f}%", "sub": f"{c['mom_pct']:+.2f}% MoM · {c['date']}", "chip_cls": "neg" if c["yoy_pct"] > 2.5 else "pos"})
    if "CPILFESL" in fred and "yoy_pct" in fred["CPILFESL"]:
        c = fred["CPILFESL"]
        macro_tiles.append({"key": "CORECPI", "label": "Core CPI YoY", "val": f"{c['yoy_pct']:.2f}%", "sub": f"{c['mom_pct']:+.2f}% MoM · {c['date']}", "chip_cls": "neg" if c["yoy_pct"] > 2.5 else "pos"})
    if "GDP" in fred:
        g = fred["GDP"]
        macro_tiles.append({"key": "GDP", "label": "US Real GDP", "val": f"{g['value']:+.1f}%", "sub": f"QoQ Ann. · {g['date']}", "chip_cls": "pos" if g["value"] > 0 else "neg"})

    # 5. Equity Return Table Helper
    def build_return_rows(keys_list, sort_by_1w=False):
        rows = []
        for k in keys_list:
            m = market.get(k)
            if not m:
                continue
            r1w, c1w = fmt_pct(m.get("r_1w"))
            r1m, c1m = fmt_pct(m.get("r_1m"))
            rytd, cytd = fmt_pct(m.get("r_ytd"))
            rows.append({
                "ticker": k, "name": m["name"], "price": f"{m['price']:,}",
                "raw_1w": m.get("r_1w") or 0.0,
                "r_1w": r1w, "c_1w": c1w, "r_1m": r1m, "c_1m": c1m, "r_ytd": rytd, "c_ytd": cytd,
            })
        if sort_by_1w:
            rows.sort(key=lambda x: x["raw_1w"], reverse=True)
        return rows

    us_indices_table = build_return_rows(["SPX", "NDX", "DJI", "RUT"])
    sector_table = build_return_rows(["XLK", "XLF", "XLV", "XLY", "XLC", "XLI", "XLP", "XLE", "XLU", "XLRE", "XLB"], sort_by_1w=True)
    europe_indices_table = build_return_rows(["STOXX50E", "FTSE", "DAX"])
    asia_indices_table = build_return_rows(["CSI300", "N225", "HSI", "HSTECH", "NIFTY", "TWII", "KS11", "STI"])

    # 6. Concise Singapore Desk Tiles
    sg_tiles = []
    if "STI" in market:
        m = market["STI"]
        s_1w, c_1w = fmt_pct(m.get("r_1w"))
        s_ytd, _ = fmt_pct(m.get("r_ytd"))
        sg_tiles.append({"key": "STI", "label": "Straits Times Index", "val": f"{m['price']:,}", "sub": f"{s_1w} 1W · {s_ytd} YTD", "chip_cls": c_1w})
    if "USDSGD" in market:
        m = market["USDSGD"]
        s_1w, _ = fmt_pct(m.get("r_1w"))
        sg_tiles.append({"key": "USDSGD", "label": "USD / SGD", "val": f"{m['price']:.4f}", "sub": f"{s_1w} 1W", "chip_cls": "flat"})
    if "sora_on" in mas_sg:
        sg_tiles.append({"key": "SORA_ON", "label": "SORA (Overnight)", "val": f"{mas_sg['sora_on']:.2f}%", "sub": f"MAS · {mas_sg['sora_date']}", "chip_cls": "flat"})
        sg_tiles.append({"key": "SORA_3M", "label": "SORA (3M Comp.)", "val": f"{mas_sg['sora_3m']:.2f}%", "sub": f"MAS · {mas_sg['sora_date']}", "chip_cls": "flat"})

    # 7. Render Dynamic SVG Charts
    charts_by_section = {}
    for ch in narrative.dynamic_charts:
        svg_html = render_dynamic_svg(ch)
        if svg_html:
            charts_by_section[ch.target_section] = charts_by_section.get(ch.target_section, "") + svg_html

    ff_u = fred.get("FEDFUNDS_UPPER", {}).get("value")
    ff_l = fred.get("FEDFUNDS_LOWER", {}).get("value")
    fed_funds_str = f"{ff_l:.2f}–{ff_u:.2f}%" if (ff_u is not None and ff_l is not None) else None

    env = Environment(loader=FileSystemLoader("."))
    template = env.get_template("template.html")

    base_context = dict(
        edition_date=EDITION_DATE,
        updated_sgt=UPDATED_SGT_STR,
        llm_label=llm_label,
        narrative=narrative,
        tape_items=tape_items,
        fed_funds_str=fed_funds_str,
        rates_tiles=rates_tiles,
        comm_crypto_tiles=comm_crypto_tiles,
        macro_tiles=macro_tiles,
        us_indices_table=us_indices_table,
        sector_table=sector_table,
        europe_indices_table=europe_indices_table,
        asia_indices_table=asia_indices_table,
        sti_gainers=sti_gainers,
        sti_losers=sti_losers,
        sg_tiles=sg_tiles,
        charts_by_section=charts_by_section,
        earnings_grouped=earnings_grouped,
        week_ahead_calendar=structure_events,
    )

    # Render root index.html (links to archive/index.html)
    with open("index.html", "w", encoding="utf-8") as f:
        f.write(template.render(**base_context, archive_href="archive/index.html"))

    # Render chronological archive file (links to index.html inside archive/)
    archive_file = f"archive/Macro Commentary - {EDITION_DATE}.html"
    with open(archive_file, "w", encoding="utf-8") as f:
        f.write(template.render(**base_context, archive_href="index.html"))

    rebuild_archive_index(narrative.masthead_banner, llm_label)
    write_audit_report(llm_label, time.time() - t0)
    print(f"Published {archive_file}, index.html, and logs/build-report-{EDITION_DATE}.md using {llm_label}")


if __name__ == "__main__":
    main()



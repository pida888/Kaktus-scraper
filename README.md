# Kaktus Data Scraper

![Python](https://img.shields.io/badge/Python-3.11+-e89b8f?style=flat-square&labelColor=130c0b) ![Playwright](https://img.shields.io/badge/Playwright-Chromium-e89b8f?style=flat-square&labelColor=130c0b) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Cron-e89b8f?style=flat-square&labelColor=130c0b)

Playwright skript pro stahování zbývajících dat a kreditu ze samoobsluhy `mujkaktus.cz`. Běží jednou denně ve 03:00 přes GitHub Actions a naměřené hodnoty posílá přes webhook do MacroDroidu pro zobrazení v KLWP.

## Jak to funguje

- Přihlásí se do samoobsluhy přes headless Chromium (řeší SSO přesměrování i cookies lištu).
- Vytáhne zbývající data (MB/GB) a rozdělí kredit na celkový, bonusový a reálný.
- Výsledek odešle jako URL parametry na webhook MacroDroidu.
- Noční scraping slouží jen jako referenční bod – přes den MacroDroid měří lokální spotřebu a KLWP ji odečítá, aby se zbytečně nestahoval web operátora.

**Příklad vzorce v KLWP:**

```text
$if(gv(kredit), "Bonus: " + br(tasker, bonus) + " Kč", "Zbývá: " + mu(round, (br(tasker, data_MB) - br(tasker, data)) / 1024, 2) + " GB")$
```

## Konfigurace

V repozitáři (**Settings → Secrets and variables → Actions**) nastav:

| Secret | Popis |
| :--- | :--- |
| `KAKTUS_USER` | Přihlašovací e-mail na `mujkaktus.cz` |
| `KAKTUS_PASS` | Heslo do samoobsluhy |
| `MACRODROID_WEBHOOK` | URL adresa webhook spouštěče v MacroDroidu |

**Parametry posílané na webhook:** `data`, `celkem_data`, `kredit`, `bonus`, `real`

## Lokální spuštění

```bash
git clone https://github.com/pida888/Kaktus-scraper.git
cd Kaktus-scraper
pip install -r requirements.txt
playwright install chromium
```

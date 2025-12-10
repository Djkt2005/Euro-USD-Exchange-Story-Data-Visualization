## Euro–US Dollar Exchange Rate Story

Story-driven visualization of EUR→USD from 1999–2021. The notebook loads ECB data, cleans it, applies rolling averages, and annotates major macro events.

### Quickstart
```bash
git clone <your-repo-url>
cd "D:\exchange rate"   # or your clone path
python -m pip install -r requirements.txt
```

### Run the notebook (headless)
```bash
python -m nbconvert --to notebook --execute eur_usd_story.ipynb \
  --output eur_usd_story.executed.ipynb \
  --ExecutePreprocessor.timeout=600
```
Output with executed cells lands in `eur_usd_story.executed.ipynb`.

### Run interactively
```bash
jupyter notebook eur_usd_story.ipynb
# or
jupyter lab eur_usd_story.ipynb
```

### SSL / network note
The ECB CSV is fetched over HTTPS. On networks with TLS interception you may see `CERTIFICATE_VERIFY_FAILED`. Options:
- Import your org’s root CA, or
- Temporarily bypass verification: `set PYTHONHTTPSVERIFY=0` (PowerShell: `$env:PYTHONHTTPSVERIFY=0`) before running nbconvert.

### Files
- `eur_usd_story.ipynb` — main notebook with download + plotting logic.
- `eur_usd_story.executed.ipynb` — generated after a successful headless run.
- `requirements.txt` — pinned minimal dependencies (pandas, matplotlib, seaborn, nbconvert, jupyter).


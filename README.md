# 🌾 AgroOptim – ERP AGRICOL (Versiune Unificată Completă)

Platformă ERP unificată care combină într-o **singură aplicație și o singură bază de date**:
1. **Toate cele 8 module originale AgroOptim** (*Panou de control*, *Tehnologie și inputuri*, *Calcule economice*, *Prag de rentabilitate*, *Culturi*, *Optimizare*, *Marketing și vânzări*, *Regresii*) — păstrate 100% intacte.
2. **Noul modul integrat `Policriză & Piață Live`:**
   - **Port Constanța (BRM) & Burse:** cotații săptămânale oficiale (*FOB Constanța*, *Est*, *Vest*, *Sud*), curs EUR/RON live, burse externe, Petrol Brent, Gaze Naturale și buton de **sincronizare cu 1 click în tot ERP-ul** (actualizează automat prețurile culturilor și cursul EUR/RON în toate calculele, pragurile de rentabilitate și regresiile).
   - **Rețeaua Policrizei (6 Piloni):** hartă interactivă SVG de contagiune (*Geopolitică & Marea Neagră*, *Energie & Inputuri*, *Macro & Valutar*, *Climă & Recolte*, *Logistică & Port Constanța*, *Politici UE & Comerț* → *FOB Constanța* → *Marja Netă Fermă*).
   - **Matricea de Corelații (Pearson r):** heatmap și top perechi corelate pe ultimele ~120 ședințe bursiere.
   - **Scenarii Compuse (A × B × C):** conectat direct la producția, cheltuielile reale cu motorina & îngrășămintele și subvențiile din panoul AgroOptim pentru toate cele 8 culturi.
   - **Știri Naționale & Internaționale + Analist AI (Google Gemini API):** radar dual filtrabil, traducere automată în română și chatbot contextual.

## Publicare gratuită pe GitHub Pages + Actualizare zilnică automată
1. Încarcă `index.html`, `market_data.json`, `update_data.py` și `README.md` într-un repository public GitHub.
2. Activează **Settings → Pages → Branch: `main` → Save**.
3. Creează `.github/workflows/update-market-data.yml` cu conținutul din `update-market-data.yml` și rulează workflow-ul din **Actions**.

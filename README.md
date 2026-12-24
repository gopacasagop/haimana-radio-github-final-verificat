# Haimana Radio • Varianta Finală GitHub (Android `.aab` + `.apk` Test)

## Ce conține arhiva (verificat)
- `www/index.html` — aplicația finală curată (`v8.8`), cu adresa `radiohaimana@gmail.com`, **0 linkuri `http://`** (HTTPS strict), fără parole/date despre useri, EQ pe 10 benzi conectat și la Radio Live.
- `www/privacy.html` — politica de confidențialitate actualizată cu `radiohaimana@gmail.com` (de urcat și public pe site, ex. `https://haimanaradio.go.ro/privacy.html`).
- `capacitor.config.json` — configurat HTTPS strict (`cleartext: false`, `allowMixedContent: false`, `webContentsDebuggingEnabled: false`).
- `android-icons/` — toate dimensiunile standard Android (`mdpi` → `xxxhdpi`, legacy, round și adaptive foreground).
- `.github/workflows/build-release-aab.yml` — compilează automat pentru **Android 16 (API 36)** și generează **2 pachete**:
  1. **`Haimana-Radio-APK-Test`** — fișier `.apk` de instalat direct pe telefonul tău ca să testezi aplicația înainte de publicare.
  2. **`Haimana-Radio-AAB`** — fișier `.aab` semnat pentru Google Play Console (dacă ai configurat cele 4 secrete Keystore).
- `.gitignore` — protejează împotriva urcării accidentale a cheilor (`*.jks`, `*.keystore`, `keystore_base64.txt`).

## Pași rapizi pe GitHub
1. Dezarhivează și încarcă **toate** fișierele într-un repository GitHub (inclusiv folderul `.github/`).
2. *(Opțional pentru test `.apk`, obligatoriu pentru `.aab` semnat)* În **Settings → Secrets and variables → Actions**, adaugă:
   - `KEYSTORE_BASE64`
   - `KEYSTORE_PASSWORD`
   - `KEY_ALIAS`
   - `KEY_PASSWORD`
3. Intră în tab-ul **Actions** → **Build Android Release AAB (Haimana Radio)** → **Run workflow**.
4. După ~2–3 minute, descarcă din **Artifacts**:
   - **`Haimana-Radio-APK-Test`** pentru testare directă pe telefon.
   - **`Haimana-Radio-AAB`** pentru încărcare în Google Play Console.

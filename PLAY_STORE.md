# Vydanie AnalyzerC8 na Google Play (účet VESPAL s. r. o.)

Balík: **sk.vespal.analyzerc8** · Kategória: **Nástroje (Tools)** · Zadarmo · Bez reklám · 18+

## 1. Podpisový kľúč a GitHub Secrets

Kľúč `analyzerc8-upload.jks` a hodnoty sú v súbore `AnalyzerC8-GitHub-secrets.txt` (nie je v repozitári, odlož si ho).
V *Settings → Secrets and variables → Actions* pridaj `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` (= `analyzerc8`)
a `KEY_PASSWORD`. Potom *Actions → Build APK → Run workflow*. V Releases sa objaví aj súbor `AnalyzerC8-N.aab`.

## 2. Vytvorenie aplikácie v Play Console

*Všetky aplikácie → Vytvoriť aplikáciu*
- Názov: **AnalyzerC8 – hlas a stres**
- Predvolený jazyk: slovenčina (sk-SK)
- Aplikácia / Zadarmo, potvrdiť vyhlásenia

## 3. Obsah aplikácie (App content) – formuláre

| Formulár | Odpoveď |
|---|---|
| Zásady ochrany súkromia | `https://github.com/sevcikjaroslav1-commits/AnalyzerC8/blob/main/PRIVACY.md` |
| Reklamy | Nie |
| Prístup k aplikácii | Všetky funkcie sú dostupné bez prihlásenia |
| Hodnotenie obsahu | Kategória *Všetky ostatné typy aplikácií*; na všetky otázky **Nie** |
| Cieľová skupina | **iba 18+**; nie je určená deťom |
| Bezpečnosť údajov | Zhromažďuje alebo zdieľa údaje? **Nie** (kamera a mikrofón sa spracúvajú iba v zariadení, apka nemá prístup na internet) |
| Zdravotné aplikácie (Health apps) | V časti *Health and fitness* zaškrtni **Activity and Fitness** (sem Google radí aj tep). **Nezaškrtávaj** *Medical device apps*. |
| Vládna / finančná aplikácia | Nie |
| Spravodajská aplikácia | Nie |

> Bezpečnosť údajov: podľa Google sa údaje spracované **iba v zariadení** a nikam neodoslané nepovažujú za „zhromaždené“.
> Preto je správna odpoveď *Nie*.

## 4. Záznam v obchode (Store listing)

**Názov (max. 30):** AnalyzerC8 – hlas a stres

**Krátky popis (SK, max. 80):**
Hlas, tvár a reč: 10 indikátorov stresu a váhania naživo aj z videa.

**Dlhý popis (SK):**
AnalyzerC8 ti ukáže, ako sa mení tvoj prejav pod tlakom. Sleduje hlas, tvár a reč a v reálnom čase farebne ukazuje,
kedy sa prejav odchyľuje od normálu: zelená je v pohode, oranžová mierna odchýlka a červená vysoká.

• 10 indikátorov naživo: orientačný odhad tepu, výška hlasu, chvenie hlasu, hlasitosť, tempo reči, pauzy a váhanie,
  žmurkanie, pohyb očí, napätie úst, pohyb hlavy
• Tep sa odhaduje prednou kamerou z nepatrných zmien farby pokožky; potrebuje dobré svetlo a pokojné sedenie
• Dva režimy: živá kamera alebo analýza nahratého videa z telefónu
• Automatická kalibrácia: prvých 12 sekúnd si apka zistí normálny prejav človeka
• Index odchýlky 0–100 a časová os reči
• Označovanie dôležitých úsekov počas merania
• Kompletné vyhodnotenie po skončení: graf v čase, mapa všetkých 10 indikátorov, najvýraznejšie momenty
• Uloženie vyhodnotenia do PDF a zdieľanie
• Všetko beží iba v telefóne: bez internetu, bez účtu, bez reklám, nič sa neukladá ani neodosiela

Vhodné na tréning prezentácií, pohovorov z tvojej strany, verejného vystupovania aj na zábavu s priateľmi.

Upozornenie: Aplikácia nie je zdravotnícka pomôcka a nediagnostikuje, nelieči, nevyliečí ani nepredchádza žiadnemu
ochoreniu. Tep je len orientačný odhad. Pri zdravotných otázkach sa obráť na lekára.

Dôležité: AnalyzerC8 nie je detektor lži. Meria odchýlky súvisiace so stresom alebo váhaním, neurčuje, či niekto hovorí
pravdu. Analyzuj iba seba alebo ľudí, ktorí s tým súhlasia.

**Short description (EN):**
Voice, face and speech: 10 live indicators of stress and hesitation.

**Full description (EN):**
AnalyzerC8 shows how your delivery changes under pressure. It tracks voice, face and speech and shows in real time,
in colour, when someone departs from their own baseline: green is relaxed, orange is a mild change, red is a strong one.

• 10 live indicators: approximate heart rate, pitch, voice tremor, loudness, speaking rate, pauses and hesitation,
  blinking, eye movement, mouth tension, head movement
• Heart rate is estimated with the front camera from subtle skin colour changes; it needs good light and sitting still
• Two modes: live camera or analysis of a recorded video from your phone
• Automatic calibration: the first 12 seconds learn the person's normal delivery
• Deviation index 0–100 and a speech timeline
• Mark important moments while measuring
• Full report at the end: chart over time, map of all 10 indicators, key moments
• Save the report as PDF and share it
• Everything runs on the phone: no internet, no account, no ads, nothing is stored or uploaded

Great for practising presentations, public speaking and your own interview answers, or just for fun with friends.

Disclaimer: This app is not a medical device and does not diagnose, treat, cure, or prevent any medical condition.
Heart rate is an approximate estimate only. Consult a doctor for medical questions.

Important: AnalyzerC8 is not a lie detector. It measures changes linked to stress or hesitation and does not determine
whether anyone is telling the truth. Only analyse yourself or people who agree to it.

**Grafika** (priečinok `store/`):
- Ikona 512×512: `store/AnalyzerC8_ikona_512.png`
- Hlavný obrázok 1024×500: `store/AnalyzerC8_titulny_1024x500.png`
- Snímky obrazovky telefónu (min. 2, odporúčané 4): sprav ich priamo v telefóne – živá kamera s indikátormi,
  indikátory (dlaždice), vyhodnotenie – graf, vyhodnotenie – mapa indikátorov.

**Kontakt:** e-mail vývojára (povinný).

## 5. Vydanie

*Produkcia → Vytvoriť nové vydanie* → nahraj `AnalyzerC8-N.aab` → poznámky k vydaniu:
`Prvé vydanie AnalyzerC8 – analýza hlasu, tváre a reči s 10 indikátormi naživo.` → *Skontrolovať* → *Spustiť zavádzanie*.

Posúdenie zvyčajne trvá 1–7 dní. Každý ďalší push do `main` vytvorí nový build s vyšším číslom verzie
(versionCode = číslo behu GitHub Actions).

## Poznámky

- Indikátor Výplňové slová je len vo webovej verzii. Android WebView nemá prepis reči, preto ho apka ani popis neuvádza.
- Model tváre MediaPipe, wasm a písma sa pri builde pribalia do apky (krok *Pribaliť model tváre a písma*),
  preto apka nepotrebuje internet.

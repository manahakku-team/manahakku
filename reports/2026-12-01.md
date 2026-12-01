# Mana Hakku daily quality check, 2026-12-01

Build: b027ab5 Extend women's safety ideas drive to 2 Dec; any-problem ideas from 3 Dec

## 1. App logic tests
```
  popup got water/null  want sanitation/drain  | drain water entering houses after rain
  popup got null/null  want child/-  | chinna pillalu hotel lo pani chestunnaru
Auto-correction 22/22
guide: 7 tabs checked, change log 2026-10-30
```

## 2. Every screen (2 states x 2 languages x light/dark x 2 phone sizes + offline)
```
offline money text:         ప్రజా ధనం: మీ రాష్ట్ర డబ్బు, సులభంగావినండి     రాష్ట్రానికి డబ్బు ఎక్కడి

TOTAL 0
```

## 3. Live website, register and data
```
Website
  OK  / 200 1433035
  OK  /about.html 200 10376
  OK  /privacy.html 200 19981
  OK  /d/ 200 13148
  OK  /d/ap-guntur.html 200 11369
  OK  /d/ts-hyderabad.html 200 7745
  OK  /sitemap.xml 200 7594
  OK  /data/finance.json 200 12526
  OK  /data/cag-2024-25.json 200 604
  OK  /fonts/hind-guntur-telugu-400-normal.woff2 200 71540
  OK  /pdfjs/web/viewer.html 200 67729
  OK  /docs/constitution-te.pdf 200 2734789
  OK  government notice
  OK  built-in fonts
  OK  no Google Fonts request
Register (read only)
  OK  ap: 14 reports, 0 hidden, newest 2026-11-14
  OK  ts: 1 reports, 0 hidden, newest 2026-10-26
Data freshness
  OK  finance data updated 2026-10-26 (36 days ago)
LIVE_BAD 0
```

## 4. Live news check (real Google News through the register)
```
OK   ap te "మాజీ సీఎం గ్రామాల్లో పర్యటించారు" @ East Godavari: 2 naming the district
      - ఎల్లుండి తూర్పు గోదావరి జిల్లాలో వైఎస్‌ జగన్‌ పర్యటన | YS Jagan will tour the East Godavari district Tour deta
      - Deputy CM Pawan Kalyan: నేడు నిడదవోలుకు పవన్‌ కల్యాణ్‌.. ‘అమరజీవి జలధారా’కు శంకుస్థాపన..
OK   ap en "Drinking water shortage in villages" @ Guntur: 2 naming the district
      - Guntur civic body launches ₹2.7 crore summer action plan to ensure drinking water supply
      - National Watershed Conference begins in Guntur with call to strengthen rainwater harvesting
OK   ap en "Road accident on highway" @ Krishna: 8 naming the district
      - 17 Injured in Road Accident Near Pendur in NTR Krishna District
      - Four Killed in Road Accident in Krishna District
      - Lorry driver killed in blaze after road crash in Krishna district
      - Four dead in separate road accidents in NTR, Krishna districts in Andhra Pradesh
OK   ts en "Doctors absent at government hospital" @ Hyderabad: 4 naming the district
      - Hyderabad: Osmania General Hospital’s new Goshamahal complex faces delays, doctors seek faster progress
      - Doctor shortage, poor emergency care crippling Hyderabad government hospitals, says HRF
      - Telangana: Hyderabad medical colleges have 71% more doctors than required, Asifabad faces 73% vacancies
      - SWASA Hospital | Freedom to Breath | Hyderabad | Dr. Vishnu Veerapaneni | RTV
OK   ts te "రైతుల ఆందోళన" @ Khammam: 2 naming the district
      - Khammam cotton loss: ఖమ్మం జిల్లాలో నిండా మునుగుతున్న పత్తి రైతులు
      - ఖమ్మం జిల్లాపై ‘అర్నబ్‌’ తుపాను ప్రభావం.. జిల్లా వ్యాప్తంగా మోస్తరు వర్షం
OK   ts en "Floods damage crops" @ Warangal: 8 naming the district
      - Floods Ravage Lowlands as Uplands Face Water Scarcity in Undivided Warangal
      - Warangal, Hanamkonda Steps Up Relief Works After Floods
      - Warangal, Khammam, Nalgonda worst hit as Cyclone Montha leaves trail of ruin; Six lives lost
      - Cyclone Montha hits Warangal, Hanamkonda hard, colonies inundated
NEWS_NONE 0
```

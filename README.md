# PG · Plan na Zdrowie

Aplikacja Pauliny Gugały do programu cellRESET (7.12.2026 – 3.04.2027): plan dnia, kalendarz, przepisy, licznik kalorii, lista zakupów, treningi (Fast Fit, Optimal Mix, biegi) i postępy.

**Link:** https://paulinazofiagugala-ux.github.io/pg-plan-na-zdrowie/

## Jak działa
- Strona na GitHub Pages, działa bez konta Claude. Na telefonie: otwórz link i dodaj do ekranu głównego – otwiera się jak aplikacja, działa też offline.
- Logowanie kontem Google (Firebase Authentication). Po zalogowaniu dane synchronizują się między telefonem a komputerem.
- Dane: Firebase Firestore, projekt `pg-plan-na-zdrowie`, region europe-central2 (Warszawa). Reguły bazy: każdy zalogowany widzi i zmienia tylko własny dokument `users/{uid}`.
- Bez logowania dane zapisują się tylko w przeglądarce na danym urządzeniu.
- Kod strony jest publiczny, Twoje wpisy, waga i pomiary – nie (są tylko w prywatnej bazie).

## Pliki
- `index.html` – cała aplikacja (HTML, CSS, JavaScript)
- `manifest.webmanifest`, `sw.js`, `icon-*.png` – instalacja na telefonie i praca offline

## Różnice względem wersji na claude.ai
W tej wersji nie ma funkcji z Claude (liczenie kalorii ze zdjęcia lub opisu, porządkowanie wklejonych przepisów). Dane między wersjami przenosisz w Ustawieniach: „Zapisz kopię danych” → „Wczytaj kopię”.

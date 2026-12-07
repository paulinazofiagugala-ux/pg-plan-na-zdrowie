# PG · Plan na Zdrowie

Kopia zapasowa aplikacji Pauliny Gugały do programu cellRESET (7.12.2026 – 3.04.2027).

Główna, w pełni działająca wersja jest na claude.ai (artefakt „PG · Plan na Zdrowie”). Tylko tam działają:
- synchronizacja danych między telefonem a komputerem,
- liczenie kalorii z opisu lub zdjęcia i porządkowanie przepisów przez Claude,
- pobieranie pliku z przypomnieniami do kalendarza.

## Co jest w środku

Cała aplikacja to jeden plik `index.html` (HTML, CSS i JavaScript):
- plan dnia z posiłkami, suplementami, wodą i treningami (Fast Fit od 4.01, Optimal Mix od 1.02, biegi Garmin),
- kalendarz 118 dni z odhaczaniem dni udanych i treningów,
- przepisy podzielone na typy dni, wybór „Co zjem” przy każdym posiłku,
- licznik kalorii i makroskładników,
- lista zakupów tworzona z planu,
- postępy: waga i obwody raz w tygodniu,
- czcionki marki: H1 Avenir, H2 Aran, H3 Garet; kolory #941455, #A3B19B, #F9F6F0.

Otwarcie pliku lokalnie w przeglądarce pokaże aplikację; dane zapiszą się wtedy tylko w tej przeglądarce.

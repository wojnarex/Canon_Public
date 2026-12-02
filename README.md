# Canon

Canon to moduł aplikacji webowej Ordo, czyli portalu w przeglądarce dla biur projektowych sieci elektroenergetycznych. Odpowiada na pytania projektantów o opublikowane standardy techniczne jednego operatora sieci dystrybucyjnej. Każda odpowiedź zawiera cytat ze standardu, numer punktu i link do właściwej strony PDF. Gdy standardy nie rozstrzygają pytania, Canon mówi to wprost i pokazuje trzy najbliższe punkty zamiast zgadywać.

To repozytorium zawiera tylko opis. Kod jest prywatny.

## Jak to działa

Canon działa w przeglądarce, bez instalacji. Użytkownik loguje się do Ordo linkiem wysłanym e-mailem i otwiera stronę modułu Canon. Pytanie jest obsługiwane na serwerze, w jednym żądaniu, bez kolejki zadań w tle.

```
pytanie -> przeformułowanie -> wyszukiwanie (równolegle) -> scalenie -> kontekst -> model -> kontrole w kodzie -> odpowiedź / odmowa
```

1. Użytkownik wpisuje pytanie w jedno pole (od 3 do 2000 znaków). Serwer zapisuje pytanie w bazie przed wywołaniem modelu.
2. Model zamienia pytanie na 2-4 krótkie zapytania w języku samych standardów.
3. Pytanie oryginalne i każde z zapytań są wyszukiwane równolegle algorytmem Okapi BM25 zaimplementowanym w Postgresie. Słowa zapytania są obcinane do prefiksów, żeby uwzględnić polską fleksję.
4. Listy wyników są scalane metodą Reciprocal Rank Fusion. Wyszukiwanie wektorowe (pgvector) jest zaimplementowane i zostało zmierzone względem BM25. Nie poprawiło odpowiedzi, więc Canon używa samego BM25.
5. Kontekst wybiera kod, nie model. Trafiają do niego: najlepiej dopasowane punkty, ich punkty podrzędne, punkty, do których się odwołują, punkty sąsiednie oraz punkty z wcześniejszych odpowiedzi w wątku. Obowiązują stałe limity liczby punktów i znaków.
6. Model pisze wstęp i ustalenia wyłącznie na podstawie tych punktów, w ustalonym formacie odpowiedzi. Użytkownik dostaje krótki wstęp i listę ustaleń (najwyżej osiem). Każde ustalenie zawiera zdanie prostym językiem, dosłowny cytat, numer punktu, stronę i link otwierający PDF standardu na tej stronie.
7. Kod sprawdza każde ustalenie (patrz niżej). Ustalenia, które nie przeszły kontroli, dostają jedną próbę poprawy, a te, które nadal jej nie przechodzą, są odrzucane.
8. Jeśli nic nie przeszło kontroli albo model uznał, że punkty nie odpowiadają na pytanie, użytkownik dostaje odmowę i trzy najbliższe punkty.
9. Wynik, użyte fragmenty i koszt pytania (liczony z liczby tokenów) są zapisywane w bazie.

Pod odpowiedzią użytkownik może dopytać w tym samym wątku. Canon uwzględnia wtedy najwyżej trzy ostatnie wymiany w wątku (pytanie i odpowiedź). Odpowiedź można też ocenić i dodać komentarz. Cała odpowiedź ma limit czasu 90 sekund.

Kliknięcie linku otwiera PDF standardu w nowej karcie, od razu na stronie z cytatem. PDF jest przekazywany przez serwer Ordo i nie jest nigdzie zapisywany. Jeśli pobranie przez serwer się nie uda, karta przechodzi na adres wydawcy standardu.

## Co pilnuje poprawności

- Cytat musi występować w tekście wskazanego punktu znak w znak. Ujednolicane są tylko odstępy. Cytat sklejony z różnych miejsc albo z wielokropkiem jest odrzucany. Strona jest wyliczana ze znaczników stron zapamiętanych razem z tekstem punktu.
- Każda liczba w zdaniu ustalenia musi występować w jego cytacie. Jeśli wstęp zawiera liczby, których nie ma w cytowanych punktach, wstęp od modelu jest zastępowany zdaniem wygenerowanym przez kod.
- Baza wymusza regułę pokrewną: odpowiedź zapisana jako punkt musi mieć dokument, numer punktu, sumę kontrolną wersji dokumentu i znacznik sprawdzonego cytatu (ograniczenie CHECK).
- Pytania z całym wątkiem widzi tylko osoba, która je zadała, oraz operator Ordo. Granicę wymusza row-level security w Postgresie. Backend czyta dane w kontekście tokenu użytkownika, a test automatyczny sprawdza, że dane cudzej firmy nie są zwracane.
- Limit pytań na użytkownika w miesiącu kalendarzowym dla kont objętych limitem jest egzekwowany wyzwalaczem w bazie. Dopytanie liczy się jak pytanie.
- Pytania i odpowiedzi są przechowywane 12 miesięcy, potem usuwane automatycznie. Operator może usunąć cały wątek ręcznie.
- Standardy są sprawdzane co tydzień na stronie wydawcy. Nowa wersja zastępuje poprzednią dopiero po kontroli jakości (m.in. spadek liczby punktów, odsetek podejrzanych punktów, próbka cytatów). Jeśli aktualizacja usunęłaby zbyt wiele dokumentów albo strona wydawcy nie odpowiada, sprawdzanie kończy się bez żadnych zmian.
- Serwer PDF pobiera tylko adresy zapisane w bazie i widoczne dla użytkownika, tylko przez https i tylko z jednego dozwolonego hosta. Przekierowania są sprawdzane tą samą listą, a rozmiar pliku jest ograniczony do 60 MB.
- Backend ma testy w pytest, w tym testy izolacji danych na prawdziwym Postgresie. Frontend ma testy w vitest. Logika wyszukiwania i odpowiedzi ma osobny zestaw testów. Zmiany trafiają do działającego modułu dopiero po przejściu testów backendu (z linterem ruff), testów frontendu i budowania.
- Jakość wyszukiwania i odpowiedzi jest mierzona osobnym narzędziem na zestawie pytań kontrolnych.

Ograniczenia: czytana jest tylko warstwa tekstowa PDF (bez OCR), więc strony będące samym obrazem nie są objęte. Cytat musi leżeć w obrębie jednego punktu. Zakres to standardy jednego wydawcy. Odpowiedź zależy od modelu językowego, dlatego cytat należy sprawdzić w PDF-ie.

## Technologia

- Backend: Python i FastAPI, na Google Cloud Run.
- Baza i logowanie: Supabase (Postgres z row-level security, wyszukiwanie pełnotekstowe, pgvector).
- Model: Claude, wołany przez API Anthropic, z możliwością przełączenia na Google Vertex AI.
- Frontend: React, TypeScript i Vite, statyczne pliki na Cloudflare Pages.
- Wdrożenia i zadania cykliczne: GitHub Actions.

## Kod źródłowy

Kod jest prywatny. Przejście po kodzie jest możliwe na prośbę.

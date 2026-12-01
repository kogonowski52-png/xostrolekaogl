# xOstrołęka — automat szkiców ogłoszeń (wersja demonstracyjna)

Repozytorium zawiera na razie **niezależny moduł demonstracyjny**, ponieważ kod działającego portalu xostroleka.pl nie został jeszcze tutaj umieszczony.

## Co działa

- Codziennie generuje **5 różnych fikcyjnych szkiców** z kategorii lokalnych ogłoszeń.
- Dla każdego szkicu zapisuje planowane godziny: **08:00, 11:00, 13:00, 16:00, 19:00** (Europe/Warsaw).
- Zapisuje plik JSON w `data/demo-drafts/RRRR-MM-DD.json`.
- GitHub Actions uruchamia generator raz dziennie; można go też uruchomić ręcznie.
- Uruchomienie dla tej samej daty nie nadpisuje wcześniejszego pliku.

**Moduł nie publikuje ogłoszeń na xostroleka.pl.** Wszystkie rekordy mają `status=demo_draft`, `publish_approved=false`, `indexing=noindex`, pusty kontakt, a tytuły zaczynają się od `[DEMO]`. Nie wolno przedstawiać ich jako prawdziwych ofert.

## Lokalnie

```bash
python tools/generate_demo_drafts.py
python tools/generate_demo_drafts.py --date 2026-12-02
python -m unittest discover -s tests -v
```

## GitHub Actions

Workflow **Generate 5 demo drafts** znajduje się w `.github/workflows/demo-drafts.yml`.
Uruchamianie według harmonogramu zależy od ustawień GitHub Actions i może mieć opóźnienie.
Workflow generuje szkice raz dziennie, a godziny w JSON są informacją dla przyszłego mechanizmu publikowania. Nie są pięcioma osobnymi wywołaniami publikacji.

## Integracja z prawdziwym portalem

1. Umieść w repozytorium kod strony (bez haseł, plików `.env`, kopii baz danych i prywatnych danych).
2. Zidentyfikuj istniejący panel administratora, tabele ogłoszeń, moderację oraz sposób publikacji.
3. Dodaj kolejkę prawdziwych ofert zgłoszonych za zgodą autorów i zatwierdzonych przez administratora.
4. Harmonogram na serwerze może publikować maksymalnie 5 **zatwierdzonych, autentycznych** ogłoszeń dziennie; gdy ich brak, nie tworzy fałszywych.
5. Mierz w Google Search Console wyświetlenia i kliknięcia oraz liczbę prawdziwych ogłoszeniodawców. Publikacja fikcyjnych ofert nie jest rzetelnym testem wzrostu portalu.

Nie należy integrować demonstracyjnego JSON z produkcyjną tabelą ogłoszeń bez etapu weryfikacji.

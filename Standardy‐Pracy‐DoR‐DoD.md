# Standardy Pracy Zespołu (DoR & DoD)

Aby utrzymać wysoką jakość kodu i płynność procesu Scrumowego, w projekcie RedHero obowiązują poniższe zasady akceptacji zadań.

## Definition of Ready (DoR)
*Kiedy zadanie (User Story) jest gotowe, aby wziąć je do Sprintu?*

1. **Format:** Zadanie jest zapisane w formie User Story ("Jako [kto], chcę [co], aby [cel]").
2. **Kryteria Akceptacji:** Zadanie posiada wypunktowaną listę warunków, które muszą zostać spełnione, by uznać je za ukończone.
3. **Wycena:** Zadanie zostało wycenione przez zespół deweloperski (np. w Story Points).
4. **Zależności:** Wszystkie blokery i zależności od innych zadań lub zewnętrznych API zostały zidentyfikowane.
5. **Zrozumiałość:** Każdy członek zespołu rozumie, co dokładnie ma zostać zaprogramowane.

## Definition of Done (DoD)
*Kiedy zadanie uznajemy za całkowicie ukończone i przenosimy do kolumny "Done"?*

1. **Implementacja:** Kod spełnia wszystkie Kryteria Akceptacji zdefiniowane w zadaniu.
2. **Code Review:** Kod przeszedł pomyślnie przegląd (Pull Request) i został zaakceptowany przez minimum jednego innego programistę.
3. **Brak Konfliktów:** Gałąź z kodem została pomyślnie włączona (zmergowana) do głównej gałęzi deweloperskiej (`develop`).
4. **Testy:** Testy jednostkowe/integracyjne dla nowej funkcjonalności zostały napisane i przechodzą pomyślnie. Nowy kod nie psuje istniejących testów.
5. **UI/UX:** Interfejs użytkownika jest zgodny z założonymi mockami (jeśli dotyczy) i responsywny.
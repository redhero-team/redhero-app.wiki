# Reguły Biznesowe i Słownik Pojęć

Poniższe reguły stanowią fundament logiki biznesowej aplikacji RedHero, na której będą opierać się kalkulatory terminów i przeliczniki objętości.

## 1. Rodzaje Donacji i Przeliczniki
Objętość donacji w celach statystycznych przelicza się na krew pełną:
* **Krew pełna:** 1 ml = 1 ml krwi pełnej (Standardowa donacja: 450 ml).
* **Osocze (Plazmafereza):** 10 ml osocza = 3 ml krwi pełnej (Standardowa donacja: 600 ml = 180 ml krwi pełnej).
* **Płytki krwi (Trombafereza):** 1 zabieg = 500 ml krwi pełnej.

## 2. Okresy Karencji (Minimalne odstępy czasowe)
System musi blokować lub ostrzegać przed możliwością rezerwacji terminu, jeśli nie upłynął odpowiedni czas:
* **Po oddaniu krwi pełnej:** Minimum 8 tygodni.
* **Po oddaniu osocza:** Minimum 2 tygodnie.
* **Po oddaniu płytek krwi:** Minimum 4 tygodnie.

## 3. Limity Roczne (Restrykcje bezpieczeństwa)
* **Mężczyźni:** Krew pełna maksymalnie 6 razy w ciągu 12 miesięcy.
* **Kobiety:** Krew pełna maksymalnie 4 razy w ciągu 12 miesięcy.
* **Osocze:** Niezależnie od płci, maksymalnie 25 litrów (25 000 ml) w ciągu roku kalendarzowego.

## 4. Dni Wolne (Przywileje ustawowe)
* Za każdą udaną donację (niezależnie od rodzaju), system powinien informować o przysługujących **2 dniach wolnego** od pracy (dzień donacji + dzień następny - *według aktualnych przepisów w Polsce*).

> **Uwaga dla programistów:** Powyższe wartości (dni, ml, limity) muszą być przechowywane w bazie danych i edytowalne z poziomu Panelu Administratora, ponieważ przepisy prawne mogą ulec zmianie. Nie hardkodujemy tych wartości na sztywno w kodzie.
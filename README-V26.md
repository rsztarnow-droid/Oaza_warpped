# V26 — muzyka i synchronizacja statystyk

- 16 podkładów dostarczonych w paczce „muzyka typy.zip”, przypisanych po numerze do odpowiedniego typu. MP3 128 kb/s; zmierzona głośność znormalizowanych nagrań od -18,45 do -18,37 LUFS. Dla kilku plików pomijany jest krótki wstęp (do 1,1 s), wybrany automatycznie na podstawie energii sygnału.
- Style spokojny, filmowy i rockowy mają inny fragment w statystykach niż na starcie. Początek fragmentu statystyk odpowiednio 52,38 s, 54,20 s, 54,44 s; wybrano go na podstawie energii i akcentów nagrania. Po zakończeniu utworu fragment jest odtwarzany ponownie. Styl bazowy zachowuje dotychczasowe podkłady.
- Akcenty wykryto numerycznie na podstawie dodatnich zmian widma audio; animacje statystyk mogą oczekiwać na najbliższy akcent do 320 ms. Nawigacja pozostaje ręczna, synchronizacja przybliżona. Animacje liczników: spokojny 1450 ms, filmowy 1050 ms, rockowy 650 ms, bazowy 1000 ms. Dodatkowe podkreślenie ważnych liczb w trybie filmowym i rockowym. Bez dźwięków tykania.
- Wspólny podkład reveal w zapowiedzi i odliczaniu. Indywidualny utwór od slajdu odkrycia typu, z krótkim przejściem, pozostaje ten sam do podsumowania i udostępnienia. Zapętlanie końcówek. Wyciszenie dostępne jak dotąd.
- Licencje nagrań: użytkownik potwierdził uprawnienia; nie weryfikowano niezależnie.

## Weryfikacja
Sprawdzono składnię JS w Node, wszystkie 16 plików audio, 4 style × 16 końcówek w symulacji kontrolera, 96 kombinacji faz/typów, ciągłość podkładu, wyciszanie, mapowanie zasobów, wynik Final Boss przy 26 wydarzeniach oraz Ninja przy 0. Test rzeczywistej przeglądarki nie był możliwy z powodu blokady lokalnych adresów i plików. Po publikacji zalecany jest odsłuch na urządzeniu mobilnym oraz komputerze, w tym kontrola głośności i eksportu PNG. Czasy wejścia i akcenty wybrane automatycznie, nie na podstawie odsłuchu.

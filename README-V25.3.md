# Oaza Wrapped 2026 – V25.3

- Licznik wyboru pokazuje liczbę wybranych wydarzeń z 26. Final Boss nadal wymaga kompletu 26 wydarzeń, niezależnie od ról i konfliktów dat.
- Dodano wersjonowanie adresów JS, CSS i strony statystyk, aby zmniejszyć ryzyko odczytu starej wersji z cache.
- Wybrany styl muzyki działa na wcześniejszych etapach. Zapowiedź typu, odliczanie, odkrycie i slajd końcowy używają bazowej ścieżki reveal. Ekran podsumowania odtwarza osobny motyw przypisanego typu.
- W assets/audio/endings znajduje się 16 autorskich, proceduralnie wygenerowanych instrumentalnych pętli demonstracyjnych (bez zewnętrznych próbek), które można zastąpić innymi nagraniami o tych samych nazwach.
- Test kodu: komplet 26 wydarzeń z rolami uczestnika, animatora i mieszanymi daje Final Bossa. Każdy z 26 wariantów z jednym brakującym wydarzeniem daje inny typ. Nie zmieniono wag innych typów. Stare przykłady test-cases.json pochodzą ze wcześniejszych reguł i część ich oczekiwanych nazw nie odpowiada aktualnej punktacji.
- Test przeglądarkowy nie został wykonany: lokalna nawigacja zablokowana przez środowisko. Przetestuj po wdrożeniu, zwłaszcza audio na telefonach. W razie braku Final Bossa sprawdź, czy licznik pokazuje 26/26, i odśwież stronę.
- Przed publiczną publikacją zweryfikuj licencje dotychczasowych utworów MP3.

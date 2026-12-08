# Dropshipping robie

Aplikacja do własnego użytku jednego sprzedawcy na Allegro, zbudowana na Allegro REST API.
Nie jest udostępniana innym sprzedawcom ani użytkownikom.

## Co robi

- Wystawia oferty na produktach z katalogu Allegro, wyszukanych po kodzie EAN. Oferta powstaje jako szkic,
  a publikuje się dopiero po ręcznym zatwierdzeniu przez sprzedawcę.
- Przed wystawieniem pokazuje podgląd prowizji Allegro.
- Odczytuje ustawienia sprzedaży konta: cenniki dostaw, warunki zwrotów i reklamacji, dane producentów (GPSR).
- Odczytuje zamówienia i dodaje do nich numery przesyłek.

## Jak działa

- Skrypty w Pythonie uruchamiane lokalnie na komputerze sprzedawcy.
- Logowanie przez OAuth 2.0 Device Flow, tokeny przechowywane wyłącznie lokalnie.
- Każde zapytanie do API wysyła nagłówek User-Agent tej aplikacji.
- Między kolejnymi zapytaniami są przerwy.

## Wersje

- 1.0 (grudzień 2026): pierwsza wersja.

## Kontakt

Pytania i zgłoszenia: zakładka Issues w tym repozytorium.

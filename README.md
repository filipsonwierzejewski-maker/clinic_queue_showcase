# Clinic Queue Showcase

Publiczna prezentacja projektu systemu kolejkowego dla przychodni.

To repozytorium ma charakter `showcase` i celowo **nie zawiera kodu źródłowego, danych wdrożeniowych, backupów ani konfiguracji produkcyjnej**. Pokazuje zakres rozwiązania, interfejs oraz najważniejsze założenia wdrożeniowego MVP.

## O projekcie

`Clinic Queue` to lokalny system kolejkowy dla przychodni, zaprojektowany do pracy bez wymogu stałego dostępu do internetu. System porządkuje obsługę pacjentów i personelu oraz rozdziela odpowiedzialności pomiędzy role operacyjne.

Wersja pokazana tutaj obejmowała między innymi:
- panel startowy systemu,
- panel lekarza / gabinetu,
- terminal pacjenta do potwierdzania obecności,
- ekrany zbiorcze poczekalni aktualizowane na żywo,
- role: administrator, rejestracja, lekarze, pacjent,
- import harmonogramu wizyt,
- numerki kolejki i aktualizację statusów wizyt,
- historię zmian wizyt i operacyjne backupy bazy.

## Zakres MVP

Projekt został przygotowany jako `wdrożeniowe MVP`, czyli wersja gotowa do uruchomienia i dalszego dopracowania podczas wdrożenia.

Założenia funkcjonalne:
- obsługa `7 gabinetów`,
- `14 kont lekarzy`,
- `2 terminale pacjenta`,
- `2 ekrany zbiorcze` dla poczekalni,
- działanie lokalne w środowisku przychodni.

## Stack technologiczny

- `Python`
- `Django`
- `PostgreSQL`
- `WebSockets / Channels`
- `Docker / Docker Compose`
- `HTML / CSS / JavaScript`

## Galeria

### Panel startowy / administracyjny

![Panel startowy](kolejkomat%20ssy/queue-system-admin-panel.png)

### Panel lekarza

![Panel lekarza](kolejkomat%20ssy/queue-system-doctor-panel.png)

### Terminal pacjenta

![Terminal pacjenta](kolejkomat%20ssy/queue-system-terminal.png)

### Ekran poczekalni

![Ekran poczekalni](kolejkomat%20ssy/queue-system-waiting-room.png)

## Prywatność i bezpieczeństwo

W tej publicznej wersji usunięto:
- kod źródłowy aplikacji,
- pliki środowiskowe i hasła,
- backupy baz danych,
- lokalne bazy testowe,
- konfigurację wdrożeniową,
- dokumenty handlowe i operacyjne.

Wszystkie materiały pokazowe zostały pozostawione wyłącznie w celu prezentacji projektu.

## Status repozytorium

To repo jest przeznaczone do prezentacji projektu w portfolio / na GitHubie.

Kod produkcyjny i pełna wersja wdrożeniowa pozostają poza publicznym repozytorium.

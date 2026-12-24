TREFIK — BUDOWANIE APK Z TELEFONU (GitHub)

Ta paczka zawiera prostą aplikację Android z ekranem startowym Trefik.
Nie ma w niej jeszcze kursów, API ani rzeczywistych sygnałów.

JAK ZBUDOWAĆ APK:
1. Zaloguj się na github.com w przeglądarce telefonu.
2. Utwórz nowe repozytorium (New repository), nazwij je trefik-android.
   Możesz ustawić je jako Private i nacisnąć Create repository.
3. Otwórz repozytorium i wybierz Add file -> Upload files.
4. Rozpakuj ten ZIP w telefonie (np. aplikacją Pliki), a następnie prześlij
   CAŁĄ ZAWARTOŚĆ folderu projektu do repozytorium, zachowując strukturę folderów.
   Ważne: wgraj również ukryty folder .github z plikiem workflows/build-apk.yml.
   Jeśli mobilny interfejs nie pokazuje ukrytych plików, włącz pokazywanie plików
   ukrytych w menedżerze plików lub skorzystaj z GitHub w trybie witryny komputerowej.
5. Na dole strony Upload files wpisz opis, np. "Initial Trefik app", i wybierz
   Commit changes.
6. W repozytorium otwórz zakładkę Actions. Powinien uruchomić się workflow
   "Build Trefik APK". Jeśli nie, wybierz go, kliknij Run workflow i potwierdź.
7. Poczekaj, aż zadanie zakończy się zielonym znacznikiem. Otwórz zakończony
   przebieg, przewiń do sekcji Artifacts i pobierz trefik-debug-apk.
8. Otwórz pobrany ZIP na telefonie, wypakuj go i stuknij app-debug.apk.
   Jeśli Android zapyta, zezwól przeglądarce/menedżerowi plików na instalowanie
   nieznanych aplikacji. Instaluj tylko APK z własnego, zaufanego repozytorium.

UWAGA:
- To jest debug APK do testów, nie wersja opublikowana w Google Play.
- GitHub Actions buduje aplikację w chmurze; nie potrzebujesz komputera.
- Nie udostępniaj nikomu hasła ani kodów logowania do GitHub.
- Jeśli upload ZIP-a lub ukrytego folderu .github sprawi problem, napisz,
  na którym kroku utknąłeś — przeprowadzę Cię dalej.

# lib-exp: roadmapa

**Wersja planu:** 1.0.0 · **Data:** 2026-12-03 · **Priorytet:** P1 (kolejny etap po P0)
**Szacunek:** 2–3 PR do odbioru zaplanowanego zakresu. To liczba pakietów pracy, nie procent gotowości ani gwarancja wydania.

## Punkt wyjścia

0.1.0: deterministyczne kontrbalansowanie i manifest SHA-256 jawnie wybranych plików. Issue #4 zleca odbiór przeniesionych funkcji.

Wersja źródłowa zapisana w metadanych: `0.1.0`.

Źródła: [main e57750fca5](https://github.com/MatPomGit/lib-exp/commit/e57750fca5a823f3bb420ea708810caa50259cbd) · [README](https://github.com/MatPomGit/lib-exp/blob/e57750fca5a823f3bb420ea708810caa50259cbd/README.md) · [PROJECT_STATE.yaml](https://github.com/MatPomGit/lib-exp/blob/e57750fca5a823f3bb420ea708810caa50259cbd/PROJECT_STATE.yaml) · [kod](https://github.com/MatPomGit/lib-exp/blob/e57750fca5a823f3bb420ea708810caa50259cbd/src/lib_exp/counterbalance.py) · [Issue #4](https://github.com/MatPomGit/lib-exp/issues/4).

## Kolejność realizacji

1. **Pierwsze zadanie.** Udowodnić pokrycie pozycji i odtwarzalność indeksowania, sprawdzić limity i błędne indeksy. Zweryfikować stabilność kolejności manifestu oraz odrzucanie linków symbolicznych i wyjścia poza katalog.
2. **Weryfikacja.** Zainstalować wheel poza checkoutem, odtworzyć wynik jednego uprawnionego adaptera i potwierdzić, że historyczne snapshoty nie weszły do artefaktu.
3. **Odbiór i dalszy zakres.** Udokumentować licencje i przypięty przykład offline. Bez alokacji uczestników, podprocesów i automatycznego eksportu.

## Kryterium zamknięcia

Pakiet albo minimalny przepływ offline zweryfikowany poza checkoutem, udokumentowane testy na docelowym SHA i jeden opisany przypadek użycia. Walidacja urządzenia wyłącznie tam, gdzie jest wymagana przez zakres. Stabilne wydanie wymaga dodatkowo niezależnej recenzji, licencji, zgodności kontraktu, autoryzacji oraz testu instalacji wydanego artefaktu.

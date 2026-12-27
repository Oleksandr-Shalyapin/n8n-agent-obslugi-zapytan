# Przykład promptu: przed / po (do aplikacji i rozmowy)

Scenariusz: agent odpowiada na reklamację klienta firmy usługowej.

## Wersja słaba
Prompt: „Napisz odpowiedź na reklamację klienta."

Problemy: brak kontekstu firmy, tonu, zasad (czego nie obiecywać),
formatu i następnego kroku. Model zgaduje — może obiecać zwrot pieniędzy,
termin albo przyznać winę w imieniu firmy.

## Wersja dobra
Prompt:
„Jesteś asystentem firmy remontowej. Klient zgłosił reklamację: [treść].
Napisz odpowiedź po polsku, maksymalnie 5 zdań, ton spokojny i rzeczowy.
Zasady: podziękuj za zgłoszenie, przeproś za niedogodność bez przyznawania
winy, nie obiecuj zwrotu ani terminu naprawy, zaproponuj wizytę weryfikacyjną
w dwóch terminach z kalendarza: [terminy], zakończ pytaniem o wybór terminu.
Jeśli zgłoszenie dotyczy bezpieczeństwa (zalanie, prąd, gaz), oznacz je
jako PILNE i przekaż do człowieka zamiast odpowiadać samodzielnie."

Dlaczego działa lepiej:
- Rola i kontekst firmy zamiast ogólnego polecenia.
- Twarde zasady biznesowe: czego agent nie może obiecać.
- Format i długość — przewidywalny wynik do akceptacji człowieka.
- Dane z systemu (terminy z kalendarza), nie wymyślone przez model.
- Reguła eskalacji: sprawy bezpieczeństwa zawsze do człowieka.

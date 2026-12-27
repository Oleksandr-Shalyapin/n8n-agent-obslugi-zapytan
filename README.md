# Przykładowa automatyzacja n8n: agent obsługi zapytań

Projekt demonstracyjny do portfolio i aplikacji na wdrożeniowca AI.
Pokazuje w jednym workflow: webhook, JSON, klasyfikację leada,
natychmiastową odpowiedź, alert i plan follow-upów.

## Jak działa
1. **Webhook (POST `/zapytanie-klienta`)** przyjmuje zapytanie klienta
   jako JSON: `imie`, `usluga`, `budzet`, `pilne`, `wiadomosc`.
2. **Code node** waliduje dane, ocenia priorytet leada
   (wysoki: pilne albo budżet ≥ 30 000 zł; średni: ≥ 10 000 zł),
   przygotowuje odpowiedź z propozycją terminów wizyty i plan follow-upów
   (2 h, 24 h, 3 dni). Dla priorytetu wysokiego ustawia alert do właściciela.
3. **Respond to Webhook** zwraca wynik jako JSON ze statusem HTTP 200.

## Jak uruchomić
1. W n8n: Workflows → Import from File → `workflow-zapytanie-klienta.json`.
2. Otwórz node Webhook i skopiuj Test URL, kliknij „Listen for test event".
3. Wyślij przykładowe zapytanie:

```bash
curl -X POST "TU_WKLEJ_TEST_URL" \
  -H "Content-Type: application/json" \
  -d @przykladowe-zapytanie.json
```

4. Oczekiwana odpowiedź zawiera m.in. `"priorytet": "wysoki"`,
   `"alert_do_wlasciciela": true` i gotową odpowiedź do klienta.

## Co ten projekt dowodzi (pod wymagania ofert wdrożeniowca AI)
- Czytanie i zwracanie JSON, praca z webhookiem i nagłówkiem Content-Type.
- Walidacja danych wejściowych i obsługa braku wymaganych pól.
- Logika biznesowa: priorytetyzacja, eskalacja do człowieka, follow-upy.
- Projektowanie procesu pod klienta, nie tylko „chatbot na stronę".

## Rozbudowa do wersji produkcyjnej
- Zapis leada do CRM/arkusza i powiadomienie właściciela (e-mail/SMS/Slack).
- Odpowiedź generowana przez model językowy na bazie wiedzy firmy,
  z akceptacją człowieka w okresie pilota.
- Klucz API/webhooka i limity zapytań; logowanie błędów i retry.
- Podłączenie skrzynki IMAP/SMTP i kalendarza do umawiania wizyt.

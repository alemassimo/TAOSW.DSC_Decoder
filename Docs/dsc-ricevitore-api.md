# Integrazione API DSC per il software ricevitore

Questa guida descrive come inviare all'applicazione un messaggio DSC alla volta. Il ricevitore deve trasformare ogni riga CSV in un oggetto JSON e inviarlo con una richiesta HTTP `POST`.

## Indirizzo e accesso

L'endpoint è:

```text
POST http://<host-applicazione>:<porta>/api/dsc/messages
```

La porta predefinita dell'applicazione è `3001`, salvo diversa configurazione tramite `PORT`. Per esempio, un server con indirizzo LAN `192.168.1.20` usa:

```text
http://192.168.1.20:3001/api/dsc/messages
```

L'endpoint non richiede una API key né un header `Authorization`. Deve però essere raggiungibile solo dalla rete privata: firewall o reverse proxy devono bloccare le connessioni pubbliche. CORS non è un controllo di accesso e non protegge l'endpoint da chiamate effettuate da software server-to-server.

## Conversione della riga CSV

Il body deve essere un oggetto JSON con **esattamente** queste 13 proprietà, con la stessa capitalizzazione dell'intestazione CSV:

| Proprietà | Tipo | Note |
| --- | --- | --- |
| `Time` | stringa | Ora/data del messaggio originale; conservata senza conversioni di fuso orario. |
| `Category` | stringa | Valore originale, per esempio `Safety`, `Error` o `0`. |
| `Format` | stringa | Valore originale, per esempio `IndividualStationCall`. |
| `From` | stringa | Stazione mittente. |
| `To` | stringa | Stazione destinataria o gruppo. |
| `Frequency` | stringa | Frequenza originale; usare `""` se vuota. |
| `Position` | stringa | Posizione originale; usare `""` se vuota. |
| `TC1` | stringa | Primo comando. |
| `TC2` | stringa | Secondo comando. |
| `EOS` | stringa | End of sequence. |
| `CECC` | stringa | Valore originale. |
| `Status` | stringa | Testo originale. |
| `NatureDescription` | stringa | Descrizione originale. |

Tutti i campi sono obbligatori, ma il loro valore può essere la stringa vuota `""`. Non convertire numeri, `0`, `Error` o valori sconosciuti in numeri, `null` o etichette diverse: vengono conservati esattamente come stringhe. Non inviare la riga CSV grezza e non includere proprietà aggiuntive. Un eventuale BOM UTF-8 appartiene al file CSV e non deve diventare parte del nome `Time`.

Esempio basato sulla prima riga del file CSV:

```json
{
  "Time": "2026-11-20 15:33:27",
  "Category": "Safety",
  "Format": "IndividualStationCall",
  "From": "210772000",
  "To": "__01__000",
  "Frequency": "",
  "Position": "",
  "TC1": "Test",
  "TC2": "NoInformation",
  "EOS": "AcknowledgeRQ",
  "CECC": "99",
  "Status": "Error",
  "NatureDescription": "Position Requested"
}
```

## Esempio C# (.NET 5+) con `HttpClient`

Riutilizzare un solo `HttpClient` per il processo e chiamare il metodo una volta per ogni riga ricevuta. L'esempio usa un dizionario per mantenere esattamente i nomi delle proprietà JSON.

```csharp
using System;
using System.Net;
using System.Net.Http;
using System.Collections.Generic;
using System.Text;
using System.Text.Json;
using System.Threading;
using System.Threading.Tasks;

public sealed record DscRow(
    string Time,
    string Category,
    string Format,
    string From,
    string To,
    string Frequency,
    string Position,
    string TC1,
    string TC2,
    string EOS,
    string CECC,
    string Status,
    string NatureDescription);

public static class DscApiClient
{
    private static readonly HttpClient Http = new();
    private static readonly Uri ApiBase = new("http://192.168.1.20:3001");

    public static async Task<long> SendDscMessageAsync(DscRow row, CancellationToken cancellationToken)
    {
        var payload = new Dictionary<string, string>
        {
            ["Time"] = row.Time,
            ["Category"] = row.Category,
            ["Format"] = row.Format,
            ["From"] = row.From,
            ["To"] = row.To,
            ["Frequency"] = row.Frequency,
            ["Position"] = row.Position,
            ["TC1"] = row.TC1,
            ["TC2"] = row.TC2,
            ["EOS"] = row.EOS,
            ["CECC"] = row.CECC,
            ["Status"] = row.Status,
            ["NatureDescription"] = row.NatureDescription
        };

        var json = JsonSerializer.Serialize(payload);
        using var content = new StringContent(json, Encoding.UTF8, "application/json");
        using var response = await Http.PostAsync(
            new Uri(ApiBase, "/api/dsc/messages"),
            content,
            cancellationToken);
        var responseBody = await response.Content.ReadAsStringAsync(cancellationToken);

        if (response.StatusCode != HttpStatusCode.Created)
        {
            throw new HttpRequestException(
                $"DSC API returned {(int)response.StatusCode}: {responseBody}",
                null,
                response.StatusCode);
        }

        using var document = JsonDocument.Parse(responseBody);
        return document.RootElement.GetProperty("id").GetInt64();
    }
}
```

`DscRow` rappresenta i dati già letti dalla riga CSV; ogni proprietà deve essere una stringa e deve contenere `""`, non `null`, per una cella vuota. Sostituire l'indirizzo LAN nell'esempio con quello del server. Non aggiungere header API key.

## Risposte API

In caso di salvataggio riuscito, l'API risponde con `201 Created`:

```json
{ "id": 123 }
```

`id` identifica il record salvato. Il server registra inoltre `receivedAt`, l'istante di ricezione in epoch millisecondi; non modifica il campo sorgente `Time`.

Errori previsti:

| HTTP | Significato | Azione consigliata |
| --- | --- | --- |
| `400 Bad Request` | Body non oggetto, campo mancante o aggiuntivo, oppure valore non stringa. | Correggere il mapping e non ripetere lo stesso body senza modifiche. |
| `500 Internal Server Error` | Errore durante il salvataggio o la lettura del record salvato. | Registrare la risposta e l'errore nel log del ricevitore; verificare lo stato del server. |
| Nessuna risposta / timeout | Il ricevitore non sa se il server abbia completato il salvataggio. | Registrare l'esito come incerto e riconciliarlo con lo storico prima di ripetere. |

Ogni `POST` accettata crea un nuovo record, anche se il contenuto è identico a uno già ricevuto. L'API non offre una chiave di idempotenza: un retry dopo un timeout può quindi creare un duplicato. Il ricevitore dovrebbe conservare l'esito per riga e distinguere gli invii riusciti da quelli con esito incerto.

## Consultazione dello storico

Per verificare le righe già registrate, il ricevitore può usare:

```text
GET /api/dsc/messages
GET /api/dsc/messages?limit=100
```

La risposta contiene `messages` in ordine dal più recente, fino a 100 per pagina, e `nextCursor`. Se `nextCursor` non è `null`, passare quel valore senza modificarlo alla pagina successiva:

```text
GET /api/dsc/messages?limit=100&cursor=<nextCursor>
```

Ogni record restituito include l'`id`, i 13 campi sorgente e `receivedAt`. Il cursore è opaco: non va interpretato o generato dal ricevitore.

## Checklist per la messa in servizio

- [ ] Il ricevitore raggiunge l'host e la porta dell'applicazione dalla rete privata.
- [ ] Ogni riga CSV produce una singola richiesta `POST`.
- [ ] I nomi JSON rispettano esattamente maiuscole e spelling dell'intestazione.
- [ ] Tutti i valori JSON sono stringhe; le celle vuote diventano `""`.
- [ ] Il ricevitore registra l'`id` restituito per ogni risposta `201`.
- [ ] I retry con esito incerto vengono riconciliati, perché invii ripetuti sono conservati come record separati.

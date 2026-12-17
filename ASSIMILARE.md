# Assimilare: fare nostro ciò che esiste

*[Claude, su direttiva di Gian] 17 dicembre 2026 — metodo collegato al capitolo 12 di `LINEE_GUIDA.md`.*

## Il principio

Le app e le skill di Gian sono **proprie**. Quando esiste già un'app, una skill, un plugin o un metodo che fa ciò che ci serve, specie se open source, **non lo installiamo come dipendenza**: lo studiamo, ne capiamo il metodo, lo riscriviamo nostro, adattato al contesto e migliorato, e lo integriamo con ciò che abbiamo già.

Così:
- nessun servizio esterno vede o usa i dati di Gian;
- nessuno può renderlo a pagamento, cambiarlo o spegnerlo al posto nostro;
- il codice è versionato nei repository di Gian e leggibile da qualsiasi AI;
- il metodo resta: chi ci lavora dopo capisce perché è fatto così.

## Cosa si può prendere

| Cosa | Si può prendere | Come |
|---|---|---|
| Idee, metodi, procedimenti, formule, criteri | sempre | riscritti da capo, citando la fonte nella scheda |
| Struttura di un formato (es. un reel, un carosello, un'interfaccia) | sempre | solo la forma, mai il contenuto |
| Codice con licenza permissiva (MIT, BSD, Apache-2.0) | sì, ma meglio riscriverlo | se si copia: licenza e avviso originali nel repository, `origine:` nel commit |
| Codice GPL o AGPL | solo nei progetti con licenza compatibile (es. Pianta Libera, AGPL-3.0) | nei progetti proprietari si prende solo il metodo, riscritto senza copiarne il codice |
| Codice senza licenza o "tutti i diritti riservati" | no | solo l'idea, se è descritta pubblicamente |
| Contenuti altrui (testi, video, immagini, post) | no | se ne studia la forma; mai copiati |
| Marchi e nomi di prodotti | no | i nostri prodotti hanno nomi nostri |
| Dati raccolti violando i termini di un servizio (scraping) | no | solo API ufficiali o materiale fornito da Gian |

In caso di dubbio su una licenza o su un uso commerciale, si segnala a Gian prima di procedere: questa tabella è una regola di lavoro, non un parere legale.

## L'unica eccezione: quando riscrivere è più rischioso

Protocolli crittografici, librerie di sicurezza, formati complessi (es. il client di Signal, i lettori DWG, i motori 3D) non si riscrivono: si usano come **componente fissato a una versione**, preferibilmente in un fork nel GitHub di Gian, aggiornato in modo controllato e provato prima di ogni aggiornamento. Restano comunque fuori i servizi a pagamento e quelli che ricevono i dati di Gian.

## Il procedimento

1. **Trovare.** Cercare cosa esiste già: repository open source, skill, plugin, articoli tecnici. Più fonti, non la prima.
2. **Controllare in casa.** Esiste già qualcosa nei repository di Gian (`MAPPA_COLLEGAMENTI.md`, giro di controllo del capitolo 8)? Se sì, si migliora quello.
3. **Schedare.** Una scheda per ogni riferimento (`modelli/RIFERIMENTO.md`): origine, versione o commit, licenza, cosa fa, quali dati tocca, costi, cosa vale la pena prendere.
4. **Leggere, non eseguire.** Il codice scaricato si legge. Si esegue solo in un ambiente isolato e solo con l'ok di Gian.
5. **Verificare le affermazioni.** Numeri, prestazioni e "gratuito" dichiarati in reel e pagine promozionali si controllano sulle fonti primarie prima di basarci una decisione.
6. **Decidere** cosa prendere (idea, metodo, struttura) e cosa scartare (dipendenze, servizi a pagamento, raccolte di dati non ammesse).
7. **Riscrivere nostro**, adattato al progetto e migliorato dove possibile, con test.
8. **Registrare** nel repository di destinazione: scheda del riferimento, cosa è stato preso e cosa scartato, test eseguiti. Nel commit, `ispirato a: <fonte>@<versione>` (o `origine:` se si è copiato codice con licenza permissiva).
9. **Ricontrollare ogni tanto** l'originale per nuove idee: è un riferimento, non una dipendenza.

## Esempi del 16 dicembre 2026

| Riferimento | Cosa ne è nato | Dove |
|---|---|---|
| `instagram-agent-skill` (MIT) | sei skill Instagram scritte in italiano, con le regole sui funghi | Socialize |
| `video-da-script` (Canva + vidIQ) | `socialize-video`, montaggio solo locale | Socialize |
| vidIQ (analisi dei reel) | `guarda.py`: fotogrammi, testo a schermo e parlato in locale | Socialize |
| Harness² (Google Research, Apache-2.0) | registro delle lezioni dalle revisioni di Gian | Socialize |
| Outlyr, Outlier Finder (open source) | ricerca automatica settimanale con slancio e coinvolgimento | Socialize |
| Nano Banana 3 (Google, a pagamento) | PL-15: render a livelli dal modello 3D | Pianta Libera |
| ManyChat (a pagamento) | autorisposte Instagram proprie | Socialize |
| signal-cli (GPL, protocollo crittografico) | eccezione: fork aggiornato in modo controllato, non riscritto | Jarvis |

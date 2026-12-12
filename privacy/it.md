---
layout: default
title: Informativa sulla privacy di SmartPhoto
lang: it
---

{% include langs.html kind="privacy" %}

# Informativa sulla privacy di SmartPhoto

Data di entrata in vigore: 13 dicembre 2026

SmartPhoto è un'app per organizzare, visualizzare e modificare foto su Windows. La presente informativa spiega come SmartPhoto tratta i dati dell'utente. In caso di discrepanze tra le versioni nelle diverse lingue, prevale la versione in cinese semplificato.

## In sintesi

- Foto, volti, luoghi e risultati del riconoscimento sono salvati esclusivamente sul PC dell'utente e non vengono caricati.
- Non ci sono account, non vengono raccolte statistiche di utilizzo e non c'è pubblicità.
- SmartPhoto si connette alla rete solo nei casi elencati più avanti in «Funzionalità che usano Internet», e in nessuno di essi vengono inviate le foto dell'utente.

## Dati salvati sul PC dell'utente

Per organizzare e cercare le foto, SmartPhoto salva sul PC dell'utente i seguenti dati:

- L'indice delle foto: posizione dei file, data di scatto, luogo, dimensioni e simili, oltre alle miniature.
- I risultati del riconoscimento: il testo presente nelle foto, i risultati dell'analisi del contenuto, il raggruppamento di volti e animali e i nomi assegnati dall'utente.
- Le azioni dell'utente: preferiti, album, cronologia delle modifiche, impostazioni e simili.

Questi dati sono salvati nella cartella dati di SmartPhoto (che si può aprire da «Impostazioni › Diagnostica»); non vengono scritti nei file delle foto e non sono inclusi quando le foto vengono esportate o condivise. Per la versione installata da Microsoft Store, Windows elimina questa cartella al momento della disinstallazione.

I file delle foto restano nelle cartelle scelte dall'utente. SmartPhoto modifica i file delle foto solo quando l'utente esegue operazioni come modifica, eliminazione o spostamento; le foto eliminate vengono prima spostate in «Eliminati di recente».

**Riconoscimento dei volti**: viene eseguito sul PC dell'utente e può essere disattivato in «Impostazioni › Persone e animali». La disattivazione elimina tutti i dati relativi a volti e animali e i nomi assegnati dall'utente. Le foto dell'album privato non vengono sottoposte a riconoscimento.

**Album privato**: le foto vengono crittografate e salvate nella cartella scelta dall'utente (per impostazione predefinita «Documenti\SmartPhoto Private»). SmartPhoto non salva la password dell'utente; se la password viene dimenticata e non si dispone della chiave di ripristino, nessuno può aprire le foto.

**Backup**: viene scritto solo nella cartella scelta dall'utente stesso.

## Funzionalità che usano Internet

SmartPhoto si connette alla rete nei casi seguenti. Al di fuori di questi, l'organizzazione, il riconoscimento e la modifica avvengono interamente sul PC e non richiedono la connessione di rete.

| Funzionalità | Servizio contattato | Contenuto inviato |
| --- | --- | --- |
| Download dei modelli di IA (Ricerca per contenuto, Ricerca visiva, Ritocco, Ritaglia soggetto, Colorizzazione automatica; quando l'utente attiva la funzionalità o la usa per la prima volta) | Hugging Face (huggingface.co) | Una normale richiesta di download di file. Non vengono inviate foto. |
| Mappa online (viene chiesto alla prima apertura della mappa; può essere disattivata nelle impostazioni) | OpenFreeMap (tiles.openfreemap.org) | L'area della mappa visualizzata. Non vengono inviate né le foto né la loro posizione. |
| Ricevi tramite LocalSend (disattivato per impostazione predefinita) | Dispositivi nella stessa rete locale | I file inviati da altri dispositivi vengono ricevuti solo all'interno della rete locale, senza passare da Internet. |
| Musica da Spotify (solo quando l'utente inserisce il proprio Client ID ed effettua l'accesso) | Spotify (accounts.spotify.com, api.spotify.com) | Le informazioni di accesso sono gestite dalla pagina web di Spotify; SmartPhoto legge i brani delle playlist indicate dall'utente. Le credenziali di accesso sono salvate in Gestione credenziali di Windows. |
| Apertura di pagine web (ad esempio «Visualizza su Wikipedia» nella Ricerca visiva o le pagine delle estensioni di Microsoft Store) | Il sito web aperto dal browser dell'utente | Le pagine vengono aperte dal browser; si applica l'informativa sulla privacy del sito stesso. |

Durante la connessione ai servizi sopra indicati, questi vedono l'indirizzo IP dell'utente e altre informazioni, come per qualsiasi normale richiesta di rete; si applica l'informativa sulla privacy di ciascun servizio.

## Cosa non facciamo

- Non carichiamo foto, dati dei volti o informazioni sulla posizione.
- Non raccogliamo statistiche di utilizzo né segnalazioni di arresto anomalo. Il file crash.log generato in caso di errore è salvato solo sul PC dell'utente; lo vediamo solo se è l'utente stesso a inviarcelo.
- Non mostriamo pubblicità e non condividiamo né vendiamo dati a terzi.

## Microsoft Store

In caso di installazione e aggiornamento tramite Microsoft Store, Microsoft tratta i dati correlati (ad esempio la cronologia di download e acquisti) secondo la propria informativa sulla privacy. SmartPhoto non può accedere a tali dati.

## Minori

SmartPhoto non raccoglie informazioni personali di nessuno, minori compresi.

## Modifiche alla presente informativa

In caso di modifiche alla presente informativa, aggiorneremo questa pagina e la data di entrata in vigore.

## Contatti

Per qualsiasi domanda, inviare un'e-mail a {{ site.support_email }}.

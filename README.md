# entra-id-home-lab 
## Obiettivo 
Imparare le basi della gestione delle identita' con Microsoft Entra ID.
## Ambiente
- Tenant di prova con licenza Entra ID Free

## Esercizio 1: utenti e gruppi
1. Creazione di 3 utenti di prova
2. Creazione del gruppo Team-Vendite
3. Aggiunta di 2 Utenti al gruppo

![Panoramica tenant] (screeshot/27 -tenant-overview.png)

## Cosa ho imparato
- Differenza tra utenti e gruppi
- Perche' i gruppi semplificano i permessi
## Prossimi passi
- Esercizio 2: attivare l'MFA
- Esercizio 3: analizzare i sign-in logs
- Esercizio 4: creare una regola di Conditional Access

## Esercizio 2: MFA con Security Default

### Obiettivo 
Proteggere gli accessi con l'autenticazione a piu' fattori (MFA),
che richiede qualcosa che si sa (password) e qualcosa che si possiede (telefono)

### Come ho fatto
1. Verifica dello stato delle "Security Defaults" del Tenant (Overview, poi Properties)
2.  Primo accesso con l'utente di prova Mario Rossi e cambio della password temporanea
3.  Registrazione di **Microsoft Authenticator** tramite il QR code
4.  Approvazione della notifica di prova dal telefono
5.  Controllo del metodo registrato nella pagina Security info
6.  Verifica del passaggio MFA nei log di accesso

### Screenshot
! [ Security defaults attive ] ( screenshot/ -security- defaults-enabled.png ) 
! [ Richiesta registrazione MFA ] ( screenshot/42.png )
! [ Metodo MFA registrato ] (screenshots/43.png)
! [ Log di accesso ] (screenshot/44.png)

### Problemi incontrati
- **Errore "account does not exist in tenant"**: il mio account Gmail e' un account Microsoft personale, non un utente del tenant,
 quindi non poteva usare la pagina Security info. Ho risolto accedendo con un utente creato dal tenant. ('nome@dominio.onmicorsoft.com').
- **Password rifiutata come troppo comune**: Microsoft blocca le password gia' viste in violazione di dati. Ho scelto una frase lunga e unica.
- **Errore di timeout in registrazione**: la sessione era scaduta. Ho provato in una finestra privata, con una sola scheda aperta.

### Cosa ho imparato
- L'MFA blocca la maggior parte degli attacchi basati su password rubate.
- Le **Security Defaults** attivano le protezioni di base nel livello Free.
- Un account personale Microsoft e un utente del tenant sono identita' diverse.
- Nei **sign-in logs** si vede se e come l'MFA e' stata usata.

### Nota di sicurezza
Il QR code di registrazione non e' stato pubblicato.

## Esercizio 3: analisi dei sign-in logs

### Obiettivo
Leggere i log di accesso per distinguere accessi riusciti, falliti e interrotti.

### Eventi analizzati
- **Password errata (Laura Verdi)**: 2 tentativi in 7 secondi, codice 50126
- **Accessi riusciti (Mario Rossi)**: codice 0, con MFA completata
- **Accesso interrotto (Mario Rossi): codice 50140

### Cosa ho imparato
- Lo Stato e il Codice errore indicano subito cosa e' successo.
- Piu' fallimenti ravvicinati sullo stesso utente sono un indicatore di possibile attacco.
- In questo lab tutti gli eventi arrivano dallo stesso IP perche' li ho generati io.



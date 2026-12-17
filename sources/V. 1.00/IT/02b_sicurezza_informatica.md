(sicurezza-informatica)=
# Sicurezza Informatica

Questa pagina descrive come usare **FlexiVision One** in modo sicuro dal punto di vista informatico: quali comunicazioni utilizza il software, quali ipotesi di utilizzo sono state assunte e cosa devono predisporre l'integratore e l'utente finale.

```{important}
FlexiVision One è un software che comanda il FlexiBowl® e fornisce al robot le coordinate di presa. **Non svolge funzioni di sicurezza.** Arresto di emergenza, ripari e ogni altra funzione di sicurezza della cella devono essere realizzati con dispositivi cablati, indipendenti da FlexiVision One, a cura dell'integratore.
```

## Ipotesi di utilizzo

La valutazione dei rischi di FlexiVision One si basa su queste ipotesi. Se anche una sola non è rispettata, l'utilizzo **non è previsto** e va concordato con ARS Automation.

- FlexiVision One, il FlexiBowl®, la telecamera e il robot sono collegati a una **rete locale di cella**, separata dalla rete aziendale e da Internet.
- Il VisionController si trova in un'area a **accesso fisico controllato**, in cui possono entrare solo persone autorizzate.
- Il VisionController è usato solo per FlexiVision One e per gli strumenti forniti da ARS Automation.
- Le funzioni di arresto di sicurezza della cella sono gestite da circuiti cablati dell'integratore (vedi [Informazioni di Sicurezza](02_informazioni_sicurezza.md)).

## Comunicazioni utilizzate

| Collegamento | Mezzo e porta | Autenticazione del comando |
|---|---|---|
| VisionController ↔ Robot | Ethernet, TCP/IP. Porte predefinite 4001 (FB1), 4002 (FB2), 4003 (FB3), configurabili. Comandi ASCII con terminatore CR | Nessuna. Il software verifica solo che la licenza sia attiva |
| VisionController ↔ FlexiBowl® | Ethernet, TCP/IP, sul server TCP del FlexiBowl® (porta predefinita 8123, vedi manuale FlexiBowl®) | Nessuna |
| VisionController ↔ Telecamera | Ethernet | Vedi documentazione della telecamera |
| Porte USB del VisionController | USB | Vedi [Aggiornamenti e modifiche](#aggiornamenti-e-modifiche) |

% [DA CONFERMARE] modello e protocollo della telecamera (il modello Volvo indica una Cognex, ma il foglio connessioni riporta porte tipiche Hikvision). Verificare anche se esiste un software di accesso remoto installato (BeyondTrust dichiarato nel modello Volvo). Domande D2 e D8.

```{warning}
I comandi ricevuti dalle porte del robot non vengono autenticati e non sono cifrati. Chi può collegarsi a queste porte può inviare comandi a FlexiVision One e, tramite esso, al FlexiBowl®. Per questo motivo la rete di cella **non deve essere raggiungibile** da altri dispositivi, dalla rete aziendale o da Internet.
```

## Cosa deve predisporre l'integratore

1. **Isolare la rete di cella.** Collegare i dispositivi su una rete dedicata, senza connessione alla rete aziendale o a Internet. Se un collegamento esterno è inevitabile, interporre un firewall che consenta solo i collegamenti necessari.
2. **Limitare chi può collegarsi.** Evitare di collegare alla rete di cella PC, PLC o robot non necessari; non lasciare porte di rete libere e accessibili.
3. **Non affidare la sicurezza al software.** Realizzare arresto di emergenza e ripari con circuiti cablati. Nel programma del robot e del PLC prevedere che, dopo un arresto, un riavvio o un'interruzione della comunicazione, la macchina **non ripartano da sole**, ma solo dopo un comando esplicito e il riarmo delle protezioni.
4. **Definire zone di sicurezza nel robot.** Configurare nel controllore del robot aree di lavoro e limiti di movimento, in modo che coordinate errate non portino il robot fuori dall'area ammessa.
5. **Proteggere l'accesso fisico.** Installare il VisionController in un quadro o in un locale chiuso a chiave, in modo che le porte USB e Ethernet non siano accessibili a persone non autorizzate.
6. **Informare gli utilizzatori.** Riportare le indicazioni di questa pagina nelle istruzioni dell'impianto e nell'analisi dei rischi della cella.

## Account e password

FlexiVision One ha tre profili di accesso: **Operator** (livelli 1-3), **Technician** (livello 4) ed **Engineer** (livello 5). Le funzioni abilitate per ciascun profilo sono descritte in [Account Setup](QUICKSTART/SETUP/15c_Account_Setup.md).

- **Sostituire le password predefinite** con password personali alla messa in servizio, prima di collegare il sistema alla cella.
- Assegnare a ciascuna persona il livello **minimo** necessario. Il livello Engineer serve solo per Protocol Setup e Account Setup.
- Il profilo **Technician** si disconnette dopo 5 minuti. Il profilo **Engineer non ha disconnessione automatica**: chiudere sempre la sessione al termine, oppure bloccare il PC.
- Non comunicare le password a persone non autorizzate e non annotarle vicino al VisionController.

% [DA CONFERMARE] procedura per sostituire la password predefinita (Account Setup descrive solo creazione ed eliminazione di account). Azione A01. Dopo la conferma togliere la password predefinita dalla pagina Account Setup. Domanda D8 (logout Engineer) e azione A02.

```{warning}
Le password predefinite sono pubbliche. Un sistema che le usa ancora può essere controllato da chiunque abbia accesso al VisionController.
```

## Backup e ripristino

Il backup contiene la configurazione completa (setup hardware, calibrazioni, modelli e parametri di protocollo). Vedi [BackUp Management](rif_tecnico_specifiche/integrazione_software/07_Backup_management.md).

- Conservare i backup in una posizione con accesso limitato alle sole persone autorizzate.
- Importare **solo backup creati da voi o forniti da ARS Automation**, e di cui conoscete la provenienza.
- Dopo ogni ripristino eseguire le verifiche indicate nella pagina BackUp Management (controllo delle ricette, test di connessione di FlexiBowl® e telecamera, ciclo di prova) **prima di riprendere la produzione**.
- Fare un backup prima di ogni aggiornamento software e di ogni intervento hardware.

```{note}
FlexiVision One non verifica automaticamente l'integrità di un backup. Un file alterato non viene riconosciuto in fase di importazione: per questo la verifica dopo il ripristino è obbligatoria.
```

## Aggiornamenti e modifiche

- Installare **solo software e aggiornamenti forniti da ARS Automation**.
- Non installare altri programmi sul VisionController e non modificare il sistema senza il consenso scritto di ARS Automation (vedi [Modifiche e manomissioni](02_informazioni_sicurezza.md)).
- Non collegare al VisionController chiavette USB o altri supporti di cui non si conosce la provenienza.
- **Expert mode e script VisionPro:** l'uso è riservato a personale tecnico autorizzato.

% [DA CONFERMARE] come arrivano gli aggiornamenti (anche da Internet?) e se il sistema operativo del VisionController viene aggiornato da ARS (domande D2 e D6). Se esiste una politica di patch, riportarla qui con la durata del supporto (azione A22; CRA art. 13 par. 8: almeno 5 anni salvo vita attesa più breve).

## Rischi residui

| Rischio | Cosa può accadere | Misura a carico di integratore e utente |
|---|---|---|
| Comando non autorizzato sulle porte robot | Movimento inatteso del FlexiBowl® o del robot | Rete di cella isolata; arresto di emergenza e ripari cablati; riarmo esplicito dopo ogni arresto |
| Ricetta o backup alterati | Parametri del FlexiBowl® fuori dai valori previsti, con possibile proiezione di pezzi | Backup conservati e importati solo se di provenienza nota; verifica dopo il ripristino; ripari idonei |
| Accesso non autorizzato come Engineer | Modifica di protocollo e account | Password personali; chiusura della sessione; accesso fisico controllato |
| Alterazione tramite porta USB | Software o configurazione modificati | VisionController chiuso a chiave; nessun supporto USB di origine ignota |
| Coordinate errate al robot | Urto o collisione | Zone di sicurezza e limiti di movimento nel controllore del robot |
| Interventi non riconosciuti | Impossibile ricostruire chi ha modificato cosa | Registrare gli interventi nella documentazione dell'impianto |

## Segnalare un problema di sicurezza informatica

Se pensate di aver individuato una vulnerabilità di FlexiVision One o di aver subìto un incidente informatico che coinvolge il sistema, scrivete subito ad ARS Automation, indicando la versione del software e una descrizione di quanto accaduto. I recapiti sono nella pagina [Supporto e Contatti](27_Support.md).

% [DA CONFERMARE] indirizzo dedicato alle segnalazioni di sicurezza e tempi di risposta (azione A22, collegata alla procedura di escalation CRA). Fino a quella data resta valido il recapito del supporto.

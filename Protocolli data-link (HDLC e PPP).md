---
tags: [RetiDiCalcolatori/data-link]
aliases: ["HDLC", "PPP", "LCP", "NCP", "PPPoE", "PPPoA", "MTU"]
---

# 🧩 Protocolli data-link — HDLC e PPP

← [[Reti di Calcolatori|Indice del corso]]

> [!info] Lezione del 26 Novembre
> Dopo aver visto *cosa* deve fare il livello data-link ([[Livello data-link (controllo di flusso, Stop and Wait)]]) e *come* si rilevano gli errori ([[Codici di correzione errori (Reed-Solomon, CRC, LDPC)]]), questa lezione mostra due **protocolli reali** che mettono insieme quei meccanismi: **HDLC** (orientato al bit) e **PPP** (orientato al byte).
>
> Le sezioni marcate **📎 Approfondimento** non sono negli appunti di lezione: servono a contestualizzare.

## Panoramica

| | **HDLC** | **PPP** |
|---|---|---|
| Nome esteso | High-level Data Link Control | Point-to-Point Protocol |
| Origine | IBM (SDLC), poi standardizzato ISO | IETF, RFC 1661 (1994) |
| Orientamento | **al bit** | **al byte** |
| Delimitazione frame | flag `01111110` + **bit stuffing** | flag `0x7E` + **byte stuffing** |
| Rilevazione errori | CRC (FCS) | CRC (checksum da 2 o 4 B) |
| Recupero errori | sì — ARQ con **sliding window** | **no** — solo *detection*, il frame corrotto si scarta |
| Controllo di flusso | sliding window + piggybacking | no (campo Control fisso) |
| Indirizzamento | sì, campo Address significativo | no (Address fisso a `0xFF`) |
| Impiego tipico | modem, fax, reti telefoniche, X.25, sportelli bancomat | accesso a Internet: dial-up, ADSL (PPPoE/PPPoA) |

---

## HDLC — High-level Data Link Control

Protocollo sviluppato da **IBM** (come SDLC) e poi standardizzato. Storicamente impiegato su **modem**, **fax** e **reti telefoniche**; lo usano anche molti **sportelli bancomat**, spesso in varianti proprietarie adattate al caso d'uso.

È il protocollo "completo" per eccellenza: implementa **tutti e tre** i compiti del livello data-link.

### Le funzioni di HDLC

1. **Framing con bit stuffing** — ogni frame è delimitato dal flag `01111110`. Per evitare che lo stesso pattern compaia nei dati, il mittente **inserisce uno `0` dopo ogni sequenza di cinque `1` consecutivi**; il ricevente lo rimuove.
2. **Rilevazione errori con CRC** — il campo FCS (*Frame Check Sequence*) contiene un CRC (CRC-16 o **CRC-32**), vedi [[Codici di correzione errori (Reed-Solomon, CRC, LDPC)|CRC]].
3. **Controllo di flusso e recupero errori** — **sliding window** con **piggybacking** degli ACK (vedi [[Livello data-link (controllo di flusso, Stop and Wait)#Piggybacking|piggybacking]]).
4. **Indirizzamento** — il campo Address permette di indirizzare i frame a una specifica stazione **all'interno del livello data-link** (utile su linee multipunto con una stazione primaria e più secondarie).

> [!example] Bit stuffing
> Dati da inviare: `01111110` (identico al flag!) → dopo cinque `1` consecutivi si inserisce uno `0`:
> ```
> dati:      0 1 1 1 1 1 1 0
> trasmessi: 0 1 1 1 1 1 0 1 0
>                        ↑ bit inserito
> ```
> Così la sequenza `01111110` può comparire sul filo **solo** come flag.

> [!note] 📎 Approfondimento — formato del frame HDLC
> | Flag | Address | Control | Data | FCS | Flag |
> |---|---|---|---|---|---|
> | 8 bit | 8 bit | 8 bit | variabile | 16/32 bit | 8 bit |
>
> Il campo **Control** distingue tre tipi di frame:
> - **I-frame** (*Information*) — trasportano dati; contengono il numero di sequenza `Seq` e il numero `Next` (l'ACK in piggybacking). Con 3 bit di sequenza la finestra arriva a 7 frame.
> - **S-frame** (*Supervisory*) — solo controllo: `RR` (Receive Ready = ACK), `RNR` (Receive Not Ready = stop), `REJ` (Go-Back-N), `SREJ` (Selective Repeat).
> - **U-frame** (*Unnumbered*) — gestione del collegamento (apertura, chiusura, reset).

---

## PPP — Point-to-Point Protocol

Con la diffusione di **Internet** serviva un protocollo data-link semplice per collegare l'host di un utente al router del provider: nasce **PPP**, derivato da HDLC ma **più snello**.

### Il modello punto-a-punto

A livello data-link la comunicazione avviene **solo tra coppie di entità adiacenti**, collegate direttamente. Un collegamento end-to-end verso una risorsa remota è in realtà una **catena di tratte** (*hop*), ognuna gestita dal proprio data-link.

```mermaid
graph LR
    A[Host] -- PPP --> R1[Router ISP] -- link 2 --> R2[Router] -- link 3 --> S[Server]
```

L'impressione che l'host sia "direttamente" collegato alla risorsa è un'**astrazione fornita dai livelli superiori** (rete e trasporto): il data-link conosce solo il proprio vicino.

### Le tre componenti di PPP

| Componente | Ruolo |
|---|---|
| **Framing** | delimita i frame (byte stuffing) e rileva gli errori (CRC) |
| **LCP** — *Link Control Protocol* | apre, configura, testa e chiude il collegamento; negozia le opzioni |
| **NCP** — *Network Control Protocol* | famiglia di protocolli, **uno per ogni protocollo di rete** trasportato (es. **IPCP** per IPv4): configura il livello di rete (es. assegna l'indirizzo IP) |

#### 📎 Approfondimento — le fasi di una connessione PPP

```mermaid
stateDiagram-v2
    [*] --> Dead
    Dead --> Establish: portante rilevata
    Establish --> Authenticate: LCP concordato
    Establish --> Dead: negoziazione fallita
    Authenticate --> Network: autenticazione OK (PAP/CHAP)
    Authenticate --> Terminate: autenticazione fallita
    Network --> Open: NCP configurato
    Open --> Terminate: fine sessione
    Terminate --> Dead: portante persa
```

**LCP** lavora nelle fasi *Establish* e *Terminate*, **NCP** nella fase *Network*; in *Open* transitano i dati (es. pacchetti IP).

### Il frame PPP

PPP è **orientato al byte**: usa il **byte stuffing**, non il bit stuffing.

| Flag | Address | Control | Protocol | Payload | Checksum | Flag |
|---|---|---|---|---|---|---|
| 1 B | 1 B | 1 B | 1–2 B | variabile | 2–4 B | 1 B |
| `01111110` | `11111111` | `00000011` | | default ≤ 1500 B | CRC | `01111110` |

- **Flag** (1 B, `0x7E`) — marca **inizio** e **fine** del frame.
- **Address** (1 B) — sempre `11111111` (otto `1`, "tutte le stazioni"): su un collegamento punto-a-punto non c'è nessuno da distinguere.
- **Control** (1 B) — nato per il controllo di flusso, ma in PPP **non è usato**: valore fisso `00000011` (frame *unnumbered*, senza numeri di sequenza né ACK).
- **Protocol** (1 o 2 B) — indica **quale protocollo** è contenuto nel payload.
- **Payload** (variabile) — interpretato in base al campo Protocol; lunghezza massima di default **1500 B** (negoziabile).
- **Checksum** (2 o 4 B) — **CRC**. Il ricevente può solo **scartare** un frame corrotto: PPP fa **error detection**, **non error recovery**. Il recupero è delegato ai livelli superiori (es. TCP).
- **Flag** (1 B) — chiude il frame.

> [!tip] Perché Address e Control esistono se sono fissi?
> Per **compatibilità con il formato HDLC**. Proprio perché costanti, LCP può negoziarne l'**omissione** (*Address and Control Field Compression*), risparmiando 2 B per frame.

> [!example] 📎 Byte stuffing in PPP
> Si usa il byte di escape `0x7D`. Se nel payload compare un byte speciale, viene sostituito da `0x7D` seguito dal byte originale in XOR con `0x20`:
> | Byte nei dati | Trasmesso come |
> |---|---|
> | `0x7E` (flag) | `0x7D 0x5E` |
> | `0x7D` (escape) | `0x7D 0x5D` |
>
> Il ricevente, quando incontra `0x7D`, lo elimina e fa XOR `0x20` sul byte successivo.

### Il campo Protocol

I valori del campo Protocol si dividono in due famiglie, riconoscibili dal **primo bit**:

| Primo bit | Famiglia | Esempi |
|---|---|---|
| **1** | protocolli di **negoziazione/configurazione** | LCP (`0xC021`), NCP come IPCP (`0x8021`), autenticazione PAP/CHAP |
| **0** | protocolli di **livello rete** (dati veri e propri) | IPv4 (`0x0021`), IPv6 (`0x0057`) |

> [!warning] Attenzione alla classificazione degli NCP
> Negli appunti di lezione la regola è sintetizzata come *"1 → LCP, 0 → NCP"*. Più precisamente: i codici che iniziano con **1** identificano **tutti** i protocolli di configurazione, cioè sia **LCP** sia gli **NCP** (che *configurano* il livello di rete); i codici che iniziano con **0** identificano i **protocolli di rete** che trasportano i dati (IP, …). Il concetto chiave resta: **controllo ↔ dati**.

### I pacchetti LCP

LCP definisce **11 tipi** di pacchetto, raggruppati per funzione:

| Gruppo | Pacchetti | Funzione |
|---|---|---|
| **Configurazione** (4) | Configure-Request, Configure-Ack, Configure-Nak, Configure-Reject | negoziazione dei parametri del collegamento |
| **Terminazione** (2) | Terminate-Request, Terminate-Ack | chiusura del collegamento |
| **Rifiuto** (2) | Code-Reject, Protocol-Reject | segnalano un pacchetto con codice LCP sconosciuto o un protocollo non supportato (connessione non instaurata correttamente / sequenza errata) |
| **Echo** (2) | Echo-Request, Echo-Reply | il ricevente rimanda indietro il contenuto → **verifica e misura della qualità** del collegamento |
| **Test** (1) | Discard-Request | il ricevente lo **scarta senza fare nulla** → primo test della linea, verifica che si riesca a trasmettere e aiuta a rilevare **loop** |

**Negoziazione delle opzioni:**

```mermaid
sequenceDiagram
    participant A as Peer A
    participant B as Peer B
    A->>B: Configure-Request (opzioni proposte)
    alt tutte accettabili
        B-->>A: Configure-Ack
    else valori non accettabili ma opzioni riconosciute
        B-->>A: Configure-Nak (con valori alternativi)
        A->>B: Configure-Request (valori corretti)
        B-->>A: Configure-Ack
    else opzioni non riconosciute/non negoziabili
        B-->>A: Configure-Reject (opzioni rifiutate)
    end
```

- **Configure-Request** — propone una configurazione del canale.
- **Configure-Ack** — accetta **integralmente** la configurazione proposta dal mittente.
- **Configure-Nak** — le opzioni sono riconosciute ma **alcuni valori non vanno bene**; il NAK suggerisce valori alternativi.
- **Configure-Reject** — alcune opzioni **non sono riconosciute o non sono negoziabili**.

Tra le opzioni negoziabili: **lunghezza del Checksum** (2 ↔ 4 B), **compressione del campo Protocol** (2 → 1 B), omissione di Address/Control, **dimensione massima del payload** (MRU), protocollo di autenticazione. Adattando la struttura del frame al collegamento si **riduce l'overhead** e si aumenta l'efficienza.

---

## MTU — Maximum Transmission Unit

> [!abstract] Definizione
> L'**MTU** è la dimensione **massima del payload** che un frame può trasportare. Si può negoziare una dimensione **inferiore**, mai superiore.

**Il compromesso sulla dimensione del frame:**

- **Canale affidabile** (pochi errori) → conviene usare frame lunghi quanto l'MTU: l'header è ammortizzato su più dati → **maggiore efficienza di banda**.
- **Canale rumoroso** (molti errori) → conviene **ridurre** la dimensione dei frame: un frame lungo ha più probabilità di contenere un errore, e un frame scartato costa la ritrasmissione di **tutto** il suo contenuto.

> [!note] 📎 Approfondimento — perché i frame lunghi soffrono il rumore
> Con probabilità di errore sul singolo bit $p$, un frame di $L$ bit arriva integro con probabilità
> $$P_{ok} = (1-p)^L$$
> Con $p = 10^{-5}$: frame da 1000 bit → $P_{ok} \approx 99\%$; frame da 12 000 bit (1500 B) → $P_{ok} \approx 89\%$. Più il canale è rumoroso, più conviene accorciare i frame.

### PPPoE e PPPoA

PPP viene spesso **incapsulato dentro un altro protocollo data-link**, in due varianti principali:

| Variante | Trasporto | Uso |
|---|---|---|
| **PPPoE** — PPP over Ethernet | frame Ethernet | connessioni a banda larga (modem/router ↔ ISP) |
| **PPPoA** — PPP over ATM | celle ATM (AAL5) | **ADSL**, vedi [[DSL, ADSL, VDSL e fibra ottica (FTTC, FTTB, FTTH)]] |

La variante determina **come viene trasportato** il frame data-link. Di conseguenza l'MTU di PPP **non è libero**: è vincolato dall'MTU dei protocolli che lo trasportano lungo tutto il percorso.

> [!example] PPPoE e l'MTU di 1492 B
> Ethernet ha MTU **1500 B**. PPPoE aggiunge un header di **6 B** e PPP il campo Protocol da **2 B**:
> $$1500 - 6 - 2 = \mathbf{1492\ B}$$
> È il valore di MTU tipico delle connessioni PPPoE.

> [!warning] Conclusione della lezione
> L'affermazione *"su un collegamento affidabile basta alzare l'MTU per avere più banda"* **non è vera in generale**: l'MTU di PPP interagisce con quello di **tutti i protocolli che lo incapsulano** lungo il percorso. Un frame più grande di quanto supportato da un livello inferiore deve essere frammentato o viene scartato.

---

## Riepilogo

> [!summary]
> - **HDLC**: orientato al bit, bit stuffing, CRC, sliding window + piggybacking, indirizzamento → data-link **affidabile e completo**.
> - **PPP**: orientato al byte, byte stuffing, CRC **solo per rilevare**; Address e Control fissi (ereditati da HDLC); niente recupero né controllo di flusso.
> - **LCP** gestisce il collegamento (11 pacchetti: 4 config, 2 term, 2 reject, 2 echo, 1 test); **NCP** configura il protocollo di rete trasportato.
> - Campo **Protocol**: primo bit **1** → configurazione, **0** → dati di livello rete.
> - **MTU**: frame lunghi su canali puliti, corti su canali rumorosi — ma sempre entro i limiti imposti dall'incapsulamento (**PPPoE → 1492 B**).

## Collegamenti
- [[Livello data-link (controllo di flusso, Stop and Wait)]] — controllo di flusso, ACK, piggybacking, sliding window
- [[Codici di correzione errori (Reed-Solomon, CRC, LDPC)]] — il CRC usato da HDLC e PPP
- [[DSL, ADSL, VDSL e fibra ottica (FTTC, FTTB, FTTH)]] — dove si usano PPPoE/PPPoA
- [[Dal telefono al modem (modulazione ASK, FSK, PSK, QAM)]] — i modem su cui girava HDLC
- [[Glossario e formulario]]

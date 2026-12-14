<p align="center">
  <img src="assets/banner.jpg" alt="Buildr: gestisci ogni cantiere con precisione" width="100%"/>
</p>

<p align="center">
  <b>Il gestionale con AI per imprese edili e artigiani.</b><br/>
  Cantieri, preventivi, SAL, fatture e subappaltatori in un unico pannello, più un'app per far seguire i lavori ai clienti.
</p>

<p align="center">
  <a href="https://buildr.nexatide.eu"><img src="https://img.shields.io/badge/Sito-buildr.nexatide.eu-0F172A?style=for-the-badge" alt="Sito"/></a>
  <img src="https://img.shields.io/badge/Stato-In_produzione-22c55e?style=for-the-badge" alt="In produzione"/>
  <img src="https://img.shields.io/badge/SaaS-Multi--tenant-334155?style=for-the-badge" alt="SaaS"/>
</p>

<p align="center"><sub>Repository vetrina · il codice sorgente è privato</sub></p>

---

## Il problema

Le piccole imprese edili e i professionisti del settore gestiscono ancora cantieri, preventivi e pagamenti tra fogli Excel, WhatsApp e carta.
**Buildr mette tutto in un unico posto**, pensato per chi lavora in cantiere e non per chi sta in ufficio tutto il giorno.

## Cosa c'è dentro

| Modulo | A cosa serve |
|---|---|
| **Dashboard** | Cantieri attivi, fatturato del mese, importi da incassare, preventivi inviati |
| **Cantieri** | Stato di ogni cantiere in tempo reale |
| **Clienti** | Anagrafica e storico lavori |
| **Preventivi** | Creati a mano **o generati con l'AI** |
| **Stato avanzamento (SAL)** | Avanzamento lavori documentato |
| **Fatture e scadenzario** | Fatturazione e scadenze dei pagamenti sotto controllo |
| **Subappaltatori** | Chi lavora dove, e quando |
| **Richieste** | I nuovi contatti in arrivo |
| **App mobile** | Il cliente segue l'avanzamento del suo cantiere quasi in tempo reale |

## Il cantiere, in tasca

<img src="assets/app-mobile.jpg" alt="App mobile di Buildr: stato, SAL, planimetria, documenti e foto" width="100%"/>

Cinque schermate dalla tab bar: **stato avanzamento** con fasi e to-do, **SAL** da approvare, **planimetria** con note per piano, **documenti e fatture**, **galleria foto** del cantiere.

## Pannello web per l'impresa

<img src="assets/web.jpg" alt="Accesso al pannello web di Buildr" width="100%"/>

## AI dove serve davvero

Il preventivo è il lavoro più lungo per un'impresa: con Buildr si può partire da una **bozza generata dall'AI** e poi rifinirla a mano. L'AI genera anche le bozze dei SAL e legge i documenti di costo.

## Architettura

- **SaaS multi-tenant**: ogni impresa ha i suoi dati separati
- **Pannello web** per l'impresa + **app native iOS e Android** per i clienti
- Database **PostgreSQL** con Prisma, integrazione AI tramite **OpenRouter**

![Next.js](https://img.shields.io/badge/Next.js-0F172A?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-0F172A?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0F172A?style=flat-square&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-0F172A?style=flat-square&logo=prisma&logoColor=white)
![Swift](https://img.shields.io/badge/Swift-0F172A?style=flat-square&logo=swift&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-0F172A?style=flat-square&logo=kotlin&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter-AI-334155?style=flat-square)

---

<p align="center"><sub>Progettato e sviluppato da <a href="https://github.com/Thomas5624">Thomas Terrana</a> · <a href="https://nexatide.eu">Nexatide</a></sub></p>

# midnight-appshop — Prosjektkontekst for AI-assistert arbeid

Les denne FØR du gjør noe som helst i repoet. Se `README.md` for produktvisjonen
("Yield-Financed Utility with Zero-Knowledge Privacy").

## 1. Hva er dette prosjektet?

En Cardano/Midnight-basert, personvern-fokusert app-markedsplass. I stedet for kontant
abonnement staker brukeren ADA til en spesifikk pool; blokk-belønningene splittes
algoritmisk mellom utvikler/SaaS-operatør/IaaS-leverandør (Seize it AS)/bruker. ZK-bevis
(Midnight) lar brukeren bevise stake-berettigelse UTEN å avsløre lommebok/identitet.
**PUBLIC repo** — `github.com/SeizeitAS/midnight-appshop`.

## 2. Arkitektur: to fysisk separate noder

```
[dell_server]  Apache + MariaDB — storefront, sesjoner, billing_ledger, business20_api.php
       │  Sikker HTTPS/API over LAN
       ▼
[shaun3_node]  Isolert Ubuntu-node — kobler mot Midnight Preprod-testnet, kjører Compact
               ZK-kretser (contract.compact)
```

- `dell_server/` — kjører på samme `dell`-server (192.168.6.6) som Business 20.
- `shaun3_node/` — egen, hardnet host, kjører Express (`server.js`, port 3000). Dette
  repoet trenger IKKE SSH-tilgang til shaun3 for vanlig arbeid på dell_server-siden.
- **Status: Preprod TESTNET, ikke mainnet.** DUST-beløp i koden er eksplisitt "Simulated" —
  dette er en fungerende PROTOTYPE, ikke live-penger-produksjon ennå.

## 3. KRITISK SIKKERHETSHISTORIKK — les før du rører `dell_server/`

**08.07.2026: reelt, bekreftet credential-lekkasje funnet og rettet.**
`dell_server/business20_api.php` hadde hardkodet API-nøkkel (`MidnightSafe2026_BusinessToken`)
og MariaDB-passord (`Appshop_Admin`/`MidnightSafe2026!`) DIREKTE i kildekoden — committet OG
pushet til denne PUBLIC repoen siden "Initial commit". Bekreftet faktisk eksponert (repoet
er public, verifisert via `GET api.github.com/repos/SeizeitAS/midnight-appshop` → 200).

**Rettet:**
- Koden lastes nå fra `.env` (gitignored) via samme `lastEnv()`-mønster som
  `business20`/`assetprice` bruker — filen selv inneholder ALDRI et ekte secret lenger.
- Ny, generell MySQL-bruker `sisoft`@`localhost` opprettet (ALL PRIVILEGES på
  `business20_v1`, `assetprice`, `sisoft_midnight_appshop`) — erstatter `Appshop_Admin` for
  dette repoet spesifikt. `Appshop_Admin` fikk et nytt, ubrukt kastepassord (nøytralisert,
  ikke slettet — kan være i bruk andre steder).
- Ny API-nøkkel generert, den gamle avvist og bekreftet ikke lenger fungerende.
- **IKKE gjort:** git-historikk (4 commits, `533954a` inneholder fortsatt de GAMLE,
  nå-roterte verdiene i klartekst om noen sjekker ut den commiten). Lav akutt risiko siden
  verdiene er rotert/ugyldige, men vurder `git filter-repo` + force-push hvis fullstendig
  opprydding ønskes.

**Reglene herfra (gjelder ALL kode i dette repoet):**
- ALDRI hardkod credentials/nøkler i en fil som skal committes, selv om du tror den er
  gitignored — bruk `.env` + committet `.env.example` med placeholders.
- FØR commit: sjekk `git status` nøye for at ingen `.env`-fil er i staged-lista.
- `verify.php` (allerede korrekt gitignored siden starten) er IKKE der secrets skal ligge
  fremover heller — samme `.env`-mønster bør brukes der også ved neste større endring
  (`verify.example.php` har fortsatt `root`/tomt passord som eksempel — bytt det ut til
  `.env`-basert lasting samtidig som noen uansett jobber i den filen).
- Rotering av EN LIVE credential (endre et faktisk passord) krever eksplisitt
  brukerbekreftelse for AKKURAT den handlingen — ikke anta autorisasjon fra en generell
  "fiks sikkerhet"-instruks. Generer ALDRI et nytt secret og print det til stdout/tool-
  output — skriv det direkte til gitignored filer i én atomisk server-side operasjon.

## 4. Filstruktur

```
~/midnight-appshop/
├── CLAUDE.md              # Denne filen (IKKE i git)
├── README.md              # Produktvisjon, 4-veis yield-splitting, deployment-instruks
├── .gitignore              # dell_server/verify.php, dell_server/.env(.* unntatt .example)
├── database/
│   └── schema.sql          # apps, billing_ledger, app_access m.fl.
├── dell_server/
│   ├── business20_api.php  # Synker billing_ledger mot Business 20 (Modul 5) - .env-basert
│   ├── .env / .env.example # DB_HOST/DB_NAME/DB_USER/DB_PASS/BUSINESS20_API_KEY
│   ├── verify.php           # GITIGNORED - ekte ZK-verifiseringsendepunkt (mock_proof i dag)
│   ├── verify.example.php   # Committet mal
│   └── index.html
└── shaun3_node/
    ├── server.js            # Express, port 3000, /api/verify-stake
    └── src/contract.compact # Midnight Compact ZK-smartkontrakt
```

## 5. Beslektede sibling-prosjekter og fremtidig retning

- **`~/business20/`** (`github.com/SeizeitAS/business20-kryptoforvaltning`, PRIVAT) — Modul 5
  Kryptoforvaltning. `business20_api.php` her synker (foreløpig konseptuelt/ikke fullt
  koblet) mot dette. Se `~/business20/CLAUDE.md`.
- **`~/assetprice/`** (`github.com/SeizeitAS/assetprice`, blir PUBLIC) — utskilt prisdatabase.
  **Vurdering 08.07.2026 (se `~/assetprice/docs/SCRUM.md` for detalj):** assetprice er en
  naturlig fremtidig dApp i denne appshop-en:
  - **Tilgangsstyring:** kan gjenbruke EKSISTERENDE stake→ZK-bevis→`app_access`-flyt
    nesten direkte (lav innsats — mest konfigurasjon, ikke ny arkitektur).
  - **Betaling for forbruk:** eksisterende modell er FLAT 30-dagers abonnement
    (`monthly_cost_nok` splittet 70/20/DUST), ikke ekte per-forespørsel-metering. Anbefalt
    å starte med flat-modellen (bevist mønster) fremfor å bygge ekte DUST-per-kall-metering
    fra bunnen (ingen eksisterende referanse for det i dette repoet ennå).
  - **Prisintegritet (bekrefte at prisene er korrekte):** IKKE dekket av eksisterende
    ZK-bevis (de verifiserer stake-berettigelse, ikke datakorrekthet). Foreslått løsning:
    Merkle-rot over prisbatcher forankret på KJEDEN (Cardano mainchain enklere enn Midnight
    her, siden prisdata bør være OFFENTLIG synlig — ZK-privacy er ikke poenget for dette
    spesifikke behovet). `business20_v1` har en dormant `MerkleForankring`/
    `MerkleForankringDokument`-skjema (fra en tidligere, ubygget idé, P73) som kan gjenbrukes.

# GymFlow — Codexin pysyvät toimintaohjeet

## Ennen toteutusta

Lue `docs/GYMFLOW_CONTEXT.md` (tekninen master), `README.md`, `package.json`, `docs/GYMFLOW_DEVELOPMENT_LOG.md`, `docs/GYMFLOW_THESIS_NOTES.md` ja [agenttityönkulku](docs/GYMFLOW_AGENT_WORKFLOW.md). Tarkista repository, haara, lähtörevision tunniste ja `git status`. Säilytä olemassa olevat muutokset. Raportoi odottamaton lähtötilanne ennen jatkamista.

## Projektin periaatteet

GymFlow on mobile-first, offline-first workout diary / training dashboard. Visuaalinen suunta on premium minimal, SAP Light Beige / FleetFlow Light -henkinen. Offline-first on suunnitteluperiaate; PWA-valmius ei yksin todista testattua offline-toimintaa.

GymFlow ei ole sosiaalinen fitness-sovellus, kalorilaskuri, AI-valmentaja, Excel-klooni eikä geneerinen harjoituslomake.

## Pakolliset arkkitehtuurisäännöt

- Älä rakenna sovellusta kiinteän Day 1–4 -logiikan ympärille. Käytä geneeristä `workoutDays`-mallia; nelipäiväinen demo ei rajoita mallia.
- `workoutSession` tarkoittaa yhtä treenitapahtumaa, ei kalenteripäivää. Tue useita sessioita samana kalenteripäivänä.
- Saved sessions ovat Historyn ja Progressin source of truth.
- Säilytä vanhan tallennetun datan yhteensopivuus, myös puuttuvien kenttien käsittely.
- Workout-level duration ja exercise-level duration ovat erillisiä käsitteitä. Älä yhdistä session juuren `durationMinutes`-kenttää ja `activeDraft.exercises[].durationMinutes`-kenttää.

## Suojattavat toiminnallisuudet

Älä riko reps-first parseria, `{ reps, weight }` -settirakennetta, set-by-set editoria, autosavea, active draft restorea, completed-session savea tai Historyn lukua. Säilytä warmup-logiikka, targeted warmup multi-card -logiikka, duration-mallit, `imageKey`-mapping, mobile-first layout ja bottom navigation safe-area -toiminta.

Älä muuta localStorage key -nimiä:

- `gymflow_user_profile`
- `gymflow_program`
- `gymflow_exercises`
- `gymflow_sessions`
- `gymflow_settings`
- `gymflow_active_draft`

SAFE-1–SAFE-4B suojaavat luonnoksia, tallennusta, demopalautusta ja useita ikkunoita. Säilytä DUR-1B: liikkeen oletus 10 min, 5–30 min, 1 min askel, presetit 5/10/15/20/25/30. Treenin erillinen oletus 45 min, presetit 30/45/60/75/90/105/120. Vanha 5 min askel / 60 min yläraja on syrjäytetty.

## Työskentelysäännöt

- Noudata käyttäjän hyväksymää tehtäväkohtaista scopea ja hyväksymiskriteerejä.
- Tee pieniä, turvallisia ja testattavia muutoksia. Älä laajenna tehtävää oma-aloitteisesti.
- Älä tee arkkitehtuurimuutoksia ilman hyväksyntää tai muuta datamallia ilman erillistä hyväksyntää.
- Älä käsittele dokumentoituja tulevia ominaisuuksia jo toteutettuina.
- Älä lisää salaisuuksia tai tunnuksia repositoryyn.
- Älä väitä testejä suoritetuiksi ilman todellista ajoa. Älä väitä manuaalista selain- tai mobiilitestausta tehdyksi, ellei sitä ole tehty.
- Controller-tarkistus ei korvaa käyttäjän päätöstä. Yhdistä muutokset vasta käyttäjän hyväksynnän jälkeen; älä tee automaattista mergeä tai pushia `main`-haaraan.

## Testaus

Tavallisissa koodimuutoksissa suorita `npm run build` ja `npm run lint`.
Exercise image / exercise bank / image mapping -muutoksissa suorita lisäksi `npm run audit:images`.
Dokumentaatiomuutoksissa suorita `git diff --check` ja tarkista myös uusien, vielä untracked-tiedostojen sisältö ja whitespace.

Raportoi todelliset tulokset ja merkitykselliset varoitukset. Merkitse ajamatta jätetyt tarkistukset ja syy; historiallinen läpäisy ei ole nykyisen muutoksen testitulos.

## Dokumentointi ja luovutus

Päivitä jokaisen toteutusvaiheen jälkeen `docs/GYMFLOW_CONTEXT.md`: step number/name, summary, changed files, key decisions, tests, build/lint/audit results ja next recommended step. Päivitä kehityslokia ja opinnäytetyön muistiinpanoja, kun muutos liittyy niiden sisältöön. Älä poista aiempaa kehityshistoriaa.

Luovuta muutokset, testievidenssi, riskit ja avoimet asiat Controller-roolin tarkistukseen ja sen jälkeen käyttäjälle. Jos testi epäonnistuu, scope ylittyy tai tietojen yhteensopivuus vaarantuu, palauta työ korjattavaksi hyväksytyn scopen sisällä tai käyttäjän päätettäväksi, jos tarvitaan uusi rajaus.

## GF-BASE-001 jälkeen sovellettava työnkulku

Lue ensin tämä tiedosto ja [tekninen master](docs/GYMFLOW_CONTEXT.md), sitten [päätökset](docs/GYMFLOW_DECISIONS.md), [roadmap](docs/GYMFLOW_ROADMAP.md), [työnkulku](docs/GYMFLOW_AGENT_WORKFLOW.md) ja [varmennus](docs/GYMFLOW_AGENT_VERIFICATION.md). Tarkista README, pakettimääritykset, kehitysloki, tutkimusmuistiinpanot ja tehtävän kannalta olennaiset lähteet. Varmenna origin, hae main, tarkista lähtörevisio, olemassa oleva työ ja päällekkäiset haarat/PR:t. Käytä tehtävähaaraa ja säilytä käyttäjän muutokset.

Hyväksytty tavoite on Controller sekä Product / UX, Architecture, Implementation, QA / Test, Reviewer ja Documentation. Controller valitsee tehtävän roolit käyttäjän hyväksymässä rajauksessa. Käytä enintään kolmea rinnakkaista aliagenttia, delegointisyvyyttä yksi, yhtä tuotantokoodin kirjoittajaa ja kahta automaattista korjauskierrosta. Loogiset oikeudet ja toteutuneet sandbox-oikeudet varmennetaan erikseen. Natiivimääritykset ja runtime ovat vielä varmentamatta. Jos vaadittu natiiviagentti ei käynnisty, tila on BLOCKED. Hiljainen korvaaminen on kielletty. GF-BASE-001:n yhden toimijan poikkeus koskee vain tätä tehtävää.

Pyydä omistajan hyväksyntä scopen laajentamiseen, hyväksymättömiin arkkitehtuuri-, datamalli- ja riippuvuusmuutoksiin, tuhoaviin dataoperaatioihin, mergeen ja tuotantoonvientiin. Controller voi hyväksytyssä tehtävässä luoda haaran, tarkistaa, commitoida, pushata tehtävähaaran ja avata PR:n. Älä force-pushaa, kirjoita jaettua historiaa uusiksi tai pushaa suoraan mainiin. Säilytä omistajan merge-päätös.

Kirjaa toteutunut ympäristö, natiiviagenttien käynnistykset, testit ja rajoitteet. Erota historiallinen raportti, nykyinen varmennus ja suunnitelma. Ilmoita ajamatta jätetyt tarkistukset. Suunniteltu CI ja unified npm test eivät ole nykyisiä komentoja. Päivitä dokumentit niiden omistajuuden mukaan ja arvioi tutkimusrelevanssi jokaisessa olennaisessa tehtävässä. Jätä tuntemattomat mittarit tyhjiksi, merkitse itsekatselmointi ja käytä synteettistä testidataa. Pidä tunnukset, salaisuudet, tunnistettavat käyttäjätiedot ja luottamuksellinen tutkimusaineisto poissa reposta.

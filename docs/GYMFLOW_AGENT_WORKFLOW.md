# GymFlow — Agent-assisted Development Workflow

## Approved target workflow

Native configuration and runtime execution remain planned and unverified. GF-BASE-001 alone has explicit approval for one Codex actor to perform the responsibilities sequentially. Report that exception, zero launched agents and self-review in the task and research records. Any future single-actor fallback requires explicit approval.

| Role | Responsibilities | Logical write policy |
| --- | --- | --- |
| Controller | Verify repository, plan, select/delegate roles, enforce scope, coordinate gates, review, Git and report to owner | Coordination, read access and Git operations |
| Product / UX | Requirements, journeys, mobile usability, accessibility, shared design, MUI/MD3 | Read-only planning |
| Architecture | Domain, compatibility, storage, integrations, security and technical risk | Read-only planning |
| Implementation | Approved production code, fixes, refactoring and authorized tests | Approved production and test code |
| QA / Test | Plan and run regressions, failure, browser and mobile tests | Approved test code |
| Reviewer | Review actual diff, scope, quality, architecture, data integrity, security and regressions | Read-only |
| Documentation | Technical documents, history, decisions, tests and thesis evidence | Approved documentation only |

1. Controller checks fetch, branch, revision, status, scope and acceptance criteria. It may run Product / UX and Architecture in parallel where needed.
2. Controller delegates at depth one and runs at most three subagents concurrently. Use one production-code writer and prevent conflicting edits. Verify actual sandbox enforcement separately.
3. QA and Reviewer may run in parallel after implementation and return reproducible evidence, findings by severity and limitations. Controller may order two automatic in-scope correction rounds. Escalate unresolved issues before another round.
4. Documentation follows verified implementation and review, checks affected authoritative documents and records research relevance and evidence limitations.
5. Controller checks diff, acceptance, tests, security, scope and documentation. Report READY, FIX REQUIRED, BLOCKED, REJECTED or NEEDS DECISION. A required native launch failure is BLOCKED. Report it and obtain explicit fallback approval before any substitution.
6. In approved scope, Controller may branch, implement, test, correct, document, commit, push that branch and open a PR. Scope expansion, architecture/model/dependency changes outside approval, destructive data operations, merge and production deployment require separate owner approval. Preserve human merge control and keep auto-merge disabled on the task PR.

Phone workflow covers planning, initiation, Cloud execution, monitoring, PR/CI review, corrections, approval and failure recovery. Record device and environment, unsupported steps and desktop fallback. Verify native support and settings in GF-AGENT-002A, complete static verification, then collect separate CLI, VS Code, Cloud and phone evidence using the [verification framework](GYMFLOW_AGENT_VERIFICATION.md).

## Historical OP-001 baseline

The preserved section below records the original logical-role workflow. Its planning sequence and operating policy are superseded by the approved target above and the [current roadmap](GYMFLOW_ROADMAP.md).

Päivä: 2026-11-15 / OP-001. Lähtöbaseline: OP-000, `fbf4dfa`.

## Tarkoitus ja tila

Käyttäjä ja ChatGPT suunnittelevat, Codex toteuttaa ja Controller-roolin mukainen tarkistus arvioi työn ennen käyttäjän hyväksyntää. Tämä dokumentti ja juuren [AGENTS.md](../AGENTS.md) määrittävät kehitystyönkulun. Tekninen master on [GYMFLOW_CONTEXT.md](GYMFLOW_CONTEXT.md); evidenssi kirjataan [kehityslokiin](GYMFLOW_DEVELOPMENT_LOG.md) ja menetelmän arviointi [opinnäytetyömuistiinpanoihin](GYMFLOW_THESIS_NOTES.md).

Kuusi roolia ovat aluksi **loogisia vastuualueita**, eivät kuusi itsenäisesti toimivaa agenttia. Sama toimija voi hoitaa niitä peräkkäin; raportoi todellinen toteutustapa. OP-001 ei rakenna automaattista orkestrointia, uusia työkaluja tai ohjelmakoodia. Controller-arvio samalta toteuttajalta on itsearviointia, ei riippumaton tarkastus.

## Kuusi roolia ja luovutukset

| Rooli | Vastuu | Luovutettava aineisto |
| --- | --- | --- |
| Product / UX Agent | Vaatimukset, käyttäjäpolut ja mobiilikäytettävyys. | Tavoite, rajatut käyttäjätilanteet, hyväksymiskriteerit ja avoimet UX-kysymykset. |
| Architecture Agent | Tietomalli, yhteensopivuus, tekniset rajaukset ja riskit. | Domain- ja datarajat, regressioriskit sekä erillistä hyväksyntää edellyttävät päätökset. |
| Implementation Agent | Hyväksytyn scopen mukaiset koodimuutokset; dokumentaatiovaiheessa vain sallitut dokumentit. | Rajattu diff, muuttuneet tiedostot, päätökset ja poikkeamat QA:lle. |
| QA / Test Agent | Soveltuvien testien suoritus, regressioriskit ja testiraportointi. | Todelliset komennot ja tulokset, varoitukset, tekemättä jääneet testit syineen ja manuaalisen QA:n tila. |
| Documentation Agent | Master-konteksti, kehitysloki ja opinnäytetyön dokumentaatio. | Päivitetty nykytila, historia, päätösperustelut ja evidenssin rajat. |
| Controller Agent | Scopen, raporttien, testitulosten, domain-sääntöjen ja dokumentaation tarkistus; hyväksyntää vaativien poikkeamien tunnistus. | Perusteltu arvio, löydökset, korjaustarpeet, riskit ja käyttäjän päätettävät asiat. |

OP-000:n Planner/Implementer/QA/Reviewer/Controller/Documentation-suunnitelma säilyy historiana. OP-001 täsmentää sen yllä olevaksi jaoksi: suunnittelu jakautuu Product / UX- ja Architecture-vastuisiin, ja review sisältyy Architecture-, QA- ja Controller-tarkistuksiin.

## Työnkulku ja hyväksyntäportit

1. Käyttäjä ja ChatGPT määrittelevät tehtävän Product / UX- ja Architecture-näkökulmista.
2. Scope, sallitut tiedostot, rajaukset ja hyväksymiskriteerit sovitaan. Kirjataan tietomalli- ja yhteensopivuusriskit.
3. Käyttäjä hyväksyy toteutuksen. Jo annettu tehtäväkohtainen toteutuslupa riittää sovittuun scopeen.
4. Codex tarkistaa repositoryn, haaran, työpuun ja ohjeet sekä tekee muutokset eristetyssä työympäristössä / tehtävähaarassa. Olemassa olevat muutokset säilytetään.
5. Codex suorittaa soveltuvat testit AGENTS.md:n mukaan ja Documentation-vastuu päivittää dokumentit todellisten tulosten perusteella.
6. Controller-roolin mukainen tarkistus arvioi diffin, scopen, testit, riskit ja dokumentaation ennen käyttäjälle luovutusta.
7. Käyttäjä tarkistaa tuloksen ja päättää hyväksynnästä tai korjaustarpeesta.
8. Muutokset yhdistetään vasta käyttäjän hyväksynnän jälkeen. Hyväksyntä tai julkaisu ei synny automaattisesti Controllerin arviosta.

Jos testi epäonnistuu, muutos ylittää scopen tai tietojen yhteensopivuus vaarantuu, työ palautetaan korjattavaksi. Scopen, arkkitehtuurin tai datamallin laajennus vaatii käyttäjän päätöksen ennen toteutusta. Tunnettua epäonnistumista ei ohiteta merkitsemällä vaihe valmiiksi.

## Controllerin tarkistus ja rajat

Tarkista hyväksytty tehtävä vastaan todellinen diff ja kaikki uudet tiedostot; varmista sallitut tiedostot, säilynyt historia, domain-säännöt ja vanhan datan yhteensopivuus. Tarkista testien todelliset tulokset, tekemättä jääneiden testien perustelut, dokumenttien ajantasaisuus sekä suunnitellun ja toteutetun ero. Kirjaa löydökset ja jäljelle jäävät riskit.

- `APPROVE`: tarkistettu tulos täyttää tehtävän kriteerit ja voidaan luovuttaa käyttäjälle.
- `FIX REQUIRED`: korjattavia puutteita; uusi tarkistus korjausten jälkeen.
- `REJECT`: tulos ei vastaa hyväksyttyä tehtävää tai vaatii uuden rajauksen.

Controller ei saa ohittaa käyttäjän päätösvaltaa, hyväksyä itse laajennettua scopea, muuttaa arkkitehtuuria/datamallia ilman lupaa tai yhdistää/julkaista muutoksia oman arvionsa perusteella. `APPROVE` tarkoittaa tarkistussuositusta, ei käyttäjän hyväksyntää. Arvio ei itsessään todista testien suoritusta.

Luovutusraportti sisältää stepin ja lähtörevision, toteutustilan, muuttuneet tiedostot, päätökset, ajetut testit tuloksineen, ajamatta jätetyt tarkistukset, Controllerin perustelut, riskit, avoimet kysymykset, käyttäjän päätöksen tilan ja seuraavan suosituksen. Älä kirjaa odottavaa käyttäjän päätöstä hyväksytyksi.

## Puhelinohjattu kehitys — suunniteltu, ei kokonaisuutena validoitu

Tavoite: ChatGPT mobiilissa → Codex Cloud → GitHub-muutokset / PR → tarkistus → käyttäjän hyväksyntä. Puhelimella ohjaamisen toimivuutta, käytettävyyttä tai koko ketjun onnistumista ei ole vielä osoitettu.

| Testi | Tavoite ja myöhemmin kerättävä evidenssi | Tila |
| --- | --- | --- |
| MOBILE-0 | Cloud-yhteyden ja ohjeiden lukemisen smoke test: varmista oikea repo/haara, AGENTS.md ja master-kontekstin lukeminen; kirjaa laite, toteutuneet toimet, havaittu tulos ja mahdolliset esteet. | Ei suoritettu. |
| MOBILE-1 | Ensimmäinen puhelimella ohjattu pieni kehitystehtävä: erikseen hyväksytty scope, diff / PR, soveltuvat testit, Controller-tarkistus ja käyttäjän päätös; kirjaa koko ketjun havainnot. | Ei suoritettu; erillinen hyväksyttävä tehtävä MOBILE-0:n jälkeen. |

OP-001:n dokumenttien laatiminen Cloudissa ei yksin ole MOBILE-0:n tai MOBILE-1:n läpäisy. Näitä testejä ei aloiteta tässä vaiheessa.

## Roadmap

1. OP-000 — Thesis baseline consolidation — valmis, `main`-commit `fbf4dfa`.
2. OP-001 — Agent-assisted development baseline — tämän dokumentaatiovaiheen toteutus; käyttäjän hyväksyntä erikseen.
3. TS-0…TS-4 — hallittu TypeScript-migraatio.
4. OP-002 — Garmin/Python POC.
5. ARCH-1 — tuotantoarkkitehtuuri.
6. AUTH-x — kirjautuminen ja käyttäjäkohtainen data.
7. GARMIN-x — varsinainen GymFlow Garmin -integraatio.

MOBILE-0 ja MOBILE-1 ovat OP-001:n jälkeisiä työnkulun validointitestejä. Ne eivät muuta varsinaisen tuotearkkitehtuurin hyväksyttyä etenemisjärjestystä. OP-001 ei aloita migraatiota, Garmin-integraatiota, autentikointia tai backend-kehitystä.

## Opinnäytetyön menetelmä ja evidenssi

Agenttiavusteinen kehitys kuvataan case-projektin kehitysmenetelmänä: tehtävän rajaus, loogiset vastuut, toteutus, testaus, Controller-tarkistus ja ihmisen päätös muodostavat dokumentoitavan ketjun.

Erota suunniteltu toimintamalli, toteutettu tekninen ratkaisu, käytännössä testattu toiminta ja havaitut tulokset. OP-001:n toteutettu ratkaisu on dokumentoitu prosessi ja pysyvät ohjeet; agenttien orkestrointia ei toteuteta. Käytännössä tarkistetaan dokumenttidiff ja hyväksymiskriteerit. Tämä ei osoita puhelinohjauksen toimivuutta, tuottavuushyötyä tai regressioiden vähenemistä.

Kerää myöhemmistä kokeista tehtäväkohtainen scope, diff / PR, testiraportti, Controllerin löydökset, korjauskierrokset, ihmisen interventiot ja päätös. Mittarit edellyttävät ennalta sovittua mittaustapaa ja todellista aineistoa. Älä keksi testituloksia, mittareita tai tutkimushavaintoja.

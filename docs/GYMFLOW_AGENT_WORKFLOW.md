# GymFlow — Agent-assisted Development Workflow

## Projektiorganisaatio

**Product Owner (käyttäjä)** omistaa tuotevision ja toiminnalliset vaatimukset. Hän hyväksyy UX- ja UI-ratkaisut ja merkittävät arkkitehtuuripäätökset, päättää olennaisesta priorisoinnista, valtuuttaa tehtävät ja hyväksyy lopputuloksen. Hän tekee jokaisen PR:n yhdistämispäätöksen.

**Product & Architecture Advisor (ChatGPT)** tukee tuotesuunnittelua ja valmistaa vaatimukset, UX- ja UI-ratkaisut, arkkitehtuurivaihtoehdot, kehitystehtävät ja hyväksymiskriteerit. Se katselmoi toteutusraportit ja tukee Product Ownerin päätöksentekoa. Advisor toimii Codexin aliagenttiorganisaation ulkopuolella.

**Project Manager / Controller (Codex-pääistunto)** ylläpitää varmennettua repository- ja projektitilannekuvaa, tiekarttaa ja backlogia. Se luokittelee tehtävät, valitsee agentit, ratkaisee työjärjestyksen, riippuvuudet ja tiedostovastuut, koordinoi hyväksyttyä toteutusta sekä vastaa laadunvarmistuksesta, hyväksymiskriteerien todentamisesta, dokumentaation ajantasaisuudesta, Git-työnkulusta, PR:stä ja toteutusraportista. Controller toimii pääistunnossa. Viisi rekisteröityä roolia ovat alla.

Controller voi hyväksytyssä rajauksessa valita teknisen toteutustavan hyväksytyn arkkitehtuurin puitteissa, ajoittaa työn, koordinoida rinnakkaisia lukutehtäviä, palauttaa löydökset korjattaviksi, ylläpitää backlogia ja luoda tehtävähaaran, commitit sekä PR:n ympäristön sallimissa rajoissa. Product Ownerin erillinen hyväksyntä tarvitaan rajauksen ulkopuoliseen toiminnallisuuteen tai merkittävään laajennukseen, olennaiseen arkkitehtuuri- tai tietomallimuutokseen, hyväksytyn suunnitteluratkaisun tai olennaisen kehitysjärjestyksen muuttamiseen, hyväksymättömiin riippuvuuksiin, tuhoaviin dataoperaatioihin, ulkoisiin integraatioihin, käyttöönottoon, maksullisiin palveluihin ja PR:n yhdistämiseen.

## Erikoistuneet agentit

| Rooli | Vastuu ja luovutus | Tiedostoraja |
| --- | --- | --- |
| [planner](../.codex/agents/planner.toml) | Rajattu suunnitelma nykyisestä toteutuksesta ja päätöksistä. Raportoi tiedostot, riippuvuudet, riskit, avoimet päätökset ja testit. | Vain luku. |
| [implementer](../.codex/agents/implementer.toml) | Hyväksytty toteutus ja testit. Raportoi muuttuneet tiedostot, todelliset tarkistustulokset ja esteet. | Vain Controllerin osoittamat tiedostot. Oma tarkistus on itsearviointia. |
| [qa](../.codex/agents/qa.toml) | Riippumaton kriteeri-, regressio-, virhe- ja reunatapaustarkistus. Tarvittaessa mobiili, saavutettavuus, offline-käyttö ja tietojen eheys. Raportoi todelliset ajot ja puutteet. | Väliaikaiset testiartefaktit sallitaan. Palauta korjaustarpeet Controllerille. |
| [reviewer](../.codex/agents/reviewer.toml) | Riippumaton katselmus lopullisesta diffistä. Raportoi rajaus-, laatu-, arkkitehtuuri-, tietoturva-, tietosuoja- ja regressiolöydökset vakavuuksineen. | Vain luku. Oma tarkistus on itsearviointia. |
| [documentation](../.codex/agents/documentation.toml) | Päivittää lähdedokumentit, päätökset, kontekstin, tiekartan, backlogin ja todentamishistorian tehtävän mukaan. | Vain nimetyt dokumentit. Kirjaa todennetut tulokset ja omistajan hyväksymät päätökset. |

Aliagentit raportoivat Controllerille. Delegointi ja Git-julkaisutoimet kuuluvat yksin Controllerille. Pidä yhteisessä työpuussa yksi kirjoittaja kerrallaan, enintään kolme samanaikaista aliagenttia ja delegointisyvyys yksi. Tarkista tiedostovastuu ennen kirjoitusvuoron vaihtumista. Rooliohjeet määrittävät loogiset vastuut. Ympäristön sandbox ja käyttöoikeudet määrittävät tekniset oikeudet.

## S/M/L-tehtäväluokitus

| Luokka | Milloin | Oletustyönkulku |
| --- | --- | --- |
| S | Rajattu, vähäriskinen komponentti, bugikorjaus, teksti- tai dokumenttimuutos. | Controller → Implementer → riippumaton QA/Reviewer → PR. Planner tarpeen mukaan. Yksi riippumaton tarkistaja voi hoitaa molemmat vastuut riskin salliessa. Controller voi tehdä lyhyen dokumenttipäivityksen. |
| M | Tavallinen toiminnallisuus tai usean tiedoston muutos, esimerkiksi treeninäkymä, ohjelmahallinta, historia, kehitysnäkymä tai teemoitus. | Controller → Planner → Implementer → tarvittaessa Documentation → erilliset riippumattomat QA ja Reviewer → PR. |
| L | Laaja tai korkean riskin muutos, esimerkiksi tietomigraatio, tallennus, merkittävä offline/PWA-, tietoturva-, riippuvuus- tai ympäristömuutos. | Käytä kaikkia viittä roolia. Documentation on pakollinen. QA ja Reviewer toimivat erillisinä riippumattomina agentteina. |

Kirjaa luokan ja roolivalinnan syyt. Laajenna tarkistuksia riskin mukaan myös S-tehtävissä.

## Suoritusmallit

### LOCAL_NATIVE

Tarkista käytössä oleva Codex-versio, projektin luottamustila, [.codex/config.toml-rekisteröinti](../.codex/config.toml) ja ympäristön oikeudet. Käytä natiiveja rooleja, kun pääistunto tukee projektikohtaisia agentteja. Käynnistä rooli täsmällisellä `agent_type`-arvolla: `planner`, `implementer`, `qa`, `reviewer` tai `documentation`. Tallenna todelliset agenttitunnisteet, rooliohjeiden välittyminen ja roolikohtaiset tulokset. TOML-jäsennys osoittaa syntaksin. Ajonaikainen roolilataus vaatii pääistunnon todellisen delegoinnin. Erillinen `codex exec` -prosessi ei varmista pääistunnon delegointia. Säilytä projektin luottamusasetukset ja globaalit Codex-asetukset ilman erillistä hyväksyntää.

### CLOUD_DELEGATED

Käytä todellista Cloud-aliagenttia, kun pääistunnossa ei ole natiivia `agent_type`-valintaa ja tehtävä sallii Cloud-delegoinnin. Anna ennen työtä roolin nimi ja roolitiedoston polku, roolikohtaiset ohjeet, yhteiset [AGENTS.md-ohjeet](../AGENTS.md), tehtävätunniste, tavoite, hyväksytty rajaus, lähtörevisio, luettavat lähteet, tiedostovastuu, sallitut ja kielletyt toimet, hyväksymiskriteerit sekä raportointimuoto. Varmenna ohjeiden vaikutus todellisesta tehtävätuloksesta. Raportoi todellinen agenttitunniste ja suoritusmalli. Raportoi pääistunnon oma työ omana työnään.

Cloud-delegointi osoittaa kyseisen Cloud-tehtävän delegoinnin. Merkitse suorittamaton paikallinen Windows-varmennus `NOT RUN – LOCAL ONLY`. Erota TOML:n staattinen validointi, natiivin roolin ajonaikainen lataus ja Cloud-delegointi. Kirjaa estyneestä delegoinnista todellinen syy ja arvioi hyväksytty vaihtoehtoinen malli. Jos riippumaton lopputarkistus estyy, pysäytä työ hyväksymisporttiin. GF-BASE-001:n yhden toimijan poikkeus koski kyseistä historiallista tehtävää.

### Rajatut toimintavarmennukset

Anna kullekin roolille todellinen lukutehtävä. Planner laatii pienen suunnitelman repositoryn rakenteesta. Implementer nimeää hyväksytyn toteutuksen tiedostorajat. QA tunnistaa todelliset testikomennot ja tarkistaa rajatun kriteerin. Reviewer katselmoi rajatun diffin. Documentation tunnistaa ensisijaiset dokumentit ja oikean kirjauskohteen. Kirjaa roolikohtaisesti käynnistys, tunniste, malli, rooli- ja yhteisohjeiden soveltaminen, tulos, rajoitusten noudattaminen ja esteet. Tarkista tekninen käyttöoikeuksien valvonta erillisenä kohteena [varmennusohjeen](GYMFLOW_AGENT_VERIFICATION.md) mukaan.

## Hyväksymisportit ja Git

1. **Preflight.** Varmenna valtuutus, rajaus, hyväksymiskriteerit, kohderepo ja origin, ajantasainen main-revisio, aktiivinen haara, työpuu, keskeneräiset muutokset ja avoimet PR:t. Arvioi tehtäväluokka, agenttien saatavuus, tiedostovastuut ja käyttöoikeudet. Suojaa käyttäjän työ ja kirjaa puuttuvat edellytykset.
2. **Planning.** Planner laatii suunnitelman tehtäväluokan mukaan. Controller hyväksyy teknisen suunnitelman rajauksen sisällä ja palauttaa olennaiset avoimet päätökset Product Ownerille.
3. **Implementation.** Implementer toteuttaa hyväksytyn suunnitelman osoitetuissa tiedostoissa. Noudata yhtä kirjoitusvuoroa ja jätä Plannerin ja Reviewerin työ lukutilaan.
4. **Documentation.** Päivitä ensisijainen konteksti, päätösviitteet, tiekartta/backlog ja kehitysloki tarpeen mukaan. Erota hyväksytyt päätökset, ehdotukset ja avoimet kysymykset. Viimeistele dokumentit ennen lopullista QA:ta ja katselmointia.
5. **Independent QA & Review.** Anna QA:lle ja Reviewerille sama vakaa diff ja kirjaa commit tai diffin tunniste. Riippumattomat lukutarkistukset voivat kulkea rinnakkain. Palauta löydökset Implementerille ja tarkistuta korjatut osat uudelleen. Enintään kaksi automaattista korjauskierrosta. Vie ratkaisemattomat löydökset Controllerin ja tarvittaessa Product Ownerin päätettäväksi.
6. **Pull Request.** Controller tarkistaa tiedostorajauksen, ajaa `git diff --check` (myös staged diff ja uudet tiedostot), kokoaa kriteeri- ja toteutusraportin, commitoi ja avaa PR:n ympäristön salliessa. Käytä tehtävähaaraa tai Cloudin työhaaraa. Raportoi READY, PARTIAL tai BLOCKED ja tarkistuksissa PASS, FAIL, NOT RUN tai perusteltu N/A. Luovuta varmennettu PR-linkki Product Ownerille. Yhdistämispäätös kuuluu Product Ownerille. Automaattinen yhdistäminen, suora push mainiin, force push ja jaetun historian uudelleenkirjoittaminen ovat kiellettyjä.

## GymFlow ja tarkistukset

[Projektikonteksti](GYMFLOW_CONTEXT.md) kuvaa nykyisen React/Vite-sovelluksen, CSS:n ja paikallisen localStorage-tallennuksen. Seuraa [päätöksiä](GYMFLOW_DECISIONS.md) suunnitellussa MUI/Material Design 3 -henkisessä teemoituksessa, mobile-first- ja offline-first-työssä sekä PWA:ssa. Tarkista toteutustila ennen suunnittelua. Suojaa käyttäjän määrittelemät treenipäivät, useat saman päivän sessiot, luonnosten palautus ja tallennus, treenikirjaus, tallennettuun dataan perustuva historia, vanhan datan yhteensopivuus, saavutettavuus, ylläpidettävyys ja tietosuoja. Käytä testissä synteettistä aineistoa. Pidä henkilökohtaiset treenitiedot, tunnukset ja salaisuudet poissa versionhallinnasta ja julkisesta raportoinnista.

Varmenna komennot [package.jsonista](../package.json), [README:stä](../README.md#regression-tests) ja mahdollisesta CI-konfiguraatiosta. Nykyiset sovelluksen tarkistukset sisältävät `npm run lint`, `npm run build`, `npm run audit:images` ja erilliset `node --test` -regressiot. GF-AGENT-001:n lähtörevisiossa ei ole versionhallittua CI-työnkulkua eikä yhdistettyä npm test -komentoa. Valitse diffin riskin mukaan soveltuvat yksikkö-, integraatio-, käyttöliittymä-, saavutettavuus-, offline-, yhteensopivuus- ja palautumistarkistukset. Agentti- ja dokumentaatiodiffissä tarkista vähintään TOML-syntaksi, viiden roolin rekisteröinti ja tiedostopolut, Markdown-rakenne ja suhteelliset linkit, roolien toimivaltarajat, tiedostorajaus, salaisuuksien puuttuminen ja Git-diffin eheys. Raportoi ajetut komennot, tulokset, varoitukset ja ajamatta jätetyt tarkistukset perusteluineen.

Kirjaa toteutunut ympäristö, korjauskierrokset ja todentamisen rajat [kehityslokiin](GYMFLOW_DEVELOPMENT_LOG.md) tai toteutusraporttiin. Puhelinohjatun työn tapauksessa kirjaa laitteen ja ympäristön lisäksi suunnittelu, käynnistys, seuranta, PR/CI-katselmus, korjaukset, päätös ja mahdollinen työpöytävaramenettely. Erota historiallinen näyttö uusista havainnoista ja jätä tuntemattomat tutkimusmittarit tyhjiksi.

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

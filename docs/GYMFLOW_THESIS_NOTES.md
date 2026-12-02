# GymFlow — Opinnäytetyömuistiinpanot

Päivitetty 2026-11-15 / OP-000. Tämä on aineistonkeruun baseline, ei valmis opinnäytetyö eikä raportti suoritetusta käyttäjätutkimuksesta.

Viitteet: [tekninen master-konteksti](GYMFLOW_CONTEXT.md), [kronologinen kehitysloki](GYMFLOW_DEVELOPMENT_LOG.md).

## Alkuperäinen aihe ja case

GymFlow Dashboard toimii opinnäytetyön case-projektina.

Alkuperäinen työotsikko / aihe:
**Mobile-first Progressive Web Application -harjoittelusovelluksen suunnittelu, toteutus ja arviointi – Case GymFlow Dashboard**

Käytännön lähtökohta on nopea puhelinkäyttö salilla: mitä treenataan tänään, mitä tehtiin viimeksi ja tapahtuuko kehitystä. Premium minimal -dashboardin ja reps-first-kirjauksen tulee tukea treeniä ilman raskasta lomaketyöskentelyä.

## Alkuperäinen runko ja kerättävä aineisto

| Luku | Kerättävä aineisto |
| --- | --- |
| 1. Johdanto | Tausta, ongelma, tavoite, rajaus ja case-projektin lähtötilanne. |
| 2. Mobile-first | Salikäytön tarpeet, kosketuskohteet, navigaatio, safe-area ja layout-päätökset. |
| 3. Progressive Web Application | Manifest ja paikallinen tallennus; toteutettu PWA-valmius erotetaan myöhemmin todennettavista offline-/asennusominaisuuksista. |
| 4. Käyttäjävaatimukset | Nopea kirjaus, aiemmat tulokset, kehityksen seuranta ja tulevan käyttäjätestauksen vaatimukset. |
| 5. Sovelluksen suunnittelu | Näkymät, visuaalinen järjestelmä, WorkoutSession ja geneerinen workoutDays-malli. |
| 6. Toteutus | React/Vite/JavaScript/CSS/localStorage-baseline ja tulevat erikseen dokumentoidut muutokset. |
| 7. Testaus ja käytettävyyden arviointi | Todelliset build/lint/audit-tulokset, selain/mobile-QA ja myöhemmin suunniteltava käyttäjätestaus. |
| 8. Tulokset | Vain havaintoihin ja kerättyyn evidenssiin perustuvat tulokset; ei vielä päätelmiä tulevista vaiheista. |
| 9. Johtopäätökset | Vasta aineiston jälkeen: tavoitteiden saavuttaminen ja menetelmien rajoitteet. |
| 10. Jatkokehitys | Agenttimalli, TypeScript, Garmin, auth, cloud sync ja tuotantoarkkitehtuurin päätökset. |

Runkoa voi myöhemmin tarkentaa oppilaitoksen ohjeiden ja ohjaajan kanssa. OP-000 ei lukitse tutkimusmenetelmää tai muuta aihetta lopullisesti.

## Uusi kehityssuunta tutkimuksellisena aineistona

OP-001 suunnittelee Planner-, Implementer-, QA-, Reviewer-, Controller- ja Documentation-roolit. Controller tarkistaa scopea, tiedostomuutoksia, testituloksia, domain-sääntöjä ja dokumentointia sekä raportoi Toni/ChatGPT-ohjaukselle. Sen arviot APPROVE / FIX REQUIRED / REJECT eivät korvaa ihmisen lopullista hyväksyntää ja julkaisupäätöstä.

Puhelimella tapahtuva käynnistys, ohjaus, seuranta, tarkistus ja hyväksyntä/hylkäys on tavoite. Human-in-the-loop säilyy. OP-000 ei todista agenttimallin tai puhelinohjauksen toimivuutta.

Mahdollisia myöhemmin täsmennettäviä tutkimuskysymyksiä:
- Miten mobile-first-ratkaisut tukevat nopeaa harjoittelun kirjaamista?
- Miten roolipohjainen agenttityö ja Controller vaikuttavat scopen hallintaan, regressioiden havaitsemiseen ja dokumentoinnin kattavuuteen?
- Mitkä kehityksen ohjaus- ja hyväksyntätehtävät onnistuvat puhelimella, ja missä tarvitaan muita työvälineitä?
- Miten asteittainen TypeScript-migraatio säilyttää nykyisen käyttäytymisen ja auttaa kuvaamaan domain-mallia?
- Mitä erillinen Garmin-POC kertoo integraation teknisestä toteutettavuudesta?

## Tulevien vaiheiden aineistosuunnitelma

| Vaihe | Suunniteltu evidenssi |
| --- | --- |
| OP-001 | Hyväksytty scope, roolivastuut, handoffit, Controllerin löydökset ja ihmisen päätökset. |
| TS-0–TS-4 | Infrastruktuuri, domain-tyypit, utility/data-kerros, komponentit ja strictness; vaihekohtaiset diff- ja regressiotulokset ilman ominaisuusmuutoksia. |
| OP-002 | UI:sta erillisen Garmin Personal API / Python -POC:n kysymykset, ympäristö, toistetut kokeet, tulokset ja rajoitteet; ei salaisuuksia. |
| ARCH-1 | Auth, testikäyttäjät, käyttäjäkohtainen data, Supabase/PostgreSQL-ehdokas, RLS, offline-first, paikallinen tallennus, cloud sync ja integraatiorajapinta perusteluineen. |
| Käyttäjätestaus | Erillinen suunnitelma, testitehtävät, laite/selain ja anonymisoidut havainnot; omat tunnukset ja toisilta eristetty data tavoitevaatimuksina. |

Garminin henkilökohtainen POC ja mahdollinen virallinen monikäyttäjäinen business/developer-integraatio ovat eri suunnittelutilanteita. Saatavuus ja käyttöehdot selvitetään toteutusvaiheessa. React UI:n ja Garmin-toteutuksen välinen integraatiokerros on tuleva arkkitehtuuriperiaate.

## Systemaattinen keruutapa

Jokaisesta stepistä kirjataan päivämäärä, tunniste, lähtötilanne, tavoite, hyväksytty scope, muuttuneet tiedostot, päätösten perustelut, todelliset testitulokset, poikkeamat ja seuraava vaihe kehityslokiin. Master-konteksti päivitetään vastaamaan toteutunutta tilaa. Tänne kerätään stepin merkitys tutkimuskysymyksille sekä linkit lokimerkintään ja myöhemmin syntyviin artefakteihin.

Tallenna agenttityön arviointia varten esimerkiksi havaitut scope-poikkeamat, regressiot, korjauskierrokset, puuttuva dokumentointi, ihmisen interventiot sekä puhelimella onnistuneet ja epäonnistuneet tehtävät. Aika- tai tehokkuusväitteet edellyttävät sovittua mittaustapaa ja todellisia mittauksia. Mahdollinen vertailu aiempaan kehitykseen ei itsessään osoita syy-seuraussuhdetta.

Käyttäjätestaus suunnitellaan erikseen: suostumus, tarvittavan tiedon minimointi, anonymisointi ja säilytyskäytäntö. Repositoryyn ei tallenneta API-avaimia, tokeneita, tunnuksia tai tunnistettavia testaajien harjoittelutietoja.

## OP-000-havainnot ja luotettavuusrajat

- Nykyinen sovellus on JavaScript-pohjainen paikallinen MVP; auth, backend ja cloud sync puuttuvat.
- Historiallinen konteksti raportoi build/lint/audit-läpäisyjä; OP-000 ei ajanut niitä uudelleen.
- Browser/mobile-QA:ta tai käyttäjätestausta ei tehty tässä vaiheessa. Screenshotit eivät todista käytettävyystutkimusta.
- DUR-1B:n nykyinen liikekesto 1 min / 5–30 min eroaa uuden tehtävänannon tavoitteesta 5 min / 5–60 min. Ero kirjattiin, toimintaa ei muutettu.
- localStorage-kirjoitusvirheiden ja draftin tyhjentämisen suhde vaatii myöhemmän tarkistuksen; pysyvän tallennuksen takuuta ei ole osoitettu.
- Dokumentaatio ja git-historia ovat osin jälkikäteistä aineistoa. Alkuvaiheiden tarkkoja päivämääriä ja mittauksia ei keksitä.
- Liitetty tehtävänanto päättyy kesken dokumenttivastuiden kuvauksen. Puuttuvaa loppuosaa ei esitetä tunnettuna vaatimuksena.

Seuraava aineistonkeruun vaihe on OP-001:n prosessin suunnittelu ja arviointikriteerien sopiminen ennen agenttimallin toteuttamista.

## OP-001 — Agenttiavusteisen kehitysmenetelmän dokumentointi

Päivä: 2026-11-15. Baseline: OP-000 / `fbf4dfa`. Aiempi OP-000:n roolikuvaus on historiallinen suunnitelma; nykyinen täsmennys on [agenttityönkulussa](GYMFLOW_AGENT_WORKFLOW.md). Toteutus ja tarkistusevidenssi: [kehityslokin OP-001-merkintä](GYMFLOW_DEVELOPMENT_LOG.md#op-001--agent-assisted-development-baseline).

### Menetelmä case-projektissa

Käyttäjä ja ChatGPT rajaavat tehtävän, Codex toteuttaa hyväksytyn muutoksen ja Controller-rooli tarkistaa scopen, testit, riskit ja dokumentaation ennen käyttäjän päätöstä. Vastuut ovat Product / UX, Architecture, Implementation, QA / Test, Documentation ja Controller. Nämä ovat kuusi loogista vastuualuetta, eivät väite kuudesta itsenäisestä agentista. Ihminen päättää hyväksynnästä ja yhdistämisestä.

### Suunnitelma, toteutus, testaus ja havainnot

| Näkökulma | OP-001:n evidenssi ja rajat |
| --- | --- |
| Suunniteltu toimintamalli | Mobiili-ChatGPT → Codex Cloud → GitHub-muutokset / PR → tarkistus → käyttäjän hyväksyntä. Kokonaisuutta ei ole validoitu. |
| Toteutettu tekninen ratkaisu | AGENTS.md ja työnkulkudokumentti sekä masterin, lokin ja näiden muistiinpanojen päivitys. Ei agenttien orkestrointia, uusia työkaluja tai ohjelmakoodia. |
| Käytännössä testattu toiminta | Dokumenttidiffin whitespace-, scope-, sisältö- ja historiatarkistus. Build/lint/image audit, selain-/mobiili-QA ja käyttäjätestaus jäivät ajamatta dokumentaatiovaiheessa. |
| Havaitut tulokset | Viiden dokumentin rajaus ja vaaditut roolit sekä hyväksyntäportit tarkistettu. Paikallisen haaran vanha baseline havaittiin ja tehtävähaara perustettiin varmennettuun OP-000-commitiin. Ei näyttöä tehokkuushyödystä, paremmasta käytettävyydestä tai vähentyneistä regressioista. |

Yksi Codex-toimija hoiti vastuualueita peräkkäin. Controller-roolin itsearvio ei ole riippumaton vertaisarvio. Dokumenttien hyväksymiskriteerien täyttyminen ei todista menetelmän vaikuttavuutta. Käyttäjän OP-001-hyväksyntä odottaa, eikä sitä kirjata tutkimushavainnoksi ennen päätöstä.

### Myöhemmin kerättävä aineisto

MOBILE-0 (Cloud-yhteyden ja ohjeiden lukemisen smoke test) ja MOBILE-1 (ensimmäinen pieni puhelimella ohjattu kehitystehtävä) ovat OP-001:n jälkeisiä, **ei suoritettuja** validointitestejä. Kerää niistä todellinen laite/selain, tehtävän rajaus, tapahtuneet toimet, diff / PR, testiraportti, esteet, Controllerin löydökset, korjaukset ja ihmisen päätös. Erota onnistunut osavaihe kokonaisen ketjun validoinnista.

Mahdolliset aika-, laatu- tai tehokkuusmittarit määritellään ennen mittaamista. OP-001 ei tuota keksittyjä mittareita tai tutkimushavaintoja. Säilytä myös epäonnistuneet kokeet ja menetelmän rajat aineistossa. Tallennusvirheen ja duration-tavoitteen aiemmat havainnot jäävät avoimiksi; dokumentointi ei ole niiden korjaus.

OP-001:n aikainen suunnitelma oli käyttäjän tarkistus ja työnkulun validointitestit. Historiallinen järjestys (syrjäytetty [nykyisellä roadmapilla](GYMFLOW_ROADMAP.md)): OP-000 → OP-001 → TS-0…TS-4 → OP-002 → ARCH-1 → AUTH-x → GARMIN-x. Tässä vaiheessa ei aloitettu seuraavan vaiheen toteutusta.

## MOBILE-1A — Puhelinohjatun kehityksen havaintoaineisto

**Tavoiteltu työnkulku.** Käyttäjä rajaa ja käynnistää tehtävän ChatGPT:ssä puhelimella. Codex Cloud tarkistaa lähtötilan, toteuttaa sovitun muutoksen työhaarassa ja toimittaa diffin, soveltuvien tarkistusten tulokset sekä GitHub-PR:n. Controller-roolin arvio tukee käyttäjän katselmointia ja päätöstä. Yhdistäminen ja julkaisu edellyttävät käyttäjän nimenomaista hyväksyntää.

**Havaittu Cloud-osuus.** Codex varmisti kohderepon ja revision, luki repo-ohjeet sekä valmisteli ja tarkisti kolmen Markdown-tiedoston muutoksen. Yksi toimija hoiti toteutuksen ja Controller-itsearvion. Lähtötila, lähteet ja tarkistustulokset on kirjattu [kehityslokiin](GYMFLOW_DEVELOPMENT_LOG.md#mobile-1a--mobile-0-dokumentointi-ja-cloud-työnkulun-tarkistus).

**Aineiston rajat.** Käytettyä puhelinta, selainta, puhelimella tehtyjä toimia ja käyttäjän katselmointikokemusta ei voitu todentaa. MOBILE-0:n erillinen tulos jäi varmentamatta. Sovelluksen manuaalista mobiili-QA:ta ei tehty. Cloud-osuudesta voidaan arvioida rajatun dokumentaatiotehtävän käsittelyä. Puhelinohjauksen kattavuus, työnkulun käytettävyys ja agentin itsenäisyyden aste vaativat erillistä havaintoaineistoa.

## GF-BASE-001 — Nykyinen alustava tutkimuslinja

**Alustava työnimi.** Agenttiavusteinen mobile-first-sovelluskehitys – suunnittelu, toteutus ja arviointi, Case GymFlow Dashboard.

GymFlow on konkreettinen kehitys- ja arviointikohde. Tutkimuksen painopiste on hallitussa agenttiavusteisessa työssä. Alustava menetelmä on toiminnallinen, tapaustutkimukseen painottuva kehittäminen. Lopullinen otsikko, laajuus ja menetelmä odottavat ohjaajan ja oppilaitoksen ohjausta.

- **Pääkysymys.** Miten agenttiavusteista ohjelmistokehitystä voidaan hyödyntää hallitusti mobile-first-sovelluksen kehittämisessä?
- **TK1.** Miten erikoistuneiden tekoälyagenttien vastuut, delegointi ja ihmisen hyväksyntäportit voidaan järjestää ohjelmistokehitysprojektissa?
- **TK2.** Miten automaattinen testaus, agenttikatselmointi ja CI/CD tukevat ohjelmiston laadun ja kehitystyön hallintaa?
- **TK3.** Mitkä ohjelmistokehitysprosessin tehtävät voidaan suorittaa ja hyväksyä puhelimella, ja millaisia rajoitteita toimintamalliin liittyy?

Controller ja kuusi erikoistunutta agenttia ovat hyväksytty tavoite. Hallittuun automaatioon kuuluvat rajattu delegointi, rinnakkaisuus, riippumaton Reviewer-rooli, korjauskierrokset ja ihmisen hyväksyntäportit. Staattinen, runtime- ja työnkulkuvarmennus tehdään erikseen. Tässä tehtävässä yksi Codex-toimija hoiti loogiset tehtävät peräkkäin. Käynnistettyjä natiivialiagentteja oli nolla. Itsekatselmoinnin, ympäristön ja puuttuvien mittausten rajat kirjataan.

Puhelinohjauksesta kerätään TODENNETUT laite- ja ympäristökohtaiset tehtävät, PR/CI-tarkistukset, päätökset, virheet ja työpöydälle siirtyminen. Ajettu testaus sekä CI- ja katselmointievidenssi ovat laadunarvioinnin erillisiä lähteitä. SAFE-1, SAFE-2, SAFE-3, SAFE-4A ja SAFE-4B toteutettiin. Historiallinen regressiokooste on 46/46 yksittäistä tapausta ja Node-ajon 50/50 ryhmät mukaan lukien. SAFE-4B:n Chrome-, Edge-, Firefox ESR- ja Chromium-havainnot säilyvät erillään estetystä Opera-testauksesta. Historialliset sessiot ja tilastolaskennan valintasäännöt jäävät avoimiksi GF-F01/GF-F02:ssa. Katso [kehitysloki](GYMFLOW_DEVELOPMENT_LOG.md) ja [evidenssiloki](thesis/EVIDENCE_LOG.md).

DUR-1B:n 1 minuutin askel, 5–30 minuutin väli ja 10 minuutin oletus pysyvät käytössä. Aiempi 5 minuutin askel ja 60 minuutin yläraja on syrjäytetty päätöksellä GF-DOC-001.2. Aiemmat tutkimussuunnitelmat säilyvät historiallisina.

[Alustava tutkimussuunnitelma](thesis/RESEARCH_PLAN.md) kuvaa rajauksen ja mittaukset. [Mittarit](thesis/METRICS.csv), [lähderekisteri](thesis/SOURCES.md), [agenttihavainnot](thesis/AGENT_OBSERVATIONS.md) ja [käytettävyystestisuunnitelma](thesis/USER_TEST_PLAN.md) täydentävät sitä. Lähteiden päiväykset, versiot ja käyttö dokumentoidaan todennetusti, ja akateemista lähdeaineistoa täydennetään myöhemmin. Suunnitteluauditointi, historialliset testit ja yksittäinen dokumentaatiotehtävä eivät osoita tuottavuusparannusta, vähäisempiä virheitä, natiivin työnkulun toimivuutta tai käyttäjätutkimuksen tuloksia.

# Alustava tutkimussuunnitelma

**Työnimi.** Agenttiavusteinen mobile-first-sovelluskehitys – suunnittelu, toteutus ja arviointi, Case GymFlow Dashboard.

## Tausta ja tavoite

Mobile-first-treenipäiväkirjan kehittäminen edellyttää luotettavaa kirjautumista, tietojen säilymistä ja toistettavaa laadunvarmistusta. GymFlow on ohjelmistoartefakti, jonka kehityksessä tutkitaan, miten agenttiavusteisen työn vastuita, automaatiota ja ihmisen päätösvaltaa voidaan järjestää. Rajaus kattaa projektiin soveltuvat tehtävät, itsenäisen MVP:n arvioinnin ja puhelimella ohjatun työn. Tuotantoversio 2.0, kaupallinen integraatio ja laajat tehokkuusväitteet jäävät rajauksen ulkopuolelle.

## Tutkimuskysymykset

- **Pääkysymys.** Miten agenttiavusteista ohjelmistokehitystä voidaan hyödyntää hallitusti mobile-first-sovelluksen kehittämisessä?
- **TK1.** Miten erikoistuneiden tekoälyagenttien vastuut, delegointi ja ihmisen hyväksyntäportit voidaan järjestää ohjelmistokehitysprojektissa?
- **TK2.** Miten automaattinen testaus, agenttikatselmointi ja CI/CD tukevat ohjelmiston laadun ja kehitystyön hallintaa?
- **TK3.** Mitkä ohjelmistokehitysprosessin tehtävät voidaan suorittaa ja hyväksyä puhelimella, ja millaisia rajoitteita toimintamalliin liittyy?

## Menetelmä ja aineisto

Alustava toiminnallinen, tapaustutkimukseen painottuva kehittämismenetelmä. Kierros etenee ongelmasta ja vaatimuksista suunnitteluun, toteutukseen, arviointiin ja johtopäätöksiin. Konstruktiivisen tutkimuksen tai Design Science Researchin mahdollisesta soveltamisesta päätetään ohjaajan ja oppilaitoksen kanssa.

Kirjaa tehtäväkohtaisesti Git-revisiot, PR:t, läpikäyty työnkulku, ajettu testaus, katselmointi, korjaukset, virheet ja ihmisen interventiot. [Evidenssiloki](EVIDENCE_LOG.md) erottaa suorat havainnot, historialliset raportit ja puuttuvan aineiston. [Agenttihavainnot](AGENT_OBSERVATIONS.md) erottavat loogiset roolit, määritellyt agentit, käynnistykset ja havaitun toiminnan.

- TK1. Arvioi erikoistuminen, delegointi, rinnakkaisuus, autonomia, laajuus, katselmointi, hyväksyntäportit, epäonnistumiset ja interventiot.
- TK2. Yhdistä todelliset CI-ajot, regressiot, katselmointilöydökset ja dokumentaatio. Raportoi kattavuus ja ympäristökohtaiset erot. Itsekatselmointi erotetaan riippumattomasta katselmoinnista.
- TK3. Kirjaa fyysinen laite ja ympäristö, puhelimen suunnittelu, käynnistys, Cloud-ajo, seuranta, PR/CI, korjaukset, hyväksyntä ja virheistä palautuminen. Merkitse pöytäkoneeseen ja paikalliseen ajoon siirtyminen.
- Käytettävyys. Erillinen [testisuunnitelma](USER_TEST_PLAN.md) määrittelee synteettiset tehtävät ja mahdolliset mittarit. Tutkimus odottaa soveltuvia lupia ja toiminnallisuutta.

## Mittausmalli

[METRICS.csv](METRICS.csv) on UTF-8-koodattu ja pilkuin eroteltu. Tyhjä kenttä tarkoittaa, että tietoa ei ole saatavilla. Nolla merkitsee mitattua tai todennettua puuttumista.

- task_id, date, baseline_sha, result_sha identify the task, calendar date and Git revisions.
- execution_environment, codex_runtime_version, execution_mode, agents_launched and agent_roles record actual runtime context and launched subagents.
- started_at, finished_at and elapsed_seconds record actual timestamps and measured total elapsed time. human_active_seconds is separately measured active human effort.
- files_changed and files_created count modified existing files and new files. correction_rounds counts observed correction loops. review_findings_critical, review_findings_high, review_findings_medium and review_findings_low are independent review counts by severity when available.
- scope_deviations and user_interventions count observed cases when measured. tests_passed, tests_failed and tests_blocked count executed/attempted cases under the referenced counting convention.
- final_status, pr_url, evidence_ref and limitations record the decision, actual PR URL, supporting evidence and constraints. A result SHA created later can be recorded in the handoff.

Tuottavuutta ei päätellä agenttimääristä, koodiriveistä tai arvioimattomasta työajasta. Yhden projektin rajaus, ympäristöerot, itsearviointi ja puuttuvat mittaukset rajoittavat yleistettävyyttä. Suunnitteluhyväksyntä on päätösaineistoa.

## Etiikka, tietosuoja ja ohjaajan päätökset

Käytä synteettistä testidataa. Sovi tarvittavat luvat, osallistujainformaatio, suostumus, rekrytointi, otanta, aineiston oikeudet, säilytys ja poistaminen ennen keruuta. Jätä henkilötiedot, salaisuudet ja luottamukselliset aineistot repositoryn ulkopuolelle. Ohjaajan kanssa tarkennetaan myös työnimi, rajaus, menetelmä, tutkimuskysymykset, aineiston analyysi ja rakenne. Ohjaajan hyväksyntä on avoin.

## Alustava rakenne

1. Johdanto.
2. Moderni sovelluskehitys.
3. Tekoälyavusteinen ohjelmistokehitys.
4. Tutkimus- ja kehittämismenetelmät.
5. GymFlow Dashboard – suunnittelu.
6. Agenttiavusteisen kehitysmallin toteutus.
7. Sovelluksen tekninen toteutus.
8. Testaus ja laadunvarmistus.
9. Tulokset.
10. Pohdinta ja johtopäätökset.

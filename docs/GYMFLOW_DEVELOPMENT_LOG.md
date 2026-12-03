# GymFlow — Kehitysloki

Päivitetty 2026-12-03 (GF-AGENT-003A-R4). Tekninen master: [GYMFLOW_CONTEXT.md](GYMFLOW_CONTEXT.md). Opinnäytetyön aineisto: [GYMFLOW_THESIS_NOTES.md](GYMFLOW_THESIS_NOTES.md).

## Dokumentointiperiaate

Kirjaa jokainen uusi kehitysstep kronologisesti. Erota toteutunut muutos, aiemmin raportoitu tulos ja tuleva suunnitelma. Testin ajamatta jättäminen ei tarkoita läpäisyä. Merkitse manuaalinen QA erikseen. Älä lisää salaisuuksia tai testaajien henkilötietoja.

## Aiemman kehityksen kooste

Lähde: alkuperäisen GYMFLOW_CONTEXT.md:n kehityshistoria ja repositoryn git-loki. Kyseessä on jälkikäteen koottu historia; OP-000 ei toistanut vanhoja testejä. Alkuperäiset yksityiskohtaiset tiedosto- ja päätöslistat säilyvät master-kontekstissa.

| Päivä | Vaihe | Toteutus / aiemmin raportoitu tulos |
| --- | --- | --- |
| Ei varmistettua päivää | Foundation ja workout logging | Mobile-first React/Vite-runko, näkymät, localStorage, reps-first-parseri, draft, tallennus, warmupit ja set-by-set-editori. Tarkkaa ajoitusta ei päätellä. |
| 2026-06-07 | IMG-2 | Keskitetty image mapping, imageKey, listan thumbnailit ja detail-preview, fallback. Build/lint raportoitu hyväksytyiksi. |
| 2026-06-07 | IMG-2C ja korjaukset | Kuva-auditointi, Kulmasoutu-imageKey ja Low Cable EZ Bar Curl -mapping. Viimeisessä tämän sarjan raportissa 0 kriittistä virhettä ja 55 varoitusta. |
| 2026-06-07 | IMG-2D | Kuvien ja metatietojen tiivistys, liikkeen keston erottaminen treenin kestosta. Build/lint/audit raportoitu hyväksytyiksi, auditissa 55 varoitusta. |
| 2026-07-28 | QA-IMG-3A (e071d32) | Thumbnailien renderöinti ja detail-kuvan rajaus. Build/lint/audit raportoitu hyväksytyiksi; selain/mobile-QA jäi tekemättä työkalun puuttuessa. |
| 2026-07-28 | DUR-1B (8002e27) | Liikekeston askel 1 minuuttiin, rajat 5–30 min; presetit ennallaan. Build/lint raportoitu hyväksytyiksi; ei manuaalista QA:ta. |
| 2026-07-30 | README (b175ccd, a3850da) | Portfolioesittely ja screenshot-tiedostonimien korjaus git-lokin perusteella. Testituloksia ei varmistettu. |
| 2026-11-15 | OP-000 | Dokumentaatiobaseline, opinnäytetyöaineiston keruutapa ja tulevan kehityksen suunnitelma. |

## OP-000 — Thesis Baseline Consolidation

Päivä: 2026-11-15. Lähtörevision tunniste: a3850da.

### Tavoite ja hyväksytty scope

Yhdistää nykyinen tekninen baseline, säilytettävä kehityshistoria, opinnäytetyön alkuperäinen runko ja hyväksytty tuleva suunta. Vain kolme dokumenttia saa muuttua:
- docs/GYMFLOW_CONTEXT.md
- docs/GYMFLOW_DEVELOPMENT_LOG.md
- docs/GYMFLOW_THESIS_NOTES.md

### Muutokset ja päätökset

Master-konteksti säilyttää vanhan historian ja kuvaa erikseen nykytilan, tulevat suunnitelmat ja regressiorajat. Tämä loki muodostaa kronologisen evidenssirungon. Thesis notes kuvaa työotsikon, rungon, tutkimusaihiot ja aineistonkeruun.

OP-001:n roolit ja valvova Controller ovat suunnitelma. TypeScript tehdään vaiheittain ennen auth-/Garmin-toteutusta ja ilman toiminnallisia muutoksia. OP-002 on ensin UI:sta erillinen Garmin/Python-POC. ARCH-1 arvioi tuotantoarkkitehtuurin; Supabase/PostgreSQL ei ole vielä lukittu valinta. Ihminen hyväksyy lopputuloksen ja julkaisun.

### Havainnot ja avoimet asiat

- DUR-1B ja nykykoodi: liikkeen keston askel 1 min, rajat 5–30. Tehtävänannon tavoite: askel 5 min, rajat 5–60. Molemmat kirjattu; OP-000 ei muuta toimintaa.
- Tallennuksen virhepolku tarvitsee erillisen QA:n: completeWorkout päivittää sessionit ja tyhjentää draftin, mutta localStorage-hook käsittelee kirjoitusvirheen sisäisesti. Onnistuneen pysyvän tallennuksen takuuta ei osoitettu.
- Nykyinen työtilakansio oli tyhjä; repository löytyi polusta C:/Users/Toniv/OneDrive/Ohjelmointi_projektit/gymflow-dashboard.
- Tehtävänantoliite katkeaa dokumenttivastuiden kohdassa. Näkyvä sallittujen tiedostojen rajaus ja sisältövaatimukset ohjaavat työtä.

### Tarkistukset ja rajat

Lähdevertailu: aiempi konteksti, git-historia, README, package.json, Vite/manifest sekä parserin, draftin, keston ja localStorage-avainten lähdekoodi. Dokumenttilinkit ovat suhteellisia saman docs-kansion sisällä.

Build, lint ja kuva-auditointi: ei ajettu dokumenttimuutokselle. Browser/mobile-QA: ei tehty. Aiemmat hyväksytyt testitulokset ovat historiallisia raportteja. Ei tuotantokoodin tai konfiguraation muutoksia, dependency-asennuksia, commitia, pushia tai PR:ää.

Seuraavaksi: OP-001:n rajaus, roolien vastuut, luovutusevidenssi ja Controllerin hyväksyntäkriteerit. QA-IMG-3, HIST-1 ja EXB-1 säilyvät backlogissa.

## Uuden stepin kirjauspohja

Kopioi seuraava rakenne jokaiselle tulevalle stepille; täytä tulokset vasta toteutuneiden tarkistusten perusteella.

- Stepin tunniste, nimi, päivämäärä ja lähtörevision tunniste.
- Tavoite, hyväksytty scope ja hyväksymiskriteerit.
- Muuttuneet tiedostot ja toteutunut käyttäytyminen.
- Päätökset, vaihtoehdot ja perustelut.
- Agenttiroolit, handoffit, Controllerin arvio ja ihmisen päätös.
- Ajetut komennot, tulokset, varoitukset; ajamatta jätettyjen tarkistusten syyt.
- Manuaalisen QA:n laite/selain, skenaariot ja todelliset havainnot tai “ei tehty”.
- Regressiorajojen tarkistus, poikkeamat, riskit ja avoimet asiat.
- Opinnäytetyöhön kerättävä evidenssi ja viittaus muistiinpanoihin.
- Seuraava suositeltu vaihe.

## OP-001 — Agent-assisted Development Baseline

Päivä: 2026-11-15. Lähtörevision tunniste: `fbf4dfa` (OP-000, remote `main`).

### Tavoite, scope ja lähtötilanne

Dokumentoida turvallinen Codex Cloud -työnkulku ja pysyvät Codex-ohjeet opinnäytetyön case-projektille. Käyttäjän antama OP-001-tehtävä hyväksyi tämän dokumentaatiototeutuksen. Sallitut tiedostot ovat alla luetellut viisi dokumenttia; sovelluskoodi, riippuvuudet, konfiguraatio ja Actions on rajattu pois.

Repository on `Vode72/gymflow-dashboard`. Alkuperäinen paikallinen haara `work` / `a3850da` oli puhdas mutta OP-000:aa vanhempi; poikkeama raportoitiin ennen muutoksia. `git ls-remote origin refs/heads/main` varmisti `fbf4dfabf7e7ebc64d5712348fe97e291b842564`. Commit oli paikallisesti saatavilla. Siitä luotiin erillinen `docs/op-001-agent-baseline`-haara; vanhaa haaraa ei siirretty. OP-000:aa ei toteutettu uudelleen. Lähtöbaselinessa ei ollut AGENTS.md:tä eikä agenttityönkulkudokumenttia.

Luettu README, package.json, master-konteksti, kehitysloki ja thesis notes sekä tarkistettu olemassa olevat agenttiohjeet. Hyväksymiskriteerit: juuren ohjeet, työnkulku ja kuusi roolia, Controllerin rajat, käyttäjän pakollinen hyväksyntä, kolmen dokumentin päivitys, säilynyt historia ja vain sallittujen dokumenttien muutokset.

### Muutetut ja luodut tiedostot

- `AGENTS.md` (uusi): projektiperiaatteet, arkkitehtuurirajat, suojattavat toiminnallisuudet, scope, testaus ja dokumentointi.
- `docs/GYMFLOW_AGENT_WORKFLOW.md` (uusi): kuusi loogista vastuuta, luovutukset, hyväksyntäportit, Controller, puhelinohjauksen validointisuunnitelma ja menetelmän evidenssirajat.
- `docs/GYMFLOW_CONTEXT.md`: OP-001:n nykytila, päätökset, testit ja roadmap; vanha roolisuunnitelma merkitty historialliseksi.
- `docs/GYMFLOW_DEVELOPMENT_LOG.md`: tämä toteutus- ja tarkistusraportti.
- `docs/GYMFLOW_THESIS_NOTES.md`: menetelmän dokumentointi ja toteutetun, suunnitellun, testatun sekä havaittujen tulosten erottelu.

### Päätökset, roolit ja handoffit

Kuusi nykyistä roolia: Product / UX, Architecture, Implementation, QA / Test, Documentation ja Controller. OP-000:n alustava roolijako säilyy historiallisena suunnitelmana; nykyinen jako täsmentää sitä. Automaattista orkestrointia, uusia työkaluja tai koodia ei toteutettu.

Tässä työssä yksi Codex-toimija hoiti toteutuksen, dokumentoinnin, QA:n ja Controller-roolin tarkistuksen peräkkäin. Erillisiä agentteja ei käynnistetty; kyseessä ei ole riippumaton review. Controllerin APPROVE tarkoittaa käyttäjälle luovutussuositusta. Käyttäjän lopullinen hyväksyntä odottaa; yhdistämistä tai julkaisua ei tehty.

### Tarkistukset ja tulokset

- `git diff --check`: exit 0, ei whitespace-virheitä.
- `git diff --no-index --check /dev/null AGENTS.md`: exit 1 (uusi tiedosto eroaa /dev/nullista), ei tulostetta eikä whitespace-virheitä.
- `git diff --no-index --check /dev/null docs/GYMFLOW_AGENT_WORKFLOW.md`: exit 1 (uusi tiedosto eroaa /dev/nullista), ei tulostetta eikä whitespace-virheitä.
- Git-diffin ja untracked-listan tarkistus: vain viisi sallittua dokumenttia muuttunut / luotu; juuren AGENTS.md ja työnkulku olemassa.
- Sisältötarkistus: kuusi roolia, Controllerin vastuut ja rajat, käyttäjän pakollinen hyväksyntä, roadmap sekä MOBILE-0/MOBILE-1:n suorittamaton tila dokumentoitu.
- Historian tarkistus suhteessa `fbf4dfa`: lokin ja thesis notesin alkuperäinen sisältö säilyy kokonaisena; master-kontekstissa vain päivitysotsikon ja historiallisen roadmap-otsikon täsmennys sekä uusi OP-001-osuus. Vanhoja kehitysmerkintöjä ei poistettu.
- Tarkistusskriptin ensimmäinen ajo pysähtyi odotusarvovirheeseen: no-index-diff palauttaa uusille tiedostoille 1 myös ilman whitespace-virheitä. Odotusarvo korjattiin ja tarkistukset ajettiin uudelleen. Dokumenttivirhettä ei löytynyt.
- Build/lint/image audit: ei ajettu, documentation-only-scope.
- Manuaalinen selain-/mobiili-QA ja käyttäjätestaus: ei tehty. MOBILE-0/MOBILE-1: ei suoritettu.

Controller-roolin itsearvio: APPROVE käyttäjän tarkistukseen. Dokumentaation hyväksymiskriteerit täyttyvät; sovelluksen toiminnasta tai mobiilityönkulun päästä päähän toimivuudesta ei anneta uutta testiväitettä.

### Riskit, avoimet asiat ja seuraava vaihe

Puhelinohjattu ketju on vielä validoimatta. Aiemmat duration-ristiriita ja localStorage-tallennusvirheen QA-tarve säilyvät avoimina. Ei sovelluskoodin, datamallin tai arkkitehtuurin muutoksia. Ei commitia, pushia, PR:ää tai mergeä tässä vaiheessa.

Seuraavaksi käyttäjän OP-001-tarkistus ja hyväksyntä, sitten MOBILE-0 ja erikseen hyväksyttävä MOBILE-1. Tuotearkkitehtuurin järjestys säilyy: OP-000 → OP-001 → TS-0…TS-4 → OP-002 → ARCH-1 → AUTH-x → GARMIN-x. Seuraavaa vaihetta ei aloitettu.

## MOBILE-1A — MOBILE-0-dokumentointi ja Cloud-työnkulun tarkistus

Päivä 2026-11-18. Tavoitteena oli tarkistaa aiempi MOBILE-0-näyttö ja kokeilla rajatun dokumentaatiomuutoksen viemistä Cloudista GitHub-katselmointiin.

### Varmennettu lähtötila

`Vode72/gymflow-dashboard` kloonattiin omaan hakemistoon, koska Cloud-työtilassa oli valmiina toinen repo. Uuden kloonin työpuu oli puhdas. `origin` osoitti osoitteeseen `https://github.com/Vode72/gymflow-dashboard.git`. GitHubin oletushaara `main` osoitti annettuun SHA:han `a044f7930e6b579f21eaed02917dba1d4274ac95`. Ero annettuun lähtötilaan oli haarassa: `work` puuttui etäreposta, ja SHA vastasi `main`-haaraa. Revisio ei ollut edennyt. Tehtävähaara `docs/mobile-1a` perustettiin tästä commitista.

### MOBILE-0-tulokset ja evidenssi

Haussa käytiin läpi repositoryn tiedostot, saatavilla olevien Git-viitteiden historia sekä GitHubin PR- ja issue-haut. OP-001:n agenttityönkulku, kehitysloki ja [PR #1](https://github.com/Vode72/gymflow-dashboard/pull/1) kirjaavat MOBILE-0:n suorittamattomaksi OP-001:n aikaan. Myöhempää testilokia, laite- tai selaintietoja, puhelintoimien havaintoja tai MOBILE-0-kohtaista PR:ää ei löytynyt. Varsinainen MOBILE-0-tulos jää varmentamatta.

| Tila | Toteutunut havainto |
| --- | --- |
| PASS | MOBILE-1A:n Cloud-osuudessa varmennettiin oikea repo, haara ja revisio sekä luettiin `AGENTS.md`, agenttityönkulku ja master-konteksti. |
| FAIL | Ei kirjattuja MOBILE-0-testivirheitä. |
| BLOCKED | Aiemman MOBILE-0-tuloksen varmentamiseen puuttuu suoritusnäyttö. MOBILE-1A:n ensimmäinen Git-yhteys pysähtyi sandboxin välityspalvelinyhteyteen. Hyväksytty uusintayritys onnistui. |
| NOT RUN | OP-001 kirjasi MOBILE-0:n suorittamattomaksi. MOBILE-1A:ssa ei suoritettu erillistä MOBILE-0-puhelintestiä eikä sovelluksen manuaalista mobiili-QA:ta. |

### Muutokset, tarkistukset ja luovutus

Päivitettiin `docs/GYMFLOW_CONTEXT.md` nykytilalla, tämä loki tarkistusevidenssillä ja `docs/GYMFLOW_THESIS_NOTES.md` menetelmän havainnoilla ja rajoilla.

- PASS — `git diff --check`, `git status --short`, `git diff --stat` ja `git diff --name-only`. Diff ja työpuun tiedostolista osoittivat vain kolme sallittua Markdown-muutosta.
- PASS — Lisäykset säilyttävät aiemmat tekstit. Dokumenttidiffin tarkistuksessa ei havaittu salaisuuksia tai tunnuksia. Sovelluskoodiin ja konfiguraatioon ei tullut muutoksia.
- NOT RUN — Build, lint ja kuva-auditointi eivät kuulu tähän dokumentaatiomuutokseen.

Controller-roolin itsearvio on APPROVE käyttäjän tarkistukseen. Sama Codex-toimija teki toteutuksen ja tarkistuksen. Yhdistäminen ja julkaisu edellyttävät käyttäjän hyväksyntää. Puhelintoimien näyttö puuttuu, ja tallennuksen virhepolun QA sekä liikkeen keston tavoiteristiriita ovat avoinna. Seuraava rajattava vaihe on MOBILE-1B.


## SAFE-1 — Active Draft Protection

Päivä: 2026-11-18. Lähtörevision SHA: `fee6c777f5dece6cbd3d4220ccbd02d2eb7dde68`, varmennettu remote main (MOBILE-1A PR #2). Tehtävähaara: `safe-1-active-draft`, erillinen puhdas worktree. Alkuperäinen `work`-haara säilytettiin muuttumattomana.

### Toteutus ja päätökset

Korjattu vain MOBILE-1B F01: treenipäivän valinta ei enää korvaa aktiivista luonnosta ilman nimenomaista hylkäysvahvistusta. Sama päivä säilyttää luonnoksen; ilman luonnosta uusi päivä käynnistyy normaalisti. Päivänvaihto avaa paikallisen natiivin `dialog`-elementin olemassa olevilla modal-card/button-row/btn-tyyleillä. Peruuta on neutraali oletustoiminto ja saa fokuksen; Escape peruuttaa. Hylkäys käyttää nykyistä puna/ruskeaa danger-väriä. Selain rajoittaa fokuksen ja taustainteraktiot modal-dialogiin; uutta modal-kehystä tai CSS:ää ei lisätty.

Vahvistus tallentaa kohdepäivän ja tarkan draft-olioviitteen. Ref-lukko torjuu nopeat toistuvat pyynnöt ja vahvistuksen kaksoisaktivoinnin. Muuttunut luonnos mitätöi vanhan vahvistuksen. Hook tarkistaa saman version myös funktionaalisessa tilapäivityksessä, joten jonossa aiemmin muuttunut luonnos säilyy. Aktiivinen luonnos määrää näkyvän päivän ennen aiempaa päivävalintaa. Vanhentunut vahvistus suljetaan tekemättä vaihtoa; käyttäjä voi pyytää vaihtoa uudelleen.

Muuttuneet tiedostot:
- `src/pages/Workout.jsx`
- `src/hooks/useGymFlowData.js` (vain startDraft-suojaus)
- `tests/activeDraftProtection.test.mjs`
- `docs/GYMFLOW_CONTEXT.md`
- `docs/GYMFLOW_DEVELOPMENT_LOG.md`

### Todellinen testievidenssi

- `npm ci --cache /tmp/gymflow-safe-1-npm-cache`: PASS, 181 pakettia; manifestia tai lockfilea ei muutettu. Ensimmäinen npm ci epäonnistui oletusvälimuistin hakemistoon; uusinta kirjoitettavalla cache-polulla onnistui.
- `node tests/activeDraftProtection.test.mjs`: PASS, 8 testiä / 0 virhettä. A–H: uusi luonnos, sama päivä, vahvistuspyyntö, peruutus, vahvistettu vaihto, nopeat valinnat/kaksoisvahvistus, vanhentunut ja jonossa muuttunut luonnos sekä vanhan palautetun luonnoksen säilyminen. Riippuvuudeton harness suorittaa lähteestä poimitut todelliset handlerit ja hookin startDraft-funktion mockatuilla state-settereillä; ei koko React-mountin testi.
- `node --test tests/activeDraftProtection.test.mjs`: exit 0 (ympäristön runner raportoi tiedostotason läpäisyn); suora ajo yllä raportoi kaikki kahdeksan tapausta.
- `npm run build`: PASS, exit 0, Vite 8.0.13.
- `npm run lint`: PASS, exit 0.
- Headless Chromium / Chrome 156.0.8078.79, paikallinen Vite ja kertakäyttöinen selainprofiili: PASS. 390 × 844 CSS px: luonnoksen luonti, sama päivä, liikekeston muokkauksen säilyminen peruutuksessa, nopeat päivävalinnat, Peruuta-oletusfokus, Escape, hylkäys/kaksoisaktivointi ja refresh restore.
- Dialogin selainmittaus 320/360/390/430 × 844 CSS px: dialogi pysyi viewportin sisällä, molempien toimintopainikkeiden korkeus 48 px. Ei fyysistä Android- tai kosketuslaitetestiä. Stale-state-kilpailut testattiin Node-harnessissa, ei selaimen React-tilan injektoinnilla.

### Rajat, tarkistus ja seuraava vaihe

Ei parserin, sarjaeditorin, autosave-hookin, storage-avainten/skeeman, completed-session-tallennuksen, Historyn, Progressin, warmupien, kestojen, kuvamappingin, riippuvuusmääritysten tai navigaatioarkkitehtuurin muutoksia. F02–F04 ja duration-tavoiteristiriita jäävät avoimiksi. Koko sovelluksen regressiota tai fyysistä mobiili-QA:ta ei väitetä suoritetuksi. Kuva-auditointia ei ajettu, koska kuvia/pankkia/mappingia ei muutettu.

Yksi toimija teki toteutuksen, testit ja Controller-itsearvion; ei riippumatonta review'ta. Diffin scope/historian säilyminen sekä `git diff --check` tarkistetaan ennen toimitusta. Merge ja julkaisu odottavat käyttäjän hyväksyntää; automaattista mergeä tai deploymentia ei tehdä.

Seuraava suositeltu vaihe: **SAFE-2**. Käyttäjän päivitetty järjestys: SAFE-1 → SAFE-2 → SAFE-3 → SAFE-4 → MOBILE-1C → QA-1 → TS-0 → TS-1…TS-4. Tämä tarkentaa aiempia historiallisia etenemissuunnitelmia; myöhempiä vaiheita ei toteutettu.

## SAFE-2 — Reliable Workout Session Save

Päivä 2026-11-18. Lähtörevisiona `9f0adf02ef2dfbb9138155574d842f6ad628400c` (`origin/main`, SAFE-1 PR #3). Työhaara `safe-2-reliable-session-save`.

### F02 ja toteutus

Workoutin vahvistus kutsui `completeWorkout`-funktiota, joka ajasti session lisäyksen ja luonnoksen tyhjennyksen. Historiaan siirryttiin, vaikka `useLocalStorage` kirjoitti vasta React-efektissä ja ohitti kirjoituspoikkeukset. Historia käyttää hookin sessiotilaa ja näyttää valmiit sessiot, joten käyttöliittymä saattoi näyttää pelkästään muistissa olevan session.

Vahvistus lukee ja tarkistaa `gymflow_sessions`-listan ennen synkronista kirjoitusta. Listan automaattinen efektikirjoitus poistettiin, jotta latauksen varadata tai vanhentunut React-tila ei ylikirjoita tallennettua historiaa. Eksplisiittinen demon nollaus tallentaa edelleen demolistan. Workout näyttää suomenkielisen virheen ja tarjoaa uusintaa, jos luku tai tallennus epäonnistuu. Luonnos tyhjennetään vasta session tallennuksen jälkeen. Jos tyhjennys epäonnistuu, tallennettu sessio säilyy ja Treeni tarjoaa tyhjennyksen uusinnan myös sivun päivityksen jälkeen. Uuden session tunniste perustuu luonnokseen, joten uusinta ei lisää toista sessiota.

Tallennusavaimet, session kentät ja aiempien sessioiden sisältö säilyvät. Samalle päivälle voi tallentua useita sessioita. Valmiin session aikaleimat sekä liikelokien sallinta ja kohdennettujen lämmittelyjen suodatus toimivat aiemmin käytetyillä säännöillä. SAFE-1:n päivävalinta, parseri, sarjaeditori, geneerinen ohjelmamalli, kestomallit, lämmittelyt, kuvamapping, Historia- ja Kehitys-tietomallit sekä navigaatioarkkitehtuuri säilyvät. F03–F06 kuuluvat muihin vaiheisiin.

### Tiedostot ja verifiointi

- Sovellus: `src/hooks/useGymFlowData.js`, `src/hooks/useLocalStorage.js`, `src/pages/Workout.jsx`.
- Testit: `tests/sessionSave.test.mjs`.
- Dokumentaatio: `docs/GYMFLOW_CONTEXT.md`, `docs/GYMFLOW_DEVELOPMENT_LOG.md`.
- `npm ci --cache /tmp/gymflow-safe2-npm-cache`, `npm run build` (Vite 8.0.13), `npm run lint` ja `git diff --check`: läpäisivät.
- `node tests/activeDraftProtection.test.mjs`: 8/8 läpäisi. `node --test tests/activeDraftProtection.test.mjs`: exit 0.
- `node --test tests/sessionSave.test.mjs`: 5/5 selainregressiota läpäisi. Paikallinen Vite, headless Chromium 156.0.8078.79 ja 390 × 844 CSS-pikselin mobiilinäkymä. Kertakäyttöisellä profiililla tarkistettiin onnistunut tallennus, kirjoitusjärjestys, tallennuskiintiö- ja käyttöestepoikkeukset, virheilmoitus ja uusinta, nopea kaksoisvahvistus, saman päivän sessiot, vanha data, virheellisen tallennuslistan säilyminen, osittainen tallennus, sivun päivitys ja Historia.
- Fyysinen Android- tai kosketuslaitetestaus jäi ajamatta. Toteutus ja Controller-itsetarkistus tehtiin samalla toimijalla.

### Rajat ja seuraava vaihe

Paikallinen tallennus voi estyä tai selain voi poistaa sen. Jos luonnoksen automaattitallennuskin epäonnistuu, edeltävät pysyvästi tallennetut tiedot jäävät selaimeen ja uusimmat muutokset voivat säilyä vain avoimen sivun muistissa. Samanaikaisten välilehtien kirjoituksia ei lukita. Seuraava vaihe on **SAFE-3**. SAFE-2:n yhdistäminen odottaa käyttäjän hyväksyntää.

## QA-BASE-1 — Verified baseline

Käyttäjän raportoima varmennettu `main`-revisio `bbf1c2d4ab0549f4a27a8de4a2315562dabbcde4`. `npm ci`, `npm run build`, `npm run lint` ja `npm run audit:images` läpäisivät. Kuva-auditoinnissa oli 0 kriittistä virhettä. SAFE-1 läpäisi 8/8, SAFE-2 5/5 ja koko regressiosarja 13/13.

## SAFE-3 — Reliable Active Draft Persistence

Päivä 2026-11-18. GitHubin `origin/main` vastasi QA-BASE-1:n SHA:ta `bbf1c2d4ab0549f4a27a8de4a2315562dabbcde4`. SAFE-1 (PR #3) ja SAFE-2 (PR #4) olivat mukana. Puhdas tehtävähaara `safe-3-reliable-active-draft` luotiin tästä revisiosta.

### Ongelma, toteutus ja tiedostot

AUDIT-001:n P1-virhe syntyi, kun käyttöliittymä näytti tallennuskuittausta React-tilan aikaleimasta ja storage-hook ohitti kirjoituspoikkeukset. Myös käsin tallennus päivitti vain aikaleiman.

- `src/hooks/useGymFlowData.js` käyttää olemassa olevaa `writeLocalStorage`-funktiota ja kuittaa onnistuneen kirjoituksen täsmälleen kirjoitetulle luonnosversiolle. Automaattitallennus käsittelee Reactin vahvistamia versioita ja peruu jonossa olevan kirjoituksen, jos versio vaihtuu tai luonnos suljetaan. Käsin tallennus yrittää kirjoittaa heti. Epäonnistuminen säilyttää muistissa olevan version ja viimeksi onnistuneen kuittauksen. Näytettävä virhe poistuu onnistuneella käsin tallennuksella tai seuraavan muokkauksen onnistuneella automaattitallennuksella. Demon nollaus yrittää edelleen tyhjentää tallennetun luonnoksen.
- `src/pages/Workout.jsx` näyttää tallentamattoman, tallennetun tai epäonnistuneen luonnoksen tilan. Tallennusvirheen voi uusia myös liikkeen tiedoista. SAFE-1:n vahvistus varoittaa tallentamattomista muutoksista. Peruutus säilyttää muistissa olevat muokkaukset ja vahvistettu vaihto hylkää ne nimenomaisesti.
- `tests/activeDraftSave.test.mjs` lisää kymmenen Chromium-regressiota, joissa tarkistetaan käyttöliittymän tila ja selaimeen tallennettu data. Kirjoitusvirheet ja jonossa olevat automaattitallennukset ohjataan deterministisesti.
- `docs/GYMFLOW_CONTEXT.md` ja `docs/GYMFLOW_DEVELOPMENT_LOG.md` kirjaavat lähtötilan, tallennussopimuksen, testitulokset ja rajat.

SAFE-2 kirjoittaa edelleen session synkronisesti ennen luonnoksen tyhjennystä. Luonnoksen jonossa oleva kirjoitus perutaan session tallentamisen jälkeen ennen tyhjennysyritystä. Tyhjennyksen uusinta, deterministinen sessiotunniste ja kaksoistallennuksen esto säilyvät. Tallennusavaimet ja datamallit säilyvät, myös vanhat luonnokset ilman valinnaisia kenttiä.

### Tarkistukset ja tulokset

| Komento | Tulos | Havainto |
| --- | --- | --- |
| `npm ci --cache /tmp/gymflow-safe3-npm-cache` | PASS | 181 pakettia lukitustiedostosta. |
| `npm run build` | PASS | Vite 8.0.13. |
| `npm run lint` | PASS | 0 virhettä, 0 varoitusta. |
| `npm run audit:images` | PASS | 0 kriittistä virhettä, 55 varoitusta. |
| `node tests/activeDraftProtection.test.mjs` | PASS | SAFE-1, 8/8. |
| `node tests/sessionSave.test.mjs` | PASS | SAFE-2, 5/5. |
| `node tests/activeDraftSave.test.mjs` | PASS | SAFE-3, 10/10. |
| `node --test tests/*.test.mjs` | PASS | 23/23 tapausta. Node raportoi 25/25, kun kaksi testien ryhmätason merkintää lasketaan mukaan. |
| `git diff --check` | PASS | Sallittujen tiedostojen diffissä ei whitespace-virheitä. |

Selainajot käyttivät headless Chromiumia 156.0.8078.79, paikallista Vite-palvelinta, 390 × 844 CSS-pikselin näkymää ja kertakäyttöisiä profiileja. Sandbox esti paikallisen kuunteluportin ensimmäisellä ajolla. Ajo onnistui hyväksytyllä localhost-käytöllä. Fyysistä Android- tai PWA-offline-testausta ei tehty.

### Rajat ja seuraava vaihe

Pysyvä kirjoitusesto jättää uusimmat muokkaukset avoimen sivun muistiin. Uudelleenlataus palauttaa viimeksi tallennetun version. Eri välilehtien kirjoituksia ei synkronoida ja selain voi poistaa paikallisen datan. Toteuttaja teki myös Controller-tarkistuksen. Käyttäjän hyväksyntä odottaa. Seuraava suositeltu vaihe on **SAFE-4A — Reset and Corrupted Data Protection**.

## SAFE-4A — Reset and Corrupted Data Protection

Päivä 2026-11-18. Varmennettu kohde `Vode72/gymflow-dashboard`, `origin/main` `4168250bab1df184c015a61f3be203929103aafe`. Git-historia ja GitHub vahvistivat SAFE-3:n PR:n #5 yhdistämisen. Puhdas tehtävähaara `safe-4a-reset-data-protection` luotiin tästä revisiosta.

### Lukuauditointi ennen muutoksia

- `App.jsx` pitää `useGymFlowData`-hookin samassa elinkaaressa Asetuksista Treeniin. Asetusten painike kutsui suoraan `resetLocalData`-funktiota ja pysyi Asetuksissa.
- `useLocalStorage` luki avaimen alustuksessa. Puuttuva avain, epäonnistunut JSON-jäsennys ja estetty luku päätyivät vara-arvoon. Yleinen tallennusefekti kirjoitti käytetyn arvon ensimmäisellä renderöinnillä ja arvojen muuttuessa. Profiili, ohjelma, liikepankki ja asetukset saattoivat ylikirjoittua heti. Liikkeiden kuvatunnisteiden täydennys tapahtui muistissa.
- Sessioiden yleinen automaattitallennus oli poistettu SAFE-2:ssa. Valmiin treenin tallennus luki uusimman listan ennen lisäämistä ja kuittasi session ennen luonnoksen tyhjennystä. JSON- tai lukuvirhe keskeytti tämän polun jo lähtötilanteessa. Tyhjennyksen epäonnistuessa tallennettua sessiota pystyi käyttämään uusinnan tunnistamiseen.
- Luonnoksen yleinen automaattitallennus oli poistettu SAFE-3:ssa. Käyttökelvottomasta lukemasta saattoi silti syntyä tyhjä muistivara-arvo. Treeni valitsee ensisijaisesti luonnoksen päivän ja luo tarvittaessa uuden luonnoksen. SAFE-3:n jonotettu kirjoitus ja käsin tallennus saattoivat korvata vanhan raakaversion tarkistamatta sitä.
- Vanha reset kirjoitti ohjelman, liikepankin, asetukset ja profiilin React-tilasta. Se kirjoitti sessiolistan ja luonnoksen suoraan sekä ohitti näiden kirjoitusvirheet. Se perui jonotetun luonnoskirjoituksen ja tyhjensi muistiluonnoksen jo kirjoitusvirheen sattuessa. Asetuksissa ei ollut vahvistusta tai tulosilmoitusta.

### Toteutus ja tiedostot

- `src/hooks/useLocalStorage.js` erottaa puuttuvan, kelvollisen, vioittuneen ja lukukelvottoman avaimen. Tallennusefekti jättää vioittuneen ja lukukelvottoman raakaversion suojaan sekä säilyttää puuttuvien avainten oletusalustuksen. Kelvollista raakaversiota ei muotoilla uudelleen sivua ladattaessa.
- `src/hooks/useGymFlowData.js` tarkistaa rakenteet näkymien ja kirjoitusten tarvitsemilta osin. SAFE-2:n kirjoitusjärjestys sekä SAFE-3:n versioihin sidottu tallennus ja uudelleenyritys säilyvät. Demopalautus esilukee sessiot, luonnoksen ja palautettavat kolme avainta. Se säilyttää profiilin ja sessiot tavutarkasti. Luonnoksen yhteensopivuus perustuu aktiiviseen demopäivään, sille kuuluviin liikkeisiin ja kirjaustyyppiin. Luonnoksesta itsestään renderöitävät kohdennetut lämmittelyt voivat säilyä. Hylkäys edellyttää erillistä hyväksyntää samalle muisti- ja raakaversiolle. Vahvistetun hylkäyksen kirjoitus tulee viimeisenä ja peruu jonotetun tallennuksen onnistuttuaan.
- `src/pages/Settings.jsx` näyttää kaksi vahvistusaskelta tarvittaessa, käyttää nykyisiä dialogi- ja painiketyylejä ja torjuu kaksoisaktivoinnin. Onnistuminen näkyy vasta synkronisten kirjoitusten jälkeen. Epäonnistuessa kirjoitetut avaimet palautetaan mahdollisuuksien mukaan alkuperäisiin raakaversioihin. Epävarma peruminen ilmoitetaan erikseen.
- `tests/resetDataProtection.test.mjs` kattaa T01–T15 käyttöliittymässä ja tarkastaa localStorage-arvot. Virheet injektoidaan testiselaimessa.
- `docs/GYMFLOW_CONTEXT.md` ja tämä loki päivittävät nykytilan ja säilyttävät aiemman kehityshistorian.

### Tarkistukset ja tulokset

| Komento | Tulos | Havainto |
| --- | --- | --- |
| `npm ci --cache /tmp/gymflow-safe4a-npm-cache` | PASS | 181 pakettia lukitustiedostosta. |
| `npm run build` | PASS | Vite 8.0.13. |
| `npm run lint` | PASS | 0 virhettä, 0 varoitusta. |
| `npm run audit:images` | PASS | 0 kriittistä virhettä, 55 aiempaa varoitusta. |
| `node tests/activeDraftProtection.test.mjs` | PASS | SAFE-1, 8/8. |
| `node tests/sessionSave.test.mjs` | PASS | SAFE-2, 5/5. Node raportoi 6/6 ryhmän kanssa. |
| `node tests/activeDraftSave.test.mjs` | PASS | SAFE-3, 10/10. Node raportoi 11/11 ryhmän kanssa. |
| `node tests/resetDataProtection.test.mjs` | PASS | SAFE-4A, 15/15. Node raportoi 16/16 ryhmän kanssa. |
| `node --test tests/*.test.mjs` | PASS | 38/38 tapausta. Node raportoi 41/41 kolmen ryhmän kanssa. |
| `git diff --check` | PASS | Tarkistettu myös stagingissa. Vain kuusi sovittua tiedostoa muuttui. |

Selainajot käyttivät headless Chromiumia 156.0.8078.79, paikallista Vite-palvelinta, 390 × 844 CSS-pikselin näkymää ja kertakäyttöisiä profiileja. Ensimmäisten SAFE-4A-ajojen testidata ja Storage-vikojen testieristys korjattiin. Lopulliset ajot läpäisivät.

### Rajat ja seuraava vaihe

localStorage ei tarjoa atomista kirjoitusta usealle avaimelle. Jos palautus ja sen peruminen molemmat epäonnistuvat, tallennustila voi jäädä osittain palautetuksi. Välilehtien samanaikainen käyttö, selaimen poistama data ja avoimen sivun muistissa olevat tallentamattomat muokkaukset ovat jäljellä olevia riskejä. Käynnistyksessä lukukelvottomaksi tai vioittuneeksi havaittu luonnos edellyttää uudelleenlatausta ennen sen turvallista korvaamista. Fyysistä Android- tai PWA-offline-QA:ta ei tehty. Toteuttaja teki myös Controller-itsetarkistuksen. Seuraava vaihe on **SAFE-4B — Multi-tab Conflict Protection**.

## SAFE-4B — Single Active Workout Window & Conflict Protection

Päivä 2026-11-18. Repository `Vode72/gymflow-dashboard`, lähtö `origin/main` `0a315548c8fc8f7dc0eccf9d148af4e69f426424` (SAFE-4A yhdistetty PR #6). Työhaara `safe-4b-single-active-workout`.

### Auditointi ennen toteutusta

- `Workout.jsx` käynnistää luonnoksen ja välittää treenin, liikkeiden ja lämmittelyjen muutokset `useGymFlowData.js`:lle. SAFE-1 sitoo päivänvaihtovahvistuksen samaan luonnokseen. SAFE-3 palauttaa luonnoksen avaimesta `gymflow_active_draft`, jonottaa commitoidun React-version automaattitallennuksen ja tunnistaa virheet.
- SAFE-2 lukee ja kirjoittaa valmiit sessiot avaimessa `gymflow_sessions`. Tallennettu sessio on Historian ja Kehityksen lähde. Session tunniste perustuu luonnokseen, joten luonnoksen siivouksen uudelleenyritys ei lisää kaksoiskappaletta.
- SAFE-4A:n `Settings.jsx` kutsuu samasta datakoukusta demopalautusta. Palautus tarkistaa raakadatan, säilyttää profiilin ja sessiot, pyytää erillisen luonnoksen hylkäysvahvistuksen ja yrittää perua osittaiset reset-kirjoitukset.
- Lähtökoodissa oli luonnoksen `updatedAt`, mutta ei ikkunatunnistetta, hallintalukkoa, storage-tapahtumien kuuntelua tai samaan luonnostunnisteeseen tehtyjen raakaversioiden vertailua. Nykyinen regressioympäristö käytti Nodea, Viteä ja Chromiumin CDP:tä. SAFE-4B:n ajoon lisättiin Firefoxin WebDriver BiDi -tuki.

### Toteutus ja tiedostot

| Tiedosto | Muutos |
| --- | --- |
| `src/hooks/workoutWindow.js` | Eksklusiivinen Web Lock elää omistavan dokumentin ajan. BroadcastChannel välittää siirtopyynnön ja ilmoituksen tallentamattomasta versiosta. Odotuksen peruminen koskee pyytäjän jonopaikkaa. |
| `src/hooks/useGymFlowData.js` | Yhteinen kirjoitusoikeus autosavelle, käsin tallennukselle, valmistumiselle ja resetille. Luonnoksen raakatavut tarkistetaan ennen tallennusta. Jonotetut tallennukset sidotaan aktiiviseen hallintajaksoon ja muistiversioon. Handoff lukee uusimman luonnoksen, sessiot ja treenin käyttämän ohjelman sekä liikepankin ennen editorin avaamista. |
| `src/hooks/useLocalStorage.js` | Synkronisesti tallennettu reset-tulos kuitataan React-tilaan ilman uutta automaattista reset-kirjoitusta. Puuttuvien avainten oletusalustus säilyy. |
| `src/pages/Workout.jsx` | Lukutila, tallennetun luonnoksen yhteenveto, tallennus- ja lukuajat, hallintapyyntö sekä näkyvät virhetilat. Ristiriidassa paikallinen luonnos on luettavissa ilman muokkausta. |
| `tests/workoutWindow.test.mjs` | Kahdeksan monivälilehtiskenaariota, Vite, eristetty selainprofiili sekä Chromium/CDP- ja Firefox/BiDi-ajurit. |
| `tests/activeDraftProtection.test.mjs`, `tests/activeDraftSave.test.mjs` | SAFE-1 testaa vahvistuksen ja uuden muistiversion järjestyksen, SAFE-3 tarkistaa vanhan luonnoksen yhteensopivuuden ja valinnaisen `savedAt`-metatiedon. |
| `docs/GYMFLOW_CONTEXT.md`, tämä loki | Päivitetty nykytila, tulokset ja rajat. |

Jos luonnos on muuttunut, omistaja säilyttää lukon ja pyytäjä saa tiedon tallentamattomista muutoksista. Käyttäjä voi tallentaa omistavassa ikkunassa ja pyytää hallintaa uudestaan. Kun omistaja luovuttaa, sen kirjoitusoikeus poistuu ennen lukon vapauttamista. Jos uusi ikkuna ei voi lukea luonnosta tai sessioita turvallisesti, se jää lukutilaan. Viiden sekunnin pyyntöaika suojaa käyttöliittymää pitkältä odotukselta. Myös vastaamaton omistaja säilyttää oikeutensa niin kauan kuin selain pitää lukkoa. Kun selain vapauttaa lukon, pyyntö voi onnistua ilman viestiä aiemmalle omistajalle.

Tallennus onnistuu nykyisillä avaimilla. `gymflow_active_draft` saa valinnaisen `savedAt`-kentän, joka tallennetaan samassa kirjoituksessa luonnoksen kanssa. Sitä ei kopioida valmiiseen sessioon. Vanhasta luonnoksesta puuttuva tallennusaika näkyy tuntemattomana. Session valmistuminen lukee ajantasaisen sessiolistan ja lisää session olemassa olevan sisällön perään. Luonnoksen eri raakaversio estää sen korvaamisen, vaikka luonnostunniste olisi sama. Tallennetun session ja luonnoksen tyhjennyksen välinen kirjoitusjärjestys sekä resetin perumisyritys säilyvät.

### Testit

| Tarkistus | Tulos |
| --- | --- |
| `npm ci --cache /tmp/gymflow-npm` | Läpäisi, 181 pakettia lukitustiedostosta. |
| `npm run build`, `npm run lint`, `git diff --check` | Läpäisivät. Vite 8.0.13. |
| `npm run audit:images` | Läpäisi, 0 kriittistä virhettä ja 55 aiempaa varoitusta. |
| SAFE-1, SAFE-2, SAFE-3, SAFE-4A | 8/8 + 5/5 + 10/10 + 15/15. Nodessa yhteensä 41/41 ryhmämerkinnät mukaan luettuina. |
| SAFE-4B, Chromium 156.0.8078.79 | 8/8. |
| SAFE-4B, Google Chrome 158.0.8127.36 | 8/8 erillisellä Chrome-binäärillä. |
| SAFE-4B, Firefox ESR 153.5.1 | 8/8 Firefox-binäärillä ja geckodriver 0.36.0:lla. Kontin käyttäjänimiavaruuden rajoitus edellytti testiajossa `MOZ_DISABLE_CONTENT_SANDBOX=1`-asetusta. |
| SAFE-4B, Microsoft Edge 157.0.4341.60 | 8/8 erillisellä Edge-binäärillä. |
| SAFE-4B, Opera | Ei ajettu. Opera-binääri puuttui, ja jakelupalvelimien kautta tehty hankinta estyi HTTP 403:een. |

SAFE-4B ajettiin komennolla `node tests/workoutWindow.test.mjs`. Chromium-pohjaisen binäärin voi valita `CHROMIUM_BIN`-muuttujalla. Firefoxin binäärin ja ajurin voi valita `FIREFOX_BIN`- ja `GECKODRIVER_BIN`-muuttujilla. Ajoissa käytettiin headless-selaimia, paikallista Viteä ja 390 × 844 CSS-pikselin näkymää. Vastaamaton omistaja simuloitiin poistamalla viestikanava käytöstä, minkä jälkeen testattiin lukon saanti omistajan sulkemisen jälkeen. Fyysistä mobiili-, offline-PWA- tai selainprosessin kaatumistestiä ei tehty.

### Rajat ja seuraava vaihe

- Web Locks suojaa saman originin ja selainprofiilin SAFE-4B-ikkunoita. Vanhalla sovellusversiolla auki olevat välilehdet ja muut lukkoa käyttämättömät kirjoittajat voivat ohittaa lukon. Odottamaton raakaversion muutos estää ylikirjoituksen, kun se havaitaan ennen kirjoitusta.
- Ilman Web Locksia treeni ja demopalautus ovat lukutilassa myös yhdellä ikkunalla. Atomista omistajaa ei voida varmistaa. Kun vain BroadcastChannel puuttuu, yksittäinen ikkuna voi silti saada vapaan Web Lockin.
- Selain voi menettää muistissa olevan kirjoittamattoman version kaatumisessa. Sivulta poistumisesta pyydetään selaimen varoitus, kun versio on tallentamatta. Selaimen varoituksen näkyminen riippuu selaimesta ja käyttäjän vuorovaikutuksesta.
- Usean avaimen localStorage-kirjoitus voi epäonnistua osittain. Suoja ei ulotu muihin laitteisiin tai profiileihin. Yleistä asetus- tai profiilimuokkausta ei lukita.
- Avaa Opera QA:ssa kaksi välilehteä samaan HTTPS-originiin. Kirjaa luonnos A:ssa, varmista B:n lukutila, aikaleimat, Historia ja Kehitys. Pyydä hallinta B:ssä, varmista uusimman luonnoksen avautuminen sekä A:n kirjoitusesto. Sulje omistaja ja pyydä hallintaa uudelleen. Tarkista lisäksi tallennusvirhe, valmiin session ilmestyminen Historiaan sekä SAFE-4A:n palautussuoja.

Toteuttaja teki Controller-itsetarkistuksen. Seuraava suositeltu vaihe on Opera QA ja sen jälkeen **MOBILE-1C**. Käyttäjän hyväksyntä odottaa.

## QA-OPERA-1 — Opera Browser Smoke Test

Päivä 2026-11-18. Tila **BLOCKED**. Repository `Vode72/gymflow-dashboard`. Lähtöhaara `work` oli puhdas ja commitissa `a044f79` (PR #1). Haettu `origin/main` oli `414c3602855b10d351f9544738c34aff87d9ee2f`, PR #7:n merge-commit. Työhaara `qa-opera-1` luotiin tästä commitista erilliseen työpuuhun. Muutokset koskevat vain master-kontekstia ja tätä kehityslokia.

### Ympäristö ja Opera-tapaukset

Codex Cloud, Debian GNU/Linux 13, Node 24.22.1 ja npm 11.9.0. Paikallinen Vite palveli automatisoituja selainregressioita osoitteessa `127.0.0.1` eristetyillä Chromium-testiprofiileilla. Opera-binääriä tai Opera-pakettia ei löytynyt. Virallisten osoitteiden `www.opera.com`, `download.opera.com` ja `deb.opera.com` yhteydet estyivät välityspalvelimen HTTP 403 -vastaukseen. Opera-versiota, Web Locks API:a ja BroadcastChannelia ei voitu todentaa. Testeissä käytettiin erillistä testidataa.

| Tapaus | Opera-tulos |
| --- | --- |
| QA-OPERA-1.1 — Yksi kirjoittava välilehti | Ei ajettu. |
| QA-OPERA-1.2 — Luonnoksen yhteenveto, aikaleimat ja hallintapyyntö | Ei ajettu. |
| QA-OPERA-1.3 — Hallinnan siirto ja luonnoksen luku | Ei ajettu. |
| QA-OPERA-1.4 — Tallentamattomien muutosten suoja | Ei ajettu. |
| QA-OPERA-1.5 — Aiemman omistajan kirjoitus- ja autosave-esto | Ei ajettu. |
| QA-OPERA-1.6 — Lukon vapautuminen ja luonnoksen palautus | Ei ajettu. |
| QA-OPERA-1.7 — Valmis sessio, Historia ja Kehitys | Ei ajettu. |
| QA-OPERA-1.8 — Demopalautus ja tallennusvirheet | Ei ajettu. |

### Ajetut tarkistukset

| Komento | Tulos |
| --- | --- |
| `npm ci --no-audit --no-fund` | Exit 0, 181 pakettia lukitustiedostosta. |
| `CHROMIUM_BIN=/usr/bin/chromium node --test tests/*.test.mjs` | Exit 0. SAFE-1 8/8, SAFE-2 5/5, SAFE-3 10/10, SAFE-4A 15/15, SAFE-4B 8/8. Node raportoi 50/50 ryhmät mukaan lukien. Selainregressioissa Chromium 156.0.8078.79. |
| `npm run build` | Exit 0, Vite 8.0.13. |
| `npm run lint` | Exit 0. |
| `npm run audit:images` | Exit 0, 0 kriittistä virhettä ja 55 varoitusta. |
| `git diff --check` | Exit 0. |

Opera-yhteensopivuus jää avoimeksi kaikissa kahdeksassa tapauksessa. Jatka ympäristössä, jossa on virallinen Opera-binääri. Varmista versio ja selainrajapinnat ja aja 1.1–1.8 samalla localhost- tai HTTPS-originilla eristetyssä Opera-profiilissa. Suositeltu seuraava kehitysvaihe on **MOBILE-1C** Opera QA:n läpäisyn jälkeen.

## GF-BASE-001 — Project and Research Baseline Consolidation

- **Date and revision.** 2026-12-02. Audit and fetched main matched at `c20a79cceca4e723c1c001749c41b1947c1a3c19` (QA-OPERA-1). The initial clean local main `fbf4dfabf7e7ebc64d5712348fe97e291b842564` was 16 commits behind. The task branch was created from fetched main.
- **Scope and decisions.** Documentation only. Recorded the 46 approved GF-AUDIT-002 decisions, nine audit findings, authoritative roadmap, native verification framework and preliminary thesis evidence. Aligned public feature claims, Node requirements, DUR-1B and the seven-role target workflow. App behavior remains on the original baseline.
- **Modified.** README.md, AGENTS.md, GYMFLOW_CONTEXT.md, GYMFLOW_AGENT_WORKFLOW.md, GYMFLOW_DEVELOPMENT_LOG.md and GYMFLOW_THESIS_NOTES.md.
- **Created.** GYMFLOW_DECISIONS.md, GYMFLOW_ROADMAP.md, GYMFLOW_AGENT_VERIFICATION.md, and thesis/RESEARCH_PLAN.md, EVIDENCE_LOG.md, METRICS.csv, SOURCES.md, AGENT_OBSERVATIONS.md and USER_TEST_PLAN.md under docs.
- **Execution.** Approved single Codex actor in Windows PowerShell with Git and GitHub connector. Roles performed sequentially with zero launched subagents. Runtime version and timing unavailable. Controller review is self-review.
- **Checks.** Repository preflight, static source and history inspection, documentation scope/diff/links/identifiers and research CSV validation. See delivery report for final staged checks and Git references.
- **Application checks.** Build, lint and image audit NOT RUN for documentation-only scope. Browser/mobile QA, native runtime and participant testing NOT RUN. Historical results remain in their original entries.
- **Remaining.** HIST-SAFE-1 and PROG-1, PWA and CI implementation, Opera verification and native-agent configuration/runtime. See [finding details](GYMFLOW_DECISIONS.md#gf-audit-002-findings).
- **Next recommended step.** GF-AGENT-002A, current official OpenAI agent configuration verification, after owner review and approval.

## GF-AGENT-001 — Agent & Project Management Foundation

- **Lähtötila ja toteutus.** 2026-12-03. Puhdas Cloud-työpuu vastasi GitHubin `main`-revisiota `8428b28dd3f127d92e2a405cb859144f3e33e1aa`. [GF-BASE-001:n PR #9](https://github.com/Vode72/gymflow-dashboard/pull/9) oli yhdistetty. Luokka L, sillä tehtävä muuttaa koko kehitystyönkulun. Sovellus ja hyväksytyt tuotepäätökset ovat alkuperäisellä lähtötasolla.
- **Viite.** MealFlown MF-AGENT-009 ja MF-AGENT-010 antoivat mallin erilliselle Cloud-todennukselle, Project Manager / Controller -vastuulle, viidelle erikoistuneelle roolille, S/M/L-luokitukselle ja hyväksymisporteille. Sovelluskohtaiset ratkaisut kuuluvat omiin projekteihinsa.
- **Ympäristö ja roolit.** Codex Cloud Linux, `codex-cli 0.172.0-alpha.2`, `CLOUD_DELEGATED`. `/root/planner` tunnisti viisi polkua ja laati rajatun suunnitelman. `/root/implementer` rajasi tiedostot lukutehtävässä ja kirjoitti myöhemmin omalla kirjoitusvuorollaan rekisterin, viisi roolia, AGENTS.md:n ja työnkulun. Implementerin TOML-, whitespace- ja Pandoc-tarkistukset läpäistiin. `/root/qa` tunnisti todelliset build-, lint-, image audit- ja regressiokomennot ja varmisti AC09:n roolipolut. `/root/documentation` tunnisti oikeat dokumenttikohteet lukutehtävässä ja päivitti ne erillisellä kirjoitusvuorolla. `/root/reviewer` katselmoi rajatun TOML-diffin ja varmisti kuvaukset, polut, ohjeet ja roolirajat ilman korjauslöydöksiä.
- **Dokumentointi ja tarkistusten tila.** [Työnkulku](GYMFLOW_AGENT_WORKFLOW.md), [varmennus](GYMFLOW_AGENT_VERIFICATION.md), [tiekartta ja backlog](GYMFLOW_ROADMAP.md), [päätösten soveltaminen](GYMFLOW_DECISIONS.md#gf-agent-001--current-applicability), tekninen konteksti, README ja tämä loki kuvaavat voimassa olevan mallin ja säilyttävät aikaisemman historian. Lopullinen riippumaton QA ja katselmointi seuraavat dokumentointia. Niiden tulokset ja tarkistettu diff kirjataan toteutusraporttiin ja PR:ään.
- **Varmennuksen rajat.** Windowsin natiiviroolien varmennus NOT RUN – LOCAL ONLY. Cloud-lukutehtävät kohdistuivat välitettyihin rooliohjeisiin. Codexin globaaleja asetuksia ja projektin luottamusasetuksia ei muutettu. Sovelluksen lint, build, kuva-auditointi, regressiot ja selain-/mobiilitestaus NOT RUN, koska diff koskee agenttikonfiguraatiota ja dokumentaatiota.
- **Tutkimusrelevanssi ja seuraava vaihe.** Roolien luovutukset ja riippumaton katselmus ovat prosessinäyttöä. Tuottavuutta tai vaikutusta regressioihin ei mitattu. Seuraava ehdotettu tehtävä on GF-AGENT-003A Product Ownerin katselmoinnin jälkeen.


## GF-AGENT-002A + GF-AGENT-003A — Local native verification

- **Date and base.** 2026-12-03. Class M (Medium) agent verification and documentation. Verified PR #10 merged at `fd3d30a76599e91ebcf231cadf7436ece21ba2b8`, also the observed remote main tip.
- **Execution.** The Controller checked the Git baseline, official OpenAI documentation, Windows toolchain and five registry paths. Python 3.15.2 parsed six TOML files. The local Codex CLI 0.172.0 Planner probe reported that project configuration was disabled because the project was untrusted in that process. No native role result or identifier was verified. Independent QA and Reviewer were unavailable. See the [verification record](GYMFLOW_AGENT_VERIFICATION.md#gf-agent-002a--gf-agent-003a-local-windows-evidence).
- **Remaining work.** Confirm the effective project layer in a local CLI session and complete the five role launches, evidence capture and independent diff checks. Build, lint, image audit, regression, browser and mobile tests are NOT RUN for this documentation-only step.
- **Research relevance.** The record distinguishes static configuration, prior Cloud delegation and runtime behavior observed in Windows. The trust warning identifies a reproducibility condition. No productivity metrics were collected.

## GF-AGENT-003A-R4 — Documentation and final review

- **Date, baseline and scope.** 2026-12-03. Class S, documentation only. Branch `chore/gf-agent-003a-local-native-verification`, HEAD `fd3d30a76599e91ebcf231cadf7436ece21ba2b8`. Product Owner supplied successful `git status --short --branch`, `git rev-parse HEAD`, `git diff --stat`, `git diff --cached --stat` and `git diff --check` from ordinary PowerShell. Baseline had four unstaged documents, 53 insertions, 6 deletions, no staged changes and no whitespace findings. The Controller separately confirmed the branch, revision and four baseline SHA-256 values by direct reads.
- **Documented results.** GF-AGENT-002A official support remains PARTIAL, with STATIC CONFIGURATION PASS and five roles registered. Historical CLOUD_DELEGATED PASS 5/5 precedes LOCAL_NATIVE functional PASS 5/5 from R1–R2. All five agents described their project role instructions and delivered their read-only results to the Controller. Peak concurrency was three and delegation depth was one. Runtime attribution remains PARTIAL. Earlier PowerShell CLI `0.172.0` and current command environment, runner and app-server observations of `0.167.0` are recorded separately. [Verification matrix and IDs](GYMFLOW_AGENT_VERIFICATION.md#gf-agent-003a-r1r4-local-main-session-evidence)
- **R3 result and operating decision.** Git ownership diagnostics PASS. The Windows owner and `CodexSandboxOffline` command identity differ. Available `safe.directory` paths fail to match the current root in Git for Windows `2.43.0.windows.1`. Four documentation hashes remained unchanged in R3. Use the owner's ordinary PowerShell for Git verification and separately authorized publication while sandbox Git operations remain blocked. Settings, ownership and permissions were not changed.
- **R4 execution and review.** Native Documentation `/root/r4_documentation` updated [verification](GYMFLOW_AGENT_VERIFICATION.md), [technical context](GYMFLOW_CONTEXT.md), this development log and the [roadmap](GYMFLOW_ROADMAP.md) as the sole writer. Independent QA and Reviewer are pending at the write freeze. Both receive the same hashed document contents, with results and snapshot identifier recorded in the Controller's report. Final Git status, diff and `git diff --check` remain due in the owner's PowerShell. Build, lint, image audit and application regressions are NOT RUN for documentation-only scope.
- **Research relevance and next step.** The role handoffs, runtime attribution boundary and Git ownership diagnosis provide qualitative process evidence. Productivity and regression effects were not measured. GF-AGENT-003A remains PARTIAL overall. After the R4 review and owner Git verification, GF-AGENT-003B is the next proposed verification subject to separate authorization. GF-AGENT-003C–003E remain on the roadmap.

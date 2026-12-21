# Microsoft 365 Copilot Luotsissa — vaihe vaiheelta

Päivitetty 21.12.2026 · Luotsi 0.1.5 · Windows ja macOS

Luotsin Microsoft 365 Copilot -asetuspolku käyttää Copilot CLI:tä. Se on eri ohjelma kuin selaimen Copilot tai Microsoft Copilot -työpöytäsovellus. GitHub Copilot ja Microsoft 365 Copilot käyttävät samaa CLI-agenttia, mutta tilit ja käyttöoikeudet ovat eri asioita.

**Tila: rajattu esikatselu.** Luotsin asetussivu ja CLI:n avaus on toteutettu ja testattu ilman oikeaa Microsoft 365 -tiliä. Microsoft 365 -kirjautumista, Entra-tilan tunnistusta ja oikeaa mallikutsua ei ole vielä varmennettu Luotsissa. Tämä ohje ei ole lupaus kaikkien organisaatiotilien toimivuudesta.

## Ennen aloittamista

**Tarvitset soveltuvan Microsoft 365 Copilot -tilauksen.** Kyseessä on Microsoftin maksullinen palvelu: oikean lisenssin pitää olla määritetty työtilillesi. Tavallinen Microsoft 365 -tilaus, ilmainen Copilot-chat tai Copilot CLI:n asentaminen ei anna tätä käyttöoikeutta. Varmista tarkka tilaus ja esikatseluoikeudet ylläpitäjältä ennen käyttöönottoa; Copilot-tilaus ei yksin takaa CLI-käyttöä tai kaiken käytön sisältymistä tilauksen hintaan.

Microsoft 365 -mallit vaativat virallisen ohjeen mukaan Copilot CLI:n version 1.0.113 tai uudemman Windowsissa tai macOS:ssä, soveltuvan organisaation Microsoft 365 Copilot -käyttöoikeuden ja Frontier-saatavuuden. Organisaation ylläpitäjän pitää sallia Microsoft Copilot Code -kulutuskäytäntö, Copilot Frontier ja GitHub Copilot access (Frontier). Tarkista ajantasaiset ehdot [virallisesta kirjautumisohjeesta](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli).

**Sinä tai organisaatiosi vastaatte palveluntarjoajan maksuista ja käyttörajoista.** Kulutuskäytäntö voi tarkoittaa käytön mukaan laskutusta. Luotsi ei sisällä Copilot-tilausta, maksa mallikutsuja tai muuta ylläpitäjän asetuksia. Luotsin mukana ei toimiteta minkään organisaation nimeä tai tilitietoja.

## 1. Asenna Copilot CLI

Valitse yksi seuraavista asennustavoista. Jos Luotsissa näkyy Copilotin **Asenna**-painike, voit käyttää sitä. Pelkkä Copilot-työpöytäsovellus ei riitä.

### Windows: PowerShell ja WinGet

Avaa Windowsin Käynnistä-valikosta **PowerShell**. Anna:

```powershell
winget install GitHub.Copilot
```

Seuraa asentimen ohjeita. Sulje ja avaa pääte uudelleen asennuksen jälkeen. Sulje myös Luotsi kokonaan ja avaa se uudelleen, jotta se havaitsee uuden komentopolun.

### macOS: Homebrew

Jos Homebrew on jo asennettu, avaa **Pääte** ja anna:

```sh
brew install --cask copilot-cli
```

Sulje ja avaa pääte sekä Luotsi uudelleen asennuksen jälkeen. Luotsin macOS-pakettia ei ole vielä varmennettu tässä julkaisussa.

### Vaihtoehto: npm

Jos koneellasi on jo Node.js 22 tai uudempi, voit käyttää WinGetin tai Homebrew'n sijaan komentoa:

```sh
npm install -g @github/copilot
```

Katso tarvittaessa [CLI:n virallinen asennusohje](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli). Älä muuta organisaation asennusrajoituksia omin päin.

Jos asensit CLI:n Luotsin kautta, käytä Luotsin **Avaa Copilot CLI** -painiketta. Versio 0.1.5 käynnistää ladatun ohjelman suoraan ja asettaa sen komentopolun avautuvaan päätteeseen. Erillinen pääte ei välttämättä löydä tätä Luotsin omaa asennusta PATH-polultaan.

## 2. Tarkista asennus

Anna PowerShellissä tai macOS:n päätteessä:

```sh
copilot --version
```

Komennon pitää tulostaa versionumero. Microsoft Entra -tuki vaatii vähintään version **1.0.113**. Jos komentoa ei tunnisteta, asennus tai komentopolku ei ole vielä kunnossa; jatka alla olevasta vianhausta.

## 3. Avaa Copilot CLI Luotsista

1. Avaa **Asetukset → Botit → Lisää mallipalvelu**.
2. Hae **Microsoft 365 Copilot** ja avaa se. Sama valinta on ensikäynnistyksen tekoälyvalinnassa.
3. Laita agentin kytkin päälle ja valitse **Tarkista uudelleen**.
4. Paina **Avaa Copilot CLI**.

Jos ikkunaan jää tavallinen Windowsin `C:\Users\…>`-kehote, kirjoita ensin:

```sh
copilot
```

Paina Enter ja odota Copilot CLI:n omaa näkymää. Jos ohjelma pyytää vahvistamaan kansion luotettavuuden, hyväksy vain itse valitsemasi ja tuntemasi kansio.

## 4. Kirjaudu omalla työtilillä

Kirjoita **Copilot CLI:n sisällä**, ei tavalliseen Windowsin komentokehotteeseen:

```text
/login
```

1. Paina Enter.
2. Valitse **Your organization (Microsoft Entra)**, jos valinta on tarjolla.
3. Seuraa CLI:n ohjeita ja kirjaudu selaimessa omalla työtililläsi.
4. Palaa CLI:hin ja odota kirjautumisen valmistumista.

Komento `copilot login` on oletusarvoisesti GitHub-kirjautumista varten. Microsoft 365 -polussa käytetään interaktiivisen CLI:n `/login`-valikkoa ja Microsoft Entra -vaihtoehtoa. Luotsi ei pyydä kopioimaan salasanaa tai tokenia sovellukseen, GitHubiin tai tukipyyntöön.

## 5. Tarkista mallit ja palaa Luotsiin

Anna CLI:n sisällä:

```text
/model
```

Valitse käyttöoikeuksillesi sallittu malli. Palaa Luotsiin, paina **Tarkista uudelleen** ja valitse Copilot CLI agentiksi. Keskustelun **Malli ja palvelu** -valinta näyttää agentin Luotsille tarjoamat vaihtoehdot. Aloita halutessasi pienellä tehtävällä ilman luottamuksellista sisältöä; mallikutsu voi olla maksullinen.

Microsoft- ja GitHub-valinnat käyttävät samaa CLI-agenttia. CLI:n aktiivinen tili ja malli ratkaisevat käytettävän palvelun. Microsoft 365 -asetussivun avaaminen Luotsissa ei itsessään vaihda niitä.

## Jos jokin ei toimi

### Ikkuna avautuu, mutta mitään ei tapahdu

Jos näkyy tavallinen komentokehote, kirjoita `copilot` ja paina Enter. Anna vasta Copilot CLI:n sisällä `/login`. Tyhjä CMD-ikkuna ei tarkoita, että olet kirjautunut.

### Komentoa copilot ei tunnisteta

Asenna CLI kohdan 1 mukaan. Avaa pääte ja Luotsi uudelleen. Tarkista `copilot --version`. Jos asennus on organisaation estämä tai WinGet/Homebrew puuttuu, käytä virallista asennusohjetta tai pyydä ylläpitäjää asentamaan ohjelma.

### Microsoft Entra -vaihtoehto puuttuu

Tarkista CLI:n versio ja organisaation oikeudet. Tavallinen Microsoft 365 -tilaus ei yksin takaa tätä esikatselutukea. Pyydä ylläpitäjää tarkistamaan Frontier-, CLI- ja kulutusasetukset. Luotsi ei voi myöntää näitä oikeuksia.

### CLI toimii, mutta Luotsi näyttää Not logged in / Ei kirjautunut

Luotsin peritty kirjautumistilan tunnistus painottuu GitHub-tilaan. Entra-tilin tunnistus voi olla puutteellinen. Älä vaihda toisen henkilön tunnuksiin tai kopioi tokenia kiertääksesi ilmoituksen. Raportoi CLI:n versio ja virheilmoitus ilman salaisia arvoja; Microsoft 365 -toimivuus on vielä varmennettava.

### Haluan käyttää GitHub Copilotia

Valitse GitHub Copilot -kirjautuminen ja oma GitHub-tilisi, jolla on tarvittava Copilot-käyttöoikeus. Tämä on erillinen käyttöoikeuspolku; Microsoft 365 -tilaus ei automaattisesti sisällä GitHub Copilot -tilausta.

## Viralliset lähteet

Tarkistettu 21.12.2026. Esikatselun ehdot voivat muuttua.

- [Copilot CLI:n asennus](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- [Kirjautuminen ja Microsoft Entra -edellytykset](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli)
- [Copilot CLI:n ACP-palvelin](https://docs.github.com/en/copilot/reference/copilot-cli-reference/acp-server)

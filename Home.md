# Windows-komentotulkki
Windows-järjestelmässä voidaan suorittaa käyttöjärjestelmän komentoja komentotulkin avulla.
Komennot muistuttavat pitkälti vanhoja **DOS**käyttöjärjestelmän (Disk Operating System) komentoja.
Tästä syystä puhutaan usein DOS-komennoista.

# PowerShell-tulkki
Nykyisin Windows-käyttöjärjestelmän mukana tulee oma ohjelmointikieli, jonka on tarkoitus korvata vanhempi komentotulkki, josta puuttuvat kunnolliset ohjelmarakenteet, kuten silmukat. PowerShell on tarkoitettu komentojen suorittamisen automatisointiin ja siinä voi halutessaan käyttää varsinaisten Powershell-komentojen sijaan tutumpia DOS- tai Linux-komentoja.

| CMD/DOS | Powershell | Linux | Tarkoitus |
|---|---|---|---|
md | md | mkdir | Luo uuden hakemiston esim. `md libraries`
cd | Set-Location | cd | Vaihtaa hakemistoa, esim. `cd C:\Users\Admin` `.` on nykyinen hakemisto, `..` ylemmän tason hakemisto.
rd | Remove-Item | rd | Poistaa hakemiston, esim. `rd huuhaa`
dir | Get-ChildItem | 1s | Näyttää hakemiston sisällön, esim `dir C:\Users\Admin\Pictures`
type | Get-Content | cat | Tulostaa tekstitiedostojen sisällön, esim. `type requirements.txt`
copy | Copy-Item | cp | Kopioi tiedoston toiseen hakemistoon, esim. `Copy requirements.txt C:\Varmistukset\requirements.old`
del | Remove-Item | rm | Poistaa tiedoston, esim. `del requirements.txt`

> ⚠️ Samasta PowerShell komentosovelmasta (Commandlet) saattaa olla useita aliaksia. 
Esimerkiksi Remove-Item poistaa sekä hakemistoja että tiedostoja. Siksi siihen on tehty aliakset sekä tiedoston että hakemiston poistamista varten. Alkuperäisessä DOS-käyttöjärjestelmässä tarvittiin erilliset komennot tiedoston ja kansion poistamiseen.

> 💡 PowerShell mahdollistaa myös CDM-komentojen ja ohjelmien suorittamisen `&`-merkin avulla, esim. `&Excel&` tai `&Excel.exe` käynnistää Excel-sovelluksen.

## Ohjausmerkit
Komentotulkissa, PowerShell-skripteissä ja Linux-terminaalissa käytetään ohjausmerkkejä. Ne ilmenevät seuraavasta taulukosta

| Symboli | Suomi | Englanti | Käyttötarkoitus |
|---|---|---|---|
&#124; | Putki(tus) | Pipe(line) | komennon tulosten ohjaaminen seuraavalle komennolle
`>` | uudelleen ohjaus | redirect | komennon tulosten ohjaaminen tiedostoon
`<` | tiedoston luku | read | komennon syötteen lukeminen tiedostosta (ei toimi kaikkien komentojen yhteydessä)
`.` | nykyinen hakemisto | current directory | viitataan siihen hakemistoon, jossa ollaan. Tarvitaan esim. `.ps1` -tiedostojen ajaamiseen, esim. `.\Activate.ps1` 
`..`| isäntähakemisto | parent dicectory | käytetään siirryttäessä ylemmän tason hakemistoon `cd..`
`~` | kotihakemisto | home directory | Windows: Käyttäjien profiilipolku, Linux käyttäjän Home-kansio
`$` | dollari | dollar | muuttujan tunniste, -esim `$FileName`
`&` | et-merkki | and sign | ulkoisten ohjelmien suoritus, esim. `& Notepad.exe`
`/` | kauttaviiva | slash | Hakemistoerotin Linux tai html-ohjelmointi, DOS-komentojen valitsimet
`\` | kenoviiva | backslash | Hakemistoerotin Windows 

> 🎗️ Graafisessa käyttöliittymässä hakemistoja (directory) kutsutaan kansioiksi (folder). Ohjelmien dokumentaatiossa pitäisi käyttää kansio-termiä vain käyttöliittymästä puhuttaessa ja hakemisto-termiä muualla.

Tarkempia ohjeita PowerShell-skriptien kirjoittamisesta löytyy https://github.com/MikaVainio/Powershell/wiki


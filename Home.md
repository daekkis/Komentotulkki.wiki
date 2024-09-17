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
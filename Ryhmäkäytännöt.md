# Toimialueen ryhmäkäytäntö (Default Domain Policy)

Toimialuetta koskevaan ryhmäkäytäntöön tehtiin seuraavat muutokset:

* Tili lukittuu kolmesta virheellisestä salasanasta.
* Ainoastaan järjestelmänvalvoja voi avata lukituksen
* >Virheellisten salasanojen laskuri nollataan 24 tunnissa
* Pakotettu uloskirjaus sallittujen kirjautumiskertojen ulkopuolella

## Skripti ryhmäkäytäntöjen dokumentointiin

Ryhmäkäytännöt voi dokumentoida skriptiin GPORaportti.ps1 avulla

```Powershell

$Tiedosto = Read-Host "Mihin tallennetaan, anna polku ja nimi"
$Käyttäjät = Get-ADUser -Filter * -Properties AccoutExpirationDate, Office, Description, DisplayName, whenCreated, whenChanged
$Käyttäjät | Export-Csv -Encoding Unicode -Delimiter "t" -path $Tiedosto
$Tiedosto = Read-Host "Mihin tallennetaan, anna polku ja nimi"
$Käyttäjät = Get-ADUser -Filter * -Properties AccoutExpirationDate, Office, Description, DisplayName, whenCreated, whenChanged
$Käyttäjät | Export-Csv -Encoding Unicode -Delimiter "t" -path $Tiedosto
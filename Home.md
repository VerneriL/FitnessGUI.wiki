# Alkutoimet
Sovelluksen käyttöliittymä tehdään QT6-työkalulla. Niiden asennusta varten tehdään Python-virtuaaliympäristö. Sen pitää käyttää Python versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjastoa käyttäessä.

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käyttäessä. Ne annetaan PowerShell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavasti `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` (komento tarvitsee antaa vain kerran.)
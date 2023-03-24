# Alkutoimet
Sovelluksen käyttöliittymä tehdään QT6-työkalulla. Niiden asennusta varten tehdään Python-virtuaaliympäristö. Sen pitää käyttää Python versiota 3.9, uudempia versioita ei ole tuettu PyQt6-kirjastoa käyttäessä.

## Virtuaaliympäristön luominen
Virtuaaliympäristön luominen vaatii PowerShell-skriptien suoritusoikeudet Visual Studio Codea käyttäessä. Ne annetaan PowerShell-ikkunassa, joka on avattava järjestelmänvalvojana. Oikeus annetaan seuraavasti `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned` (komento tarvitsee antaa vain kerran.)

Virtuaaliympäristö luodaan Visual Studio Coden PowerShell Terminaali-ikkunassa komennolla: `python -m venv <nimi>`, jossa nimi on vapaasti valittava nimi ympäristölle. Luo projektin hakemistoon alihakemiston `venv`, jonne tarvittavat ulkoiset kirjastot ladataan. Virtuaaliympäristö aktivoidaan luonnin jälkeen `venv\Scripts-hakemistosta löytyvän `Activate.ps1` (Windows) skriptin avulla tai `venv/bin/activate` (linux).
Tämän lisäksi kannattaa tarkistaa, mitä Python-tulkkia VSCode käyttää.

![kuva](https://user-images.githubusercontent.com/88876663/227456852-715b627f-c130-40eb-b4df-aa577a518819.png)

## PyQt6-kirjastojen asennus
PyQt6 on työpöytäsovellusten luomiseen tarkoitettu kirjasto, joka hyödyntää Qt Designer -ohjelmalla pirrettyjä käyttöliittymiä.

Varsinainen kirjasto asennetaan komennolla `pip install PyQt6` ja työkalut `pip install pyqt6-tools` komennolla (python versio < 3.10).

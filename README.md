# Krvni pritisak

Jednostavna aplikacija za beleženje krvnog pritiska.

- Levi roler: gornji (sistolni) pritisak, podrazumevano **120**
- Desni roler: donji (dijastolni) pritisak, podrazumevano **80**
- Dugme **Upiši** čuva merenje sa trenutnim datumom i vremenom
- Polje **Datum i vreme** omogućava retroaktivni unos (dugme **Sada** vraća na trenutno vreme)
- Tamna tema: prati podešavanje telefona, a dugme gore desno menja Auto 🌓 / Tamna 🌙 / Svetla ☀️
- Istorija merenja sa bojom (zeleno normalno, narandžasto povišeno, crveno visoko, plavo nisko), brisanje i izvoz u CSV

Podaci se čuvaju u pregledaču na uređaju (localStorage), bez servera.

## Pokretanje
Otvorite `index.html` u pregledaču, ili uključite GitHub Pages (Settings → Pages → Deploy from branch → `main` / root) i aplikacija će biti na `https://<korisnik>.github.io/pritisak/`. Na telefonu je možete dodati na početni ekran („Dodaj na početni ekran“).

# h5 gitar hero

Kaikki tehtävät (paitsi g) tehty Debian 13 "trixie" virtuaalikoneella. Hypervisorina kvm ja host-käyttöjärjestelmänä linux Mint. Virtuaalikoneella 4 prosessoria ja 6gb välimuistia, 50gb levytilaa.

## x) Lue ja tiivistä

### Chacon and Straub 2014: Pro Git, 2ed: [1.3 Getting Started - What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

* Git on versionhallintajärjestelmä (VCS), mikä eroaa muista versionhallintajärjestelmistä merkittävästi sen tavassa käsitellä ja tallentaa tietoa.
* Git käsittelee dataa kuin levykuvia pienestä tiedostojärjestlemästä, josta se ottaa kopion aina kun tallennus `(commit)` tehdään.
* Lähes kaikki operaatiot ovat paikallisia. Gitillä voi esimerkiksi versiohistoriaa paikallisesti (gitin luoma paikallinen tietokanta). Verkkoyhteyden tarvitsee vain, jos haluaa puskea uuden version esim. github repoon.
* Git koostuu kolmesta osasta, jossa työ voi olla. `Working directory`: versio projektista, johon voit tehdä muutoksia ja käyttää. `Staging Area`: tiedosto, mikä pitää sisällään tiedon siitä, mitä seuraavaan `commitiin` menee. `.git directory (Repository)`: projektin tietokanta, sisältää mm viimeisimmän version (viimeisin commit).

### Git komennot: git add --all && git commit; git pull && git push

* `git add --all` lisää kaikki tehdyt muutokset odottamaan seuraavaa commitia.
* `git commit` puskee uuden version tietokantaan. Vähän kuten save-nappi tekstieditorissa.
* `git pull` vetää uusimman version projektista, keskitetystä paikasta kuten githubista. `git push` työntää viimeisimmän oman version määriteltyyn paikkaan (esim github).

## a) Online

### Tässä tehtävässä oli määrä tehdä uusi varasto githubiin tai vastaavaan palveluun niin, että nimessä ja kuvauksessa on sana "sunshine".

https://github.com/elmo26/sunshine-and-rainbows

<img width="1030" height="749" alt="kuva" src="https://github.com/user-attachments/assets/f710d689-9827-41f9-b5c7-6854589538d6" />

Kuva 1. Tein varaston githubiin.

## b) Dolly

### Tehtävänanto: Kloonaa edellisessä kohdassa tehty uusi varasto itsellesi, tee muutoksia omalla koneella, puske ne palvelimelle, ja näytä, että ne ilmestyvät weppiliittymään.

Aloitin kloonaamalla varaston itselleni komennolla `git clone git@github.com:elmo26/sunshine-and-rainbows.git`. Huom ssh-linkki käytössä ja olin jo aikaisemmin lisännyt julkisen ssh-avaimeni githubiin, joten sitä ei tässä tarvinnut enää tehdä.

Tämän jälkeen muutin readme.md-tiedostoa lisäämällä sinne tekstinpätkän "This readme was edited and pushed over ssh with git". Sitten lisäsin puskettavat asiat `git add .`, työnsin version ulos `git commit` ja viimeiseksi puskin sen githubiin `git push`.

<img width="2880" height="1720" alt="image" src="https://github.com/user-attachments/assets/b77c7ae4-daad-4692-878a-91c474483a91" />

Kuva 2. Kuvassa näkyy kaikki käytetyt komennot.

<img width="2880" height="1720" alt="image" src="https://github.com/user-attachments/assets/2e6e79fb-6407-466c-a14e-08bc4453f736" />

Kuva 3. Muutos näkyy weppiliittymässä.

## c) Doh!

### Tehtävänanto: Tee tyhmä muutos gittiin, älä tee commit:tia. Tuhoa huonot muutokset ‘git reset --hard’. Huomaa, että tässä toiminnossa ei ole peruutusnappia.

Tein uuden ohjelman `foo.py` ja lisäsin sen "jonoon" `git add .`, mutta en tehnyt commitia. Ajoin komennon `git reset --hard`, ja kuten näkyy, git palautti minut edellisen commitin tasolle.

<img width="2880" height="1720" alt="image" src="https://github.com/user-attachments/assets/9a48e41e-0b05-4cea-9704-493f208d235c" />

Kuva 4. git reset --hard toteutus.

## d) Tukki

### Tehtävänanto: Tarkastele ja selitä varastosi lokia. Näytä myös, mitä muutoksia tiedostoihin on tehty. Tarkista, että nimesi ja sähköpostiosoitteesi näkyy haluamallasi tavalla ja korjaa tarvittaessa.

Rupesin katsomaan varastoni lokia komennolla `git log --patch`. Ruutukaappauksessa näkyy mitä tulostui. Lokista näkee kohdan "initial commit" sekä ylempänä kommentti "made changes to readme". Molemmista commiteista näkee myös hash-arvot, joiden avulla näkee mitä milloinkin on tehty.


<img width="2880" height="1720" alt="image" src="https://github.com/user-attachments/assets/594fc1b4-9481-488f-abe1-0c1b1d7e2cad" />

Kuva 5. Loki.

Kuvan yläosassa näkyy myös, että nimi ja sähköposti on muodossa `Author: My name <foo@foo.xyz>`. Korjasin nämä oikeiksi komennoilla 
`git config --global user.name "Elmo Siimes"` ja `git config --global user.email "elmo.siimes@email.com"`.

## e) Gitanible

## f) Pari Projektiin

Pari hankittu, projekti tehty.

## g) Se toinen järjestelmä 

## h)

## Lähteet 

Karvinen, T 2026a. Palvelinten Hallinta. Luento, Haaga-Helia ammattikorkeakoulu. Kuunneltu 26.11.2026.

Karvinen, T 2026b. Palvelinten Hallinta. Luettu 2.12.2026. Luettavissa: https://terokarvinen.com/palvelinten-hallinta/

Chacon and Straub 2014. Pro Git, 2ed: 1.3 Getting Started - What is Git? Luettu 2.12.2026. Luettavissa: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

GeeksForGeeks 2026. Basic Git Commands with Examples. Luettu 2.12.2026. Luettavissa: https://www.geeksforgeeks.org/git/basic-git-commands-with-examples/

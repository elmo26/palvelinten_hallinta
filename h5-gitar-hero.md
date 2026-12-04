# h5 gitar hero

Kaikki tehtävät (paitsi g) tehty Debian 13 "trixie" virtuaalikoneella. Hypervisorina kvm ja host-käyttöjärjestelmänä linux Mint. Virtuaalikoneella 4 prosessoria ja 6gb välimuistia, 50gb levytilaa.

## x) Lue ja tiivistä

### Chacon and Straub 2014: Pro Git, 2ed: [1.3 Getting Started - What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

* Git on versionhallintajärjestelmä (VCS), mikä eroaa muista versionhallintajärjestelmistä merkittävästi sen tavassa käsitellä ja tallentaa tietoa.
* Git käsittelee dataa kuin levykuvia pienestä tiedostojärjestlemästä, josta se ottaa kopion aina kun tallennus `(commit)` tehdään.
* Lähes kaikki operaatiot ovat paikallisia. Gitillä voi esimerkiksi katsoa versiohistoriaa paikallisesti (gitin luoma paikallinen tietokanta). Verkkoyhteyden tarvitsee vain, jos haluaa puskea uuden version esim. github repoon.
* Git koostuu kolmesta osasta, jossa työ voi olla. `Working directory`: versio projektista, johon voit tehdä muutoksia ja käyttää. `Staging Area`: tiedosto, mikä pitää sisällään tiedon siitä, mitä seuraavaan `commitiin` menee. `.git directory (Repository)`: projektin tietokanta, sisältää mm viimeisimmän version (viimeisin commit).

### Git komennot: git add --all && git commit; git pull && git push

* `git add --all` lisää kaikki tehdyt muutokset odottamaan seuraavaa commitia.
* `git commit` puskee uuden version tietokantaan. Vähän kuten save-nappi tekstieditorissa.
* `git pull` vetää uusimman version projektista, keskitetystä paikasta kuten githubista. `git push` työntää viimeisimmän oman version määriteltyyn paikkaan (esim github)
(GeeksForGeeks 2026).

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

Rupesin katsomaan varastoni lokia komennolla `git log --patch`. Ruutukaappauksessa näkyy mitä tulostui. Lokista näkee kohdan "initial commit" eli ensimmäinen commit. Ylempänä kommentti "made changes to readme". Molemmista commiteista näkee myös hash-arvot, joiden avulla näkee mitä milloinkin on tehty.

Myöskin commit-viestit sekä muutosten määrä näkyy commiteissa.


<img width="2880" height="1720" alt="image" src="https://github.com/user-attachments/assets/594fc1b4-9481-488f-abe1-0c1b1d7e2cad" />

Kuva 5. Loki.


Kuvan yläosassa näkyy myös, että nimi ja sähköposti on muodossa `Author: My name <foo@foo.xyz>`. Korjasin nämä oikeiksi komennoilla 
`git config --global user.name "Elmo Siimes"` ja `git config --global user.email "elmo.siimes@email.com"`.

## e) Gitanible

### Laita ansible versionhallintaan. Tee jokin muutos, aja ansibllla, tallenna versio (commit).

Menin ansible-kansioon ja alustin git-repositoryn komennolla `git init`, mikä käytännössä luo tyhjän git varaston.
Muutin ansiblessa mitä rooleja on käytössä. Ansible-kansioon on harjoituksien varrella tullut aika paljon rooleja, mutta jätin vain roolit "git" ja "rauski" voimaaan site.yml tiedostoon.

Git-roolin on määrä kloonata kaikki tiedostot meikäläisen "Verkkoon tunkeutuminen ja tiedustelu" -github repositorysta polkuun /home/tauski/git. rauski-rooli puolestaan on tehty siksi, että ansible pystyy ajamaan komentoja sudona rauski-käyttäjällä ilman että salasanaa tarvitsee käyttää.

Ajoin ansiblen komennolla `ansible-playbook site.yml`.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/fe5a9981-b0ce-4505-a76f-171c9de380ef" />
Kuva 6. ansible-playbook.

Muutoksia tuli, en ollut ajanut git-roolia hetkeen.

<img width="1840" height="412" alt="image" src="https://github.com/user-attachments/assets/6925e653-bafb-440f-a47c-e86d5a308d05" />

Kuva 7. mitä rooli git sai aikaan.

Ansible-osuus tehty, joten aika lisätä kansio versionhallintaan: `git add .` ja `git commit`.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/db672849-2a27-4cfa-8e8e-7d18f75da94e" />

Kuva 8. Ansible-kansio lisätty gitin versionhallintaan.

## f) Pari Projektiin

Pari hankittu, projekti tehty.

## g) Se toinen järjestelmä 

### kokeile Gittiä eri käyttöjärjestelmällä kuin sillä, millä teit muut harjoitukset

Päätin kokeilla gittiä windowsilla. Asensin gitin windowsin graafisen installerin avulla: https://git-scm.com/install/windows. Käytin oletusasetuksia graafisessa asennuksessa. Gitin mukana tuli sen oma terminaaliympäristö "UCRT64". Avasin ympäristön ja loin uuden kansion `mkdir code` ja menin kyseiseen kansioon `cd code`.

Loin uuden ssh-avainparin ssh-keygen.exe ja laitoin julkisen avaimen githubiin (settings -> SSH and GPG keys -> new SSH key). Olisi helpompaa tietysti käyttää samaa avainparia kaikkialla, mutta en tässä jaksanut siirtää avaimia niin loin uuden avainparin.

Sitten kloonasin tässä tehtävässä aiemmin tehdyn "sunshine-and-rainbows" repositoryn koneelle `git clone git@github.com:elmo26/sunshine-and-rainbows.git`. Muokkasin readme.md-tiedostoa `nano.exe README.md` lauseella "This file was edited in Windows with git". Sitten `git add .` lisäsin muutokset commitia varten, sitten `git commit` ja viimeisenä puskin muutokset githubiin `git push`.

<img width="632" height="289" alt="kuva" src="https://github.com/user-attachments/assets/d83c2f8b-73e3-492a-8098-45a34384d211" />

Kuva 9. git push on windows

<img width="822" height="567" alt="kuva" src="https://github.com/user-attachments/assets/1a45b896-d615-44d5-a263-66dfa94e9902" />

Kuva 10. muutokset weppiliittymässä.

## h) Yhteistyötä

### anna kaverillesi (tai alter egollesi) oikeus kirjoittaa varastoosi (commit access). Tehkää molemmat muutoksia varastoon gitillä.

Annoin kaverille access oikeudet tässä tehtävässä aiemmin tekemääni github-repoon "sunshine-and-rainbows" ( repo -> settings -> collaborators - > Add people). Kaveri teki muutoksia repon readme-tiedostoon. Sitten vedin muutokset `git pull`, tein itse muutoksia ja ajoin `git add .`, `git commit` ja `git push` omatkin muutokset githubiin.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/797bbfdb-22c9-4f64-bb03-283a928f13ef" />

Kuva 10. git pull, muutokset ja git push

Lopputulos näkyy vielä weppiliittymässä.

<img width="1310" height="722" alt="kuva" src="https://github.com/user-attachments/assets/fedda84e-8874-4bdf-992b-902f103be208" />

Kuva 11. Weppiliittymässä näkyy, ketkä on tehneet repoon muutoksia.

## Lähteet 

Karvinen, T 2026a. Palvelinten Hallinta. Luento, Haaga-Helia ammattikorkeakoulu. Kuunneltu 26.11.2026.

Karvinen, T 2026b. Palvelinten Hallinta. Luettu 2.12.2026. Luettavissa: https://terokarvinen.com/palvelinten-hallinta/

Chacon and Straub 2014. Pro Git, 2ed: 1.3 Getting Started - What is Git? Luettu 2.12.2026. Luettavissa: https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

GeeksForGeeks 2026. Basic Git Commands with Examples. Luettu 2.12.2026. Luettavissa: https://www.geeksforgeeks.org/git/basic-git-commands-with-examples/

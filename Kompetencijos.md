# Projektinė dalis
Kuriant žaidimą reikėjo įgyvendinti užduotis:

1. Nusipiešti tinkliuką 3x3 ant popieriaus ir sužymėti langelius skaičiais, kad atitiktų skaičių klaviatūrą.
2. Parašyti funkciją, kuri priimtų iš vartotojo paspaustą skaičių, atvaizduotų skaičių klaviatūrą 3x3. Kitu žinksniu priimtą skaičių pakeisti tarpu (nematomais simboliais) - tai pirmoji fazė link paspausto klavišo konvertavimu, į reikiamą X ar O. Paspausto skaičiaus informaciją saugau liste. pvz. vartotojas paspaudžia '7', tinkliuko indeksas 0, todėl stringą '7' reikia paversit digit 0. Iškodavimui ketinau naudoti tris ar keturis listus, bet peržiūrėjus kitus masyvų tipus atradau, kad šiai užduočiai puikiai tinka dictionary masyvas, kurių reikėjo tik dviejų, šiai užduočiai išspręsti. Masyvas __{skaiciu_isdestymas}__ skirtas skaičių klavišui konvertuoti, o __{render}__ masyvo paskirtis lentelės indeksą pakeisti vienu iš trijų simbolių: 'X',' ','O'. 

![kryziukai_nuliukai](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/f5d34956-139b-4be4-976d-4b9619e7843e)
![skaiciu_klaviatura](https://p1-ofp.static.pub/fes/cms/2023/01/18/ljjbjgiab2gp0h7hhzwrsek071bqq1196497.png)
![skaiciu_isdestymas](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/88805fc3-3549-4e13-875f-87078d519659)



3. Sudaryti skaičių sąrašus, kurie reprezentuotų laimėjimus:

   a. laimėjimų masyvą __[laime]__ sudarytų: eilutes: [0,1,2],[3,4,5],[6,7,8]; stulpeliai [0,3,6],[1,4,7],[2,5,8]; įstrižainės [0,4,8],[2,4,6]<br>
   b. reikės parašyti funkciją, kuri iteruotų per šį sąrašą, nes kiekvienas aukščiau parašytas listas gali turėti 6-šias skirtingas kombinacijas<br> t.y. 3 faktoriale: 3 ! = 3 × 2 × 1 = 6<br>
![laime](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/7998f8df-0e2f-426d-8f4b-2275d02d4310)


4. Parašyti funkciją, kuri saugotų ėjimų eigą ir kas antrą ėjimą kaitaliotų simbolius X ir O.

5. Parašyti funkciją, kuri kaskart po ėjimo lygintų su laimėjimų sąrašu ar įvyko laimėjimas - man tai __sunkiausia užduotis__. Priėjau prie labai griozdiško sprendimo būdo, kur cikle sukasi ar du vidiniai ciklai:<br>
![patikra](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/0dfe4fba-a9e4-456e-983f-2c1af5d3b422)<br>
3 - lygmens ciklas sudarinėja atskirus sąrašus X ir O žaidėjams.<br>
2 - lygmens ciklas sąrašui __patikra_o__ arba __patikra_x__ pasiekus reikšmę [0,1,1,1] skelbiamas laimėtojas<br>
1 - lygmes ciklas kviečia laime elementą, kuris susideda iš trijų elementų. pvz laime[0] = [0,1,2]<br>

6. Parašyti funkciją, kuri kaskart po ėjimo atvaizduotų pasikeitusį tinkliuką.<br>
![vaizdavimas](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/4945af7a-71e7-4ac1-a879-ba219301820f)<br>
Funkcija vaizdavimas() labai griozdiška ir svarbiausia nėra universali, tuo atveju, jeigu pasikeistų tinkliuko dydis iš 3x3 į didesnį - nėra galimybės šios funkcijos panaudoti.<br>

7. Pagrindinis Žaidimo ciklas while True<br>

![while_True](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/61ea6aa4-cfdd-48e3-a134-41a5b72130bb)

8. Optimizacija<br>
a. Peržiūrėjus parašytą kodą ir pateikus vizualizaciją, pasidarė akivaizdu, kad galima optimizuoti tinkliuko indeksus, kurie atitiktų klaviatūros numeraciją.<br>
Nereikėtų naudoti dictionary masyvo __{skaiciu_isdestymas}__.<br>
![masyvas_klaviatura](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/0bd0d861-87a3-4939-aa7d-60aa1e6173a8)<br>
b. masyvas [laime] galėtų būti sugeneruojamas automatiškai. Kaip tai įgyvendinta plačiau aprašyta [Veikimo principas](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/wiki/Veikimo-principas) puslapyje.

# Išvada
1. __Kintamieji__<br>
Kintamiesiems aprašyti galima skirtingai. Kompaktinis varinatas, kai skirtingos reikšmės priskiriamos vienoje eilutėje per kablelį. x, y = 0, 1<br>
Funkcijoje galima pritaikyti global kriterijų ir kintamieji bus pasiekiami ne tik funkcijoje.<br>
pvz. valyti() funkcijoje nunulinami kintamieji: global render, zaidimo_eiga, vaizdas
2. __Masyvai__<br>
Rašant žaidimą įgytos žinios apie masyvų tipus, jų privalumus ir trūkumus, bei praktines panaudojimo galimybes, konkrečioms užduotims spręsti. Manipuliacija su masyvais supaprastina kodą ir sumažina poreikį objektų iteravimui.<br> 
pvz. Iš dictionary galima išsitraukti norimą elementą masyvo neiteruojant. Generuojant įstrižainių masyvą pasitarnavo elementų iteravimas iš galo pvz __stulp[-1]__. Tai leido surasti veidrodinę [įstrižainę](https://private-user-images.githubusercontent.com/10617975/290974546-db4bb16a-f70e-451b-91b1-fb23122ef9ab.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDI4NDkwMDksIm5iZiI6MTcwMjg0ODcwOSwicGF0aCI6Ii8xMDYxNzk3NS8yOTA5NzQ1NDYtZGI0YmIxNmEtZjcwZS00NTFiLTkxYjEtZmIyMzEyMmVmOWFiLmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFJV05KWUFYNENTVkVINTNBJTJGMjAyMzEyMTclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjMxMjE3VDIxMzE0OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU3YmY3YWUxNGVhM2EzZWYwNTg5OWY5NzdkN2NjYjZlMmNmYWQwNjkxMDZjZWJhNzFkYzc5MjZjMGNlMTk5MjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ZBFx_jTDUI8vANNacv38CLBymsSsECgAc_uz6IBhAg0). Panaudojau listo __STEP__ funkciją automatiniam [stulpelių](https://private-user-images.githubusercontent.com/10617975/290974546-db4bb16a-f70e-451b-91b1-fb23122ef9ab.gif?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTEiLCJleHAiOjE3MDI4NDkwMDksIm5iZiI6MTcwMjg0ODcwOSwicGF0aCI6Ii8xMDYxNzk3NS8yOTA5NzQ1NDYtZGI0YmIxNmEtZjcwZS00NTFiLTkxYjEtZmIyMzEyMmVmOWFiLmdpZj9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFJV05KWUFYNENTVkVINTNBJTJGMjAyMzEyMTclMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjMxMjE3VDIxMzE0OVomWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTU3YmY3YWUxNGVhM2EzZWYwNTg5OWY5NzdkN2NjYjZlMmNmYWQwNjkxMDZjZWJhNzFkYzc5MjZjMGNlMTk5MjAmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.ZBFx_jTDUI8vANNacv38CLBymsSsECgAc_uz6IBhAg0) generavimui.<br>
3. __Ciklai__<br>
Galima sukti ciklus su viduje esančiais ciklais, taip vienu ciklu išsprendžiama kompleksinė užduotis, bet apsunkina kodo skaitymą.<br>
4. __Funkcijos__<br>
Funkcijos gali grąžinti ne tik vieną reikšmę.<br> 
vaizdavimas() => return eilute1, eilute2, eilute3<br>
vaizdas = vaizdavimas()<br>
vaizdas: tuple[list[str], list[str], list[str]] = vaizdavimas()
Iš funkcijos gautą reikšmę galimą automatiškai perduoti kitai funkcijai, o svarbiausia net ne vienai - __didelis atradimas__.






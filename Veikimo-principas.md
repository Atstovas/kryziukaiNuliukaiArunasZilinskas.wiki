# GIF iliustracijos

Iliustracijos sugeneruotos remiantis [užduotimi](https://github.com/robotautas/kursas/wiki/Pillow-u%C5%BEduotys) su logotipo talpinimu ant nuotraukų.<br>

Gautas rezultatas pasiektas šiais žingsniais:<br>

1. Padarytos ekrano kopijos (print screen klavišu, kad visos nuotraukos nepakeistų matmenų):<br>
   a. PyCharm kodo dalis koreguojama ir fotografuojama kiekviena kadrui<br>
   b. Lentelė 3x3 koreguojama kiekvienam kadrui
2. Paleidžiama funkcija resize, kad iš visų ekrano kopijų iškirptų tik reikiamą dalį
3. Nuotrauka nuotraukoje - sunkiausia užduotis, nes skirtingai nei praktinėje nr.3 [užduotyje](https://github.com/robotautas/kursas/wiki/Pillow-u%C5%BEduotys) mano paveikslėliai abu skirtingi tiek Pycharm kodo dalies tiek 3x3 lentelė su pažymėtu elementu, todėl galutiniame kode turėjo būtį ne paprastas ciklas, o ciklas cikle.
4. Medžiaga paruošta galutiniams GIF paveikslėlio generavimui - sugeneruojama animacija.



# Lentelės generatorius
## Kintamieji
tinkliukas = 3 #by default

laime = [] # sugeneruojamos eilės tvarka eilutės, stulpeliai, įstrižainės

listas = list(range(tinkliukas*tinkliukas))   #[0,1,2,3,4,5,6,7,8...]

eilute = [] # sugeneruotos eilutės liste, kurios patalpintos liste [[]]

stulp = [] # sugeneruotos stulpeliai liste, kurie patalpinti liste [[]]

stulp_n = [] # vienas atskiras stulpelis kuris bus patalpintas į stulp = []

istrizaines = [] # įstrižainės

istr = [] # kiekviena atskira įstrižainė, kuri talpinama į istrizaines = []

## Eilučių generavimas
eilutes 
[0,1,2],
[3,4,5],
[6,7,8]

![eilutes](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/928e348b-9e87-4233-b42f-53be29f824dc)

## Stulpelių generavimas
stulpeliai
[0,3,6],[1,4,7],[2,5,8]

![stulpeliai](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/db4bb16a-f70e-451b-91b1-fb23122ef9ab)

## Įstrižainių generavimas
Pagrindinė kvadratinės matricos įstrižainė yra įstrižainė, kuri prasideda kairėje viršuje ir baigiasi dešinėje apačioje.
istrizaine
[0,4,8]

![istrizaine](https://github.com/Atstovas/kryziukaiNuliukaiArunasZilinskas/assets/10617975/98ddd6cb-39aa-477c-a4e6-d3115a6f0db6)



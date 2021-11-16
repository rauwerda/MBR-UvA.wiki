# Activiteiten in het MBR project UvA

## Juni 2019
* Gesprek met technologie centrum gevoerd voor het apparaat om automatisch samples te nemen tijdens varen;
  * Punten van aandacht in het eerste systeemontwerp:
    *    "Dode ruimten" in het systeem.
    *  Een betrouwbare verdeling van "Volume vs. Plaats". 
    *  Rekening houden met de implementatiemogelijkheid van filters, flushing procedures etc. 
    *  Meteen mikken op een Robuust, bruikbaar systeem. 
    *  Diepteinstelling en plaatsing op de kano in samenwerking met de "Betagebruiker/ontwikkelaar" Koos Ootjes
  * Punten die belangrijk zijn maar juist niet meegenomen worden omdat deze buiten het eerste systeem vallen:
    *  Informatiekoppeling locatie tijd samplenummer trajectnummer etc. 
* Gesprek met Coos Ootes
  * Coos is bereid een bun in een kano te lassen; daardoor is het mogelijk de ontwikkeling van de sampler en het aanvaringsbestendige bevestigingsmechanisme in twee aparte projecten te organiseren.
## 17 juni 2019
* Gesprek met Lennaert Zonneveld en Tim Hoevenaars.
  * Gesproken over de sampler op een vliegende drone; ontwerpaspecten.
  * UvA is bereid een experiment met spoelen na een positieve sample te testen op eDNA 
  * We houden elkaar op de hoogte van de ontwikkelingen.
## 24 juni 2019 Bezoek Schermerhorn
   *  Coos, John (muskusratbestrijding), Tjeerd, Daan (Technologiecentrum), Han, Rob.
   *  Botenloods:
        *  Grote boten; diesel intercoolers, 30 cm diep. Komt ongeveer overal doorheen, maar wervelt de bodem op een heftige manier op.
        *  Middenmaat boot met buitenboord motor, diepgang > 30cm door motor;
        *  Canadese kano, 12-13 cm diepgang, John is een halve tot een hele dag met de kano weg. Als je niet speurt is 10 km varen per dag met een electromotor makkelijk haalbaar. Lang niet alle wateren in de Schermer en in de Eilandpolder zijn met de kano bevaarbaar.
        *  Er liggen 2 jet vaartuigen maar die werken niet (Chinees, geen onderdelen te krijgen). Bovendien maakten ze een ontzettende herrie.
        *  Electrische kano van Coos is momenteel kapot.
        *  Coos: met de hengel kun je met z'n tweeen nu per dag 5 km kade sampelen.
   *  Bezoek aan Schermerpolder 
        *  Kavels zijn opgedeeld in 120 * 800 m. De 120 m stukken zijn goed bevaarbaar, brede tocht van 4-5 m. De kavelsloten zijn 1 m (foto's rechts) en met een kano niet bevaarbaar. Schouw: 1x per jaar, aan het einde van de zomer zijn de sloten helemaal dichtgegroeid. Er zitten wel muskusratten. ![](https://github.com/rauwerda/MBR-UvA/blob/master/Schermerhorn1.png)
        *  Coos en John gaan er nu vanuit dat deze kleine kavelsloten ook bemonsterd gaan worden. Dit heeft gevolgen voor de organisatie van het bemonsteren. 
   *  Bezoek aan de Eilandspolder (varen).
        *  Eilandspolder heeft veel meer brede wateren, die echter niet allemaal bevaarbaar zijn. Ook in brede vaarten kan maar 10 cm water staan, daaronder prut zodat je er met een kano niet doorheen komt (zie foto linksboven).
        *  Op veel plekken is het zelfs lastig met een hengel te bemonsteren omdat er erg veel riet langs de kant staat (foto rechtsboven).
        *  Aanwezigheid van muskusratten wordt vastgesteld met knaagsporen (foto linksonder), waarna met een stok met een balletje eraan wordt gepoogd de ingang van de bouw te vinden. Het lijkt erop dat honden geur van muskusratten (klier muskusrat geeft sterke geur af) toch kunnen ruiken, zelfs als de beesten zich voornamelijk onder water bevinden. Aan een vangmethode met honden wordt gewerkt. Uiteindelijk worden de beesten met vallen gevangen. Er worden meer jongere beesten dan oudere beesten gevangen, wellicht omdat de oudere de vallen weten te vermijden (leren). Onlangs werd duidelijk aan de hand van gebitonderzoek dat muskusratten wel 9 jaar oud kunnen worden.  ![](1. https://github.com/rauwerda/MBR-UvA/blob/master/Schermerhorn2.png)
        *  Het gevaren traject, opgenomen met de gps tracker (Tjeerd): foto rechtsonder.

## 1 juli 2019: Twee links van Wim: 
*  [varende autosampler](https://clearpathrobotics.com/heron-unmanned-surface-vessel/)
*  [peristaltic water sampling kit]( https://shop.spheredrones.com.au/products/custom-solutions-peristaltic-water-sampling-unit-for-m600-series-inc-switch-electronics)

## 2 juli 2019 - overleg Daan, Tjeerd, Han voortgang
*  in eerste instantie wordt aan de sampler voor op een boot gewerkt.
*  begroting tot eerste prototype (in Pelican koffertje, de peliphase) volgt vandaag of morgen.
*  er worden 2 prototypes gebouwd: een om op de UvA mee te experimenteren en 1 voor een waterschap.
*  na het testen van het prototype kan een definitiever apparaatje gemaakt worden (beta versie);
*  inlaatfilter: nylon mesh, 0.1 - 0.5 mm, wisselbaar - testen (MAD) wat werkt i.v.m. eDNA;
*  koppeling aan QR code: kan op elk moment aangebouwd worden, voor nu even laten zitten, leidt teveel af;
*  grootte accu: testen en als het kan schakelbare en verwisselbare accu's gebruiken;
*  bouw prototype eerder kwestie van weken dan van maanden, hopelijk in juli wat tastbaars klaar.
*  inlaat: dobber met loodje, gewoon uit de boot hangen.

## 12 september 2019 - 1ste proef autosampler
*  lopend getest; afgesproken binnenkort varende test.
*  apparaat neemt automatisch een sample op signaal van GPS, zoals afgesproken.
![](https://github.com/rauwerda/MBR-UvA/blob/master/test1.png)

###  Nabespreking:

*  Microcontroller is ESP32: [ESP32-hardware](https://www.espressif.com/en/products/hardware/esp32/overview)
*  Als mogelijkheid om op terug te vallen: handmatige sampling moet mogelijk zijn.
*  Voor de loopmodus zou op het moment dat de afstand bereikt is een piepje moeten afgaan. Vervolgens de monstername met een knopje handmatig verrichten. Nadeel van de huidige procedure is dat je de inlaat voortdurend door het water moet slepen.
*  Fles aan de bedieningskoffer zou gekanteld moeten kunnen worden.
*  Flushen zou door continue drukken moeten kunnen bewerkstelligd worden. Nu moet je te vaak op de knop drukken voor een volledig flush.
*  Het zou handig zijn als de display aan de buitenkant van de koffer zichtbaar en bedienbaar zou zijn.
*  Na afloop de GPS track bekeken; op het oog heeft deze een zeer grote precisie.
*  Afspraak Wim en Tjeerd op een live vaarproef te organiseren.
*  Han schrijft handmatige monstername case uit.  

## September 2019 - Varende test
![](https://github.com/rauwerda/MBR-UvA/blob/master/varende.test.png)
*  Bij snel varen kan de monstername inlaat boven water uitkomen: [filmje varende monstername](http://genseq-h0.science.uva.nl/download/UvW-MBR/20190919_102326.mp4)


## 15 oktober 2019 - Monstername te voet.
*  We concluderen dat de juistheid van de koppeling van de QR code aan de opgenomen track in de software van de bemonsterings app moet worden opgenomen.
*  Het zou nodig kunnen zijn dat het systeem voor het starten van de track moet worden gevuld. Navragen bij Tjeerd of monstername mogelijk is vanuit een met lucht gevuld systeem.
*  We houden ons voorlopig aan een halve literfles. Mocht het nodig zijn dat toch grotere samples moeten worden genomen kan dit t.z.t. in een rugzak-systeem worden opgelost.
*  Het voorlopige protocol voor monstername te voet is [hier.](http://genseq-h0.science.uva.nl/download/UvW-MBR/Monstername_te_voet.v2.docx)

## 21 oktober 2019 - Monstername per boot
*  Het voorlopige protocol voor monstername uit een vaartuig is [hier.](http://genseq-h0.science.uva.nl/download/UvW-MBR/Monstername_vanuit_boot_v1.docx)
*  Voor discussie morgen met Tjeerd:
    *  Software weer terugzetten naar sampling (i.p.v. demo mode)
    *  Volgende week of de week daarna eerste echte test, daarvoor indien mogelijk:
        *  Schakelaar i.p.v. stekkertjes voor inschakelen
        *  Schakelaar liefst aan de buitenkant van de koffer
        *  Instellen sampling op 0.5 l /km.
        *  Liefst een keuzeprotocol: 0.5l/5.0k; 0.5l/2.5k; 0.5l/1.33k en 0.5l/1.0k (zie ook protocol).
*  Discussie combineren vaar- en loop monstername
    *   Combineren in 1 fles (1 apparaat) heeft nadeel van
        *  Gepruts met slangetjes in het veld
        *  Je moet iets met het volume in de beide apparaten (de laatste samples zitten altijd in de slang, bij lopen is dit aanzienlijk)
    *  Het lijkt ook niet veel uit te maken, zolang je maar
        *  in blokken blijft werken (A en B op de figuur)
        *  <figure><img src="http://genseq-h0.science.uva.nl/download/UvW-MBR/IMG_20191021_135740.jpg" height="300" width="400"><figcaption><BR><i>Parallelle monstername te voet en varend</i></figcaption> </figure>
        *  je de monsternames afsluit als het je klaar ben met het blok (het hoeft niet altijd een halve liter sample te zijn)
    *  Door te kijken waar in beide samples een plus optreedt kun je vaak, maar niet altijd een indicatie krijgen van de locatie.
    *  Het is relatief, want bij een positief sample moet je alsnog gaan zoeken. 

## 22 oktober - Van Proof of Concept naar Beta versie

*  Aanwezig Daan, Tjeerd, Han
*  Huidige Proof of Concept Pelican Case is definitief en wordt niet verder ontwikkeld.
    *  Voor komende praktijktest wordt er software voor een 0.5l / 1 km traject opgezet (uiterlijk 29 oktober).
*  Er gaan twee testen uitgevoerd worden:
    *  Hoeveel minder zuigen we vanuit een lege slang op (slang 6m)
    *  Hoe leeg krijgen we de slang als we legen in de fles.
*  Geen track-id tonen in de user interface, koppeling van track uit de autosampler aan de track in de MBR database handmatig (het zullen hooguit 6 a 7 tracks zijn, eventuele fouten bij invoer zijn altijd traceerbaar). 
*  We hebben een concept voor de user interface gemaakt:  
*  <figure><img src="http://genseq-h0.science.uva.nl/download/UvW-MBR/20191022_130321.jpg" height="300" width="400"></figure> 
*  Voor de transparante behuizing is condens mogelijk een issue.
*  Aan/uit schakelaar aan de buitenkant mag niet makkelijk per ongeluk omgezet kunnen worden.
*  Met 3 knoppen + aan/uit schakelaar kan het geheel vormgegeven worden; de klep in de PoC kan achterwege blijven.
*  Bovenstaande gaat uit van het slagen van de genoemde 2 tests. 
*  Loopmodus: 
    *  alarm bij bereiken monsterpunt moet kunnen worden uitgezet
    *  bij monstername na geplande punt gaat volgend alarm af gemeten vanaf geplande punt en niet vanaf monsterpunt.
    *  plaatsing GPS antenne bij loopmodus vereist aandacht, zeker als module in rugzak zit. 

## 7 november - 1e veldtest POC autosampler rond Sloterplas

*  DOEL: Testen POC autosampler op real-life locatie. Bij de eerste pooling test rond de Sloterplas zijn een 3-tal MuRa eDNA positieve locaties gevonden. Er zijn een aantal MuRatten gevangen. De huidige sampling is gedaan als nacontrole waarbij gekozen is voor kleinere 1 km trajecten.
*  5 x 1 km trajecten gevaren met een motorboot (Coos & Ron)
*  Samplevolume ingesteld op 0.5 l/km

### Test resultaten
[filmpje POC veldtest](http://genseq-h0.science.uva.nl/download/UvW-MBR/Autosampler_test_Slotervaart_Coos_7nov2019.MP4)
*  start knop instructie in handleiding duidelijker
*  4 x  1 km trajecten duren elk bij een vaarsnelheid van ~5 km/u ongeveer 10 min; dus 20-25 km/dag is mogelijk.
*  bij 2e monster is route onderbroken (met stop/start)
*  montage dop op fles: beter los want schroeven is lastig met een kort slangetje tussen koffer en deksel
*  piepje handig, maar niet goed hoorbaar met deksel dicht
*  verstopte aanzuiging ->  signaal?
*  slepen: verzamelt waterplanten -> puntmetingen, autom. onderdompelen?
*  aan het eind van het laatste traject raakte de "buitenboordhengel" een paaltje en het zeefje brak los
*  hengelinstallatie moet helemaal binnen boord te halen zijn i.v.m. zeer smalle doorgangen (bv brug)
*  felgekleurde sticker op samplemond -> volgen diepte i.v.m. vuilheid water en planten
*  filtermond fixeren op buis i.p.v. los bungelen
*  reserveonderdelen voor zaken die in de praktijk stuk gaan/slijten
*  bij locatie sample 4 waren sporen te zien.
*  rond de bouw is een apart sampleschema gebruikt omdat het water onderbroken was door een duiker waar niet door/omheen gevaren kon worden. Er is gekozen dit trajecten als twee losse trajecten links en rechts van de bouw te samplen. Deze zijn verzameld in dezelfde 500 ml pool. Situatieschets:
![](https://github.com/rauwerda/MBR-UvA/blob/master/sample4_slotervaart_situatieschets.jpg)

*  Coos heeft een hengelmechanisme gemaakt:
<figure><img src="http://genseq-h0.science.uva.nl/download/UvW-MBR/hengelmechanisme_Coos.jpg" height="302" width="403"> </figure>

## 23-01-2020 Bespreking beta versie autosampler

*  Aanwezig: Daan, Tjeerd, Han, Rob & Mirjam

* Pomp:
  * Kleinere pomp heeft maximale pompsnelheid 170 ml/min > dan proof of concept pomp
  * Pomp komt aan buitenkant behuizing
  * Onderdeel dat verstopt kan raken makkelijk te vervangen
  * Begin traject lucht in slang
  * 93% verwacht volume opgezogen totdat alle lucht uit slang van 6m
  * Eind traject water achter in slang bij leegpompen
  * 4ml blijft achter (~ helft van het laatste sample)
  * Flowmeter getest om ongemerkt falen van de sampling te kunnen detecteren
  * Flowmeter loopt vast op vervuiling
  * Resulteert in nog grotere afwijking
  * Andere flowmeter duurder en groter
  * Geconcludeerd dat afwijking op traject van 5km minimaal is, Beta-versie zonder flowmeter
  * Spoelvolume/tijd van tevoren geprogrammeerd

* Accu
  * 1 fles volpompen ~1 Wh
  * Grootste energieverbruik processor, GPS, display etc.
  * 55Wh accu nodig

* Behuizing\elektronica 
  * Voorzien van waterbestendige knoppen die niet per ongeluk in gedrukt kunnen worden
  * Aan/uit knop beveiliging tegen uitzetten wanneer nog bemonsterd wordt
  * Scherm hoge resolutie in zonlicht leesbaar
  * Behuizing spatbestendig
  * Eventueel silica tegen condensvorming
  * USB contrastekker binnen in de behuizing voor uitlezen data m.b.v. USB kabel
  * Buzzer die elke 100m afgaat
  * Elke 100m vanaf begin traject, niet 100m vanaf vorig bemonsterpunt
  * Geluidsvolume instelbaar
  * Aansluiting besturing voor lopend bemonsteren
  * Basissysteem varen lopen identiek
  * GPS antenne aansluiting (stekker op behuizing) voor lopen en eventueel andere situaties

*schema van menu autosampler (Tjeerd):
<figure><img src="http://genseq-h0.science.uva.nl/download/UvW-MBR/Autosampler_impression_Menus.jpg" height="461" width="881"> </figure>


* Slangen
   * Diameter slang belangrijk
   * Grote diameter = meer lucht in slang. Bovendien werkt starten vanuit leeg niet en lukt leegpompen zonder water niet.
   * Binnen diameter ~2.7 mm
   * Vraag aanhechting DNA slang
   * Spoel volume slang voor verwijdering DNA: experiment doen (MAD)

* Filters
   * Nu 100 micron filters (geschat) 
   * Tjeerd zoekt wat filters uit. 
   * Optimale grote bepalen; MAD test of gekozen mesh het signaal negatief beïnvloedt.
   * Mogelijkheid makkelijk schoon te maken filter

* Veiligheid
   * Nadenken over veiligheids-issues. Belangrijkste element: accu
   * Goede lader alleen deze gebruiken, opnemen in handleiding
   * Fouten (bijv. spoelen met de monstermond in het water) kunnen nog steeds gemaakt worden. Daarom moet er een handleiding komen. 
   * Klaarmaken voor gebruik
   * Gebruik in de boot
   * Gebruik lopend
   * Data upload

* Planning
   * Testen betaversie tussen Februari & Mei
   * Bij voorkeur versies voor varen klaar 1 mei
       * Aantal units, grens 10

* Experimenten/taken
   * Bepalen spoelvolume buis + filter om crosscontaminatie te voorkomen (MAD) (not needed)
   * Bepalen porie grote filter (MAD)
   * Handleiding maken
   * Mirjam maakt gebruiksvriendelijke handleiding, Tjeerd & Daan leveren waar nodig info
   * Kostenberekening onderdelen etc. (TD)
   * Inschatting planning testen beta versie & levering units voor varen en lopen (TD)


## 29-06-2020, Notulen autosampler, 2 units verbeterde versie 

* Aanwezig: Tjeerd, Han, Rob, Mirjam


* Er zit nog een grote bug in het systeem, Het programma loopt soms vast. Waarschijnlijk zit het probleem in de communicatie tussen de software en hardware. 
* De planning is dat de autosamplers 1 Augustus beschikbaar zijn voor inzetting.

**Fysieke aspecten**
  * Het display is goed zichtbaar in zonlicht, en niet verblindend in het donker.
  * De behuizing is erg stevig, Tjeerd kon er opstaan zonder dat het kapot ging.
  * Er is een auxiliary connector toegevoegd om in de toekomst bijvoorbeeld besturing op afstand mogelijk te maken.
  * Er zijn slangen van zes meter besteld voor bemonsteren.
  * De antenne van de GPS wordt vast geplakt aan de bovenkant, maar kan er eventueel ook afgehaald worden.
  * GPS werkt goed
  * Er komt nog een re-design van de PCB gebaseerd op de ervaringen met deze 2 autosamplers
  * Er is geen gevaar dat de SD-kaart vol raakt
  * Er is met behulp van een Gore-Tex membraan een uitgang gemaakt voor het geluid

**Software:**
  * De autosampler is zo geprogrammeerd dat er elke 5 seconden een gps log punt wordt geregistreerd.
  * Er zit een pauze functie in waarin geen samples worden genomen  maar wel door gelogd wordt.
    * Er moet nog geregeld worden dat er direct na de pauze een monster genomen wordt.
  * Als er geen GPS verbinding is wordt een waarschuwing gegeven
    * Geen GPS betekend geen bemonstering
    * De waarschuwing kan weggedrukt worden
    * Als er weer verbinding is gaat het apparaat automatisch verder met bemonsteren 
  * Apparaat geeft een piepje als er een monster genomen wordt
  * Er zijn nu vier voorgeprogrammeerde afstanden voor trajecten (notulen 21 oktober 2019)
    * Als er op verzoek andere afstanden nodig zijn dan kan dit toegevoegd worden
  * Er komt in het groot op het scherm aan het begin en eind van het traject op het scherm een sessie code te staan.
    * Mac adres + 4 cijfers
  * Interface is erg duidelijk en gebruiksvriendelijk

**Bemonsteringsinterval**
  * Bemonsteringsinterval wordt gezet op 25 m
    * Er wordt gekeken of dit korter kan.
    * Hoe korter de afstand hoe groter de foutmarge voor gps registratie.
      * Hoeft niet perse een probleem te zijn, want gaat om traject.
    * Kleinere interval is gunstiger voor eDNA detectie.

**Uren**
  * Uren worden nu geschreven op SILS budget
  * Geschat 450 uren
    * Nu 500  uren
    * Waarschijnlijk nog 50-100 uren nodig
    * Overzicht wordt doorgegeven aan Han, die het naar Timo communiceert


# 17-08-2020 Instructie meeting beta versie autosampler

* Aanwezig: Tjeerd, Wim, Mirjam

**Instructie**
  * Samen met Tjeerd zijn we met 2 autosamplers een rondje door Anna's tuin gelopen
  * De display is zeer goed zichtbaar in daglicht
  * In het donker is het display ook goed zichtbaar door backlighting, de aan/uit knop is groen verlicht, de andere rood.
  * De GPS verbinding is goed, mits het apparaat niet tussen de gebouwen staat
  * De autosampler is zeer gebruiksvriendelijk.
  * Het piepje is duidelijk hoorbaar, maar niet storend
  * De twee trajecten kwamen zeer goed overeen, en de interval van 5 sec voor een log is voldoende
  * In de log file staat oa: handeling (bvb slokje, pauze etc.), tijd, coordinaten.
  * Er zit een USB SD-kaart adapter in de autosampler
  * De lader is makkelijk in gebruik, belangrijk is dat alleen deze lader gebruikt wordt
  * De lader kan heet worden ~60C
  * Als het lampje op lader rood is laadt hij, groen is hij bezig met balancing, en blauw is klaar
  * Tjeerd heeft de autosampler ondergedompled, en hij is waterdicht. Toch is het belangrijk om duidelijk te maken dat het spatwaterdicht is, en dat het niet de bedoeling is dat het apparaat ondergedompeld wordt.
  * Op het moment wordt de sessie ID weergegeven als letter +nummer code, later wordt dit veranderd naar QR-code
    * Vanwege het type display is het handig om tzt een Zoom meeting met de coypu app mensen en Tjeerd te hebben over de QR-codes.
  * Elk apparaat heeft eigen ID.
 
**Bespreking**
  * Na aan leiding van de instructie is het spoelvolume aangpast van 10ml naar 20ml
  * Op de display is voor huidig programma, de info over monster eind volume en sample interval verwijderd (blijft hetzelfde), omdat dan makkelijker te zien is dat de totale afstand veranderd wordt.
  * Voor de filters worden nog brandstof filters besteld, om te kijken of een filter met grotere porie grote dan 100 micron, ook planten buiten houd
  * Voor Tjeerd is het erg belangrijk dat in de begin fase duidelijke Feedback vanuit de mensen in het veld komt
    * Het nummer van de autosampler moet doorgegeven worden bij problemen
    *  Mirjam zal alle feedback bijhouden (bvb via extra pagina op Han's Github) en aan Tjeerd communiceren
  * Specifieke vragen die Tjeerd heeft qua feedback voor de eerste testen:
    * Duidelijk doorgeven welke bugs men tegen komt en wat de context was (handeling, situatie etc.)
    * Hoe lang gaat de batterij mee?
    * In het begin na bemonsteren de cvs files van de log opsturen
    * Hoe accuraat is het volume?


# 2021-04-06 Bespreking autosampler & Radiografisch bootje

* Aanwezig: Tjeerd, Rob, Mirjam

**Autosampler**
 * Bug in autosampler: bij indrukken middelste knop, autosampler terug naar hoofdmenu
   * Blijkt te komen  door electrostatische ontlading (knoppen van metaal)
   * Tjeerd gaat kijken naar mogelijkheid van kunststof knoppen
 * afwijking in autosampler: Afwijking in volume wanneer pauze knop gebruikt wordt. Dit kan makkelijk aangepast worden
 * Voor bemonsteren vanaf quad 6-8m slang gewenst, 6 meter kan, langer moet getest worden

**Handmatig bedienen autosampler**
 * Voor het lopend bemonsteren bij met name sloten met begroeiing langs de wal, is handmatige bediening gewenst ipv automatisch bemonsteren
 * Elke autosampler aanpassen voor handmatig bemonsteren het meest gewenst
 * "bomgordel"knop als bediening
 *  Software persoon zit eerst op ander project, geschat 3 maand voor dat alles gerealiseerd is

**Remote control bootje**

 * Tjeerd heeft 2 bedrijven gevonden die karpervoerboten leveren die geschikt zijn om aan te passen
 * Vraag of ze deze met alleen de hull kunnen leveren
 * Tjeerd heeft ook naar radiografische video en besturings systemen gekeken
   * Geschatte kosten ~800 Euro
   * Tjeerd kan set bestellen om te testen
 * Knelpunt: om over langere afstanden te kunnen zenden is een ontheffing nodig van Agentschap Telecom
 * Tjeerd heeft al het een en andere uitgezocht wat betreft zendvermogen, en met ontheffingsvrij vermogen halen we misschien net de 500m
   * Voor meer is dus een ontheffing nodig
 

# 2021-04-13
 * aanwezig: Tjeerd, Rob, Wim & Mirjam

**Remote control bootje**

 * Tjeerd is naar bedrijf Baitstar gegaan voor info
 * Mogelijk geschikt model is Xpert van 750 euro
 * Bootje heeft redelijke snelheid, maar kan opgevoerd worden
 * Kan waarschijnlijk 5Km halen met huidige batterij, maar deze kan vervangen worden door krachtiger batterij
 * Boot heeft 3 "vleugels" ligt stabieler in het water dan de testbootjes van Wim
 * 2 schroeven
 * Moet gewicht autosampler kunnen dragen, maar autosampler kan lichtere batterij krijgen zodat met gemak autosampler en fles er in kunnen
 * Zit nu borstelmotor in, maar deze kan vervangen worden door krachtiger
 * Bijgeleverd besturingssysteem red de gewenste aftand niet
 * 1 bootje staat onder optie, als die persoon hem niet koopt kunnen wij hem kopen. Anders nieuw bootje in Mei
 * Mochten er ooit meer bootjes gewenst zij, dan is het misschien mogelijk om de boten kaal te krijgen, voor lagere prijs.
 * Alles met elkaar bootje bootje etc, waarschijnlijk ~1200 Euro

**Autosampler**

 * Tjeerd gaat kunstof knopper voor autosampler regelen
 * Tjeerd gaat knop handmatige bediening bouwen
 * Kijken naar optie voor waarschuwing wanneer bemonsterd moet worden, visueel of audio
 * Autosampler houdt afstand bij vanaf vorig punt, en kan dus compenseren met hoeveel volume er opgenomen wordt
 * Verschillende bemosnterings intervals, bvb 25, 50 en 100m
 * De software aanpassingen maken is ongeveer een week tijd, maar de saofware engineer zit nog op ander project
 * Tjeerd hoopt over 2 maand wat te hebben om te testen

# 27-05-2021

 * Aanwezig: Tjeerd, Rob & Mirjam

**1e test karper voerboot**

 * Foto’s en filmpje staan: MAD1000-P025-SP01 Bemonsteringsapparaten\E03 Autosampler varend remote control\images\baitstar
 * Bootje gaat goed om met extra gewicht
 * Snelheid ong. 3-4 Km per uur
 * Bootje nog niet voldoende kracht om door waterplanten heen te komen
 * Draadalg in schroeven veroorzaakt weerstand, maar makkelijk te verwijderen
 * Huidige besturing wat lastig werkt door aan/uit wisselen met schroeven
 * Bereik van remote control nog niet groot, kan ander syteem voor komen
 * Bootje kan nu ongeveer 5Km op batterij
 * Bootje kan aangepast worden, opgevoerd worden voor meer snelheid/kracht en besturing kan ook aangepast worden
 * Getest met een drone camera, werkt op zich prima, of langer bereik gewenst is moet in veld getest worden.
 * Teams overleg plannen met Abel voor regelen veld test

 **Handmatig bemonsteren autosampler**

 * Omdat kavel sloten niet aaneengesloten zijn afgezien van automatisch aan passen van de slok grote, omdat de autosampler dan de aftand tussen        sloten mee neemt, en er dan aldoor op pauze gedrukt moet worden.
 * Test met stok. Onhandig om telkens helemaal in te trekken. Makkelijker om op 1 na langste stand te houden.
 * Plastic knoppen op autosampler om statische elektriciteit storing op te lossen: knoppen steken beetje uit, wat in rugtas probleem op kan leveren. 

# 09-06-2021

**Voorbespreken veldtest**

 * Aanwezig: Abel, Tjeerd & Mirjam 

 * Abel voorziet dat het bootje vooral ingezet wordt in gebieden waar het moeilijk is om op een andere manier te komen, zoals bijvoorbeeld Alde Feanen.
 * Vraag wat is zicht zonder camera? ongeveer 100m, daarna bootje lastig nog te zien.
 * Waterplanten worden als grootste obstakel gezien
 * Vraag hoe gaat bootje om met golfslag? Golfslag niet zo’n probleem bootje is “trimaran” en behoorlijk stabiel. Heeft eerder moeite met tegen de wind in komen.
 * Voor handmatig bemonsteren ook lampje om sample punt aan te geven. Op quad is geluid lastig te horen.
 * Op quad kan gebruik gemaakt worden van optie nu sample op de autosampler
 * Voor gebruik op vliegende drone geen grote aanpassingen nodig. Is bij constructie rekening gehouden met op afstand bedienen.
 * Nog ongeveer 2 week nodig voor software aanpassingen autosampler, daarna test.
 * Als de quad arm klaar is wordt deze ook getest.
 * Test in de Alde Feanen met Abel, Tjeerd en Mirjam
 * Tjeerd prikt datum


# 07-07-2021

**veldtest bootje & handmatig bemonsteren**

 * Aanwezig: Abel, Jaap, Siebe, Thijs, Tjeerd, Mirjam

**Afstand bestuurbare bootje**

* Bestrijders zien de meerwaarde van het bootje vooral op plekken die ze op een ander manier niet kunnen bemonsteren.
  * Voorbeeld de plassen in de Alde Feanen, vertakkingen van waterwegen die te small/ondiep zijn voor boot.
* De huidige snelheid van het bootje (3-4)  is o.k.  Harder kan je hem lopend niet bij houden
  * Kunt niet zien of fles gevuld wordt
* Een zwaardere accu of zou handig zijn om het aantal kilometers voordat het opgeladen moet worden. Nu kunnen max 2 trajecten gedaan worden.
* Een besturingssysteem dat een waarschuwing geeft wanneer bootje buiten bereik komt is handig.
* Bootje oranje verven om zichtbaarheid te verbeteren
* Voerklep onder dicht maken, nu komt er water in wat niet direct een probleem is, maar een dichtklepje kan de weerstand verminderen.
* Bootje kon behoorlijk hard tegen de wind in varen met golfslag. 
* Bootje was stabiel ondanks dat het gewicht nog niet optimaal verdeeld is.
* Water planten probleem. Bootje komt niet door grote kroosvaren en draad alg heen.
  * Rekening houden met seizoen bij inzet bootje
  * Iets mee om draadalg en andere waterplanten uit schroeven te halen

**Handmatig bemonsteren**

* Software gedeelte prima, alles duidelijk en makkelijk te bedienen.
* Piepje te zacht bij niet te horen vanaf quad, en zelfs bij lopen in niet hard genoeg
* Voor quad zou het ideaal zijn als er een lampje op de autosampler of handvat komt om te zien wanneer bemonsteringsplek bereikt is.
* Autosampler op pauze zetten als er op plekken gelopen gereden wordt waar niet bemonsterd wordt.
* Handig als de autosampler aangeeft wanneer er 500ml bemonsterd is, aangezien het traject bijgehouden wordt op coypu app. 
  * Bestrijders moeten soms traject aanpassen, en dan is volume fles handiger
* Als er op de afstand die autosampler aangeeft niet bemonsterd kan worden, negeren. En op nu sample drukken wanneer dat wel kan.
* Vraag: Nu ingesteld op om de 50m monster, dit houden of na om de 100m?
* Als bemonsteringsinterval om de 50m blijft kan dan de optie 2.5Km vervangen worden voor een om de 100m programma?
  * Bestrijders willen autosampler gebruiken om de 100m bij te houden omdat de coypu app locatie indicator niet goed werkt.
  * Kan dit miscchien met een kleiner handzamer apparrat gedaan worden?
* De stok wordt uitgebreid getest als ze bezig gaan. Was vergeten mee te nemen naar test locatie. Hebben we daar achter gelaten
* Verder: luchtbubbels onder het bescherm laagje op autosampler vermoeilijkt soms het scannen
* Ook reflectie kan inscannen QR code bemoeilijken. Proberen met veranderen grote QR code of klein bijvoorbeeld beter werkt.
* Probleem met uitzetten autosampler.  Hoeft maar kort ingedrukt te worden, als te lang ingedrukt wordt doet hij een ander soort afsluiting. 
* Lang vast houden bedoeld voor wanneer autosampler software vastloopt.
  * Thijs gaat kijken of de tijd voor vasthouden aangepast kan worden zodat hij niet direct de “nood” aflsuiting doet.
* Kunststof kapjes op knoppen prima. Echte test komt in winter wanneer luchtvochtigheid lager is
* Vraag van TC mensen om meeting met Timo om vervolg autosampler na dit project te bespreken.

---
---
# Toodete omahinnaarvestus | Kasutusjuhend
Toodete omahinnaarvestuse lahendus sisaldab Microsoft Dynamics 365 Business Central-is järgmisi funktsionaalsusi:
* Arvelevõetud toodete omahindade automaatne ümberhindamine kaubaandmikukannetel
* Toodete omahindade simuleerimine lähtuvalt toodete retseptides (BOM-ides) olevate materjalide, ressursside, töökeskuste või masinakeskuste ühikuhindade muutumisest
* Toodete keskmiste müügihindade simuleerimine
* Omahinna aruanne

## **Sisukord**
* [Seadistused](#seadistused)
* [Arvelevõetud toodete omahindade automaatne ümberhindamine kaubaandmikukannetel](#arvelevõetud-toodete-omahindade-automaatne-ümberhindamine-kaubaandmikukannetel)
  * [Proportsionaalne kaubaandmikukannete ümberhindamine](#proportsionaalne-kaubaandmikukannete-ümberhindamine)
  * [Detailne kaubaandmikukannete ümberhindamine](#detailne-kaubaandmikukannete-ümberhindamine)
* [Toodete omahindade simuleerimine](#toodete-omahindade-simuleerimine)
  * [Materjalide simuleeritud kulu haldamine](#materjalide-simuleeritud-kulu-haldamine)
  * [Ressursside simuleeritud kulu haldamine](#ressursside-simuleeritud-kulu-haldamine)
  * [Töökeskuste simuleeritud kulu haldamine](#töökeskuste-simuleeritud-kulu-haldamine)
  * [Masinakeskuste simuleeritud kulu haldamine](#masinakeskuste-simuleeritud-kulu-haldamine)
* [Toodete müügihindade simuleerimine](#toodete-müügihindade-simuleerimine)
* [Omahinna aruanne](#omahinna-aruanne)

#### Seadistused
Seadistused tehakse Business Centrali vormil <**Toote omahinna seadistus**>.
Kiirkaardil <**Ümberhindamine**> seadistatakse kaubaandmikukannete automaatse ümberhindamise jaoks väljad:

|**Väli**|**Selgitus**|
|-|-|
|Žurnaali mall|Kaubažurnaalide mallidest Kauba ümberhindamisžurnaal|
|Žurnaali tööleht|Ümberhindamisžurnaali töölehe nimi|
|Žurnaali lähtekood|Allika tähis|
|Ümberhindamise summa dimensioon|Kululiikide dimensioon, mille dimensiooniväärtus lisatakse vastava kululiigi summade ümberhindamise kannetele|
|Jagamatu jäägi žurnaali mall|Peažurnaali mall toodetud toodangu andmikukannete ümberhindamisel tekkiva jagamatu jäägi suunamiseks peažurnaali ridadele|
|Jagamatu jäägi žurnaali tööleht|Peažurnaali töölehe nimetus, millele suunatakse toodete andmikukannete ümberhindamisel tekkinud jagamatu jäägi summa. Sellele peažurnaali töölehele luuakse eraldi numbriseeria, selleks et vastavad kanded oleksid eristatavad.|
|Jagamatu jäägi PR konto|Pearaamatu konto, millele konteeritakse ümberhindamise käigus tekkiv jagamatu jääk.|
|Jagamatu jäägi Korr. PR konto|Korrespondeeruv pearaamatu konto, millele konteeritakse ümberhindamise käigus tekkiv jagamatu jääk.|


Kiirkaardil <**Omahinna aruande seadistus**> seadistatakse omahinna aruandes kuvatavad veerud, dimensioonid, vaikeväärtused jne. järgnevalt:



* Omahinna aruandes kuvatakse eraldi veergudes dimensioonid, kui need dimensioonid on seadistatud vormil <**Toote omahinna seadistus**>. Aruande veerus kuvatakse toote kaubakaardile vaikedimensioonina määratud dimensiooniväärtused. Aruandesse saab seadistada 3 dimensiooni veergu ja selleks täidetakse järgmised väljad:

  1. Esimene dimensioon
  2. Teine dimensioon
  3. Kolmas dimensioon



* Omahinna aruandes kuvatakse toodete komplekteerimiskooslustes (BOM-is) sisalduvate kulude väärtused koondatuna ressursirühmadesse. Need 4 ressursirühma, mille BOM-i väärtusi soovitakse eraldi kuvada omahinna aruandes, tuleb seadistada vormil <**Toote omahinna seadistus**>. Kui väli jätta tühjaks, siis vastavat veergu omahinna aruandes ei kuvata. 4 ressursirühma saab määrata järgmistel väljadel:

  1. Esimene ressursirühm
  2. Teine ressursirühm
  3. Kolmas ressursirühm
  4. Neljas ressursirühm



* Kui kasutatakse BC tootmismoodulit ja arvestuslikke kulusid konteeritakse  töökeskuste kaudu, siis omahinna aruandes saab eraldi veergudes kuvada toodete arvestuslikud kulud töökeskuste rühmades, kui vastavad töökeskuste rühmad määrata vormil <**Toote omahinna seadistus**>. Kui vastavaid väljasid seadistustes ei täideta, siis need veerud aruandes ei avaldu. 4 töökeskuse rühma saab määrata järgmistel väljadel:

  1. Esimene töökeskuse rühm
  2. Teine töökeskuse rühm
  3. Kolmas töökeskuse rühm
  4. Neljas töökeskuse rühm



* Nupp <**Kuva kaubakategooria**> tekitab omahinna aruandesse veeru, milles kuvatakse kaubakaartidel väljal <**Kaubakategooria**> määratud kaubakategooria.



* Nupp <**Kuva GTIN**> tekitab omahinna aruandesse veeru, milles kuvatakse toote kaubakaardil väljale <**GTIN**> määratudnumbrid.



* Nupp <**Kuva simuleeritud müügihind**> toob omahinna aruandes nähtavale veerud simuleeritud müügihinnaga.



* Nupp <**Kuva tegelik müügihind**> toob omahinna aruandes nähtavale veeru <**Tegelik müügihind**>, kus kuvatakse valitud perioodil müüdud toodete keskmine müügihind.



* Väljale <**Tegeliku müügihinna dimensioon**> saab valida dimensiooni, mille väärtuste järgi soovitakse filtreerida omahinna aruande veerus <**Tegelik omahind**> kajastuvat keskmist müügihinda (klient, piirkond vms.)



* Väljal <**Pakkematerjali varude konteeringurühm**> määratakse need pakkematerjalide varude konteeringurühmad, mida kuvatakse omahinna aruandes veerus <**Pakend**>. Kui see väli jääb seadistuses täitmata, siis vastavad pakendi väärtused lisatakse veergu <**Materjal**>.



* Väljal <**Vaikimisi periood**> määratakse, millist perioodi liiki omahinna aruandes vaikimisi kuvatakse (Päev, Nädal, Kuu, Kvartal, Aasta)



* Väljal <**Vaikimisi perioodide arv**> määratakse, mitu tegelike kulude omahinna perioodi tagasiulatuvalt Omahinna aruandes kajastatakse.





#### **Arvelevõetud toodete omahindade automaatne ümberhindamine kaubaandmikukannetel**



Arvestusliku omahinnaga arvelevõetud toodete omahinnad saame Business Centralis tegelikeks omahindadeks, kui teeme arvelevõetud toodete kaubaandmikukannete ümberhindamise peale arvestusperioodi lõppu, kui perioodi tegelikud tootmiskulud on lõplikult selgunud.  Automaatset arvelevõetud toodete omahindade ümberhindamist kaubaandmikukannetel saab teha Kauba ümberhindamisžurnaalis (<**Avaleht**> -> <**Kaubakannete ümberhindamine**> 2 erineval viisil:

&#x09;1. Proportsionaalselt

&#x09;2. Detailselt kululiikide lõikes

##### 

##### **Proportsionaalne kaubaandmikukannete ümberhindamine**



###### **Proportsionaalset kaubaandmikukannete automaatset ümberhindamist saab teha:**

&#x09;1. Koguse järgi (tooteühiku alusmõõtühikus)

&#x09;2. Tooteühiku arvelevõetud omahinna järgi



###### **Proportsionaalse kaubaandmikukannete automaatse ümberhindamise käivitamise parameetrid:**



|**Väli/Nupp**|**Selgitus**|
|-|-|
|Alguskuupäev|Kuupäevavahemiku alguskuupäev|
|Lõppkuupäev|Kuupäevavahemiku lõppkuupäev|
|Kande liik|Kui kasutatakse BC komplekteerimise lahendust, siis tuleb valida kande liigiks <**Komplekteerimise väljund**>, kui kasutatakse tootmismoodulit, siis tuleb valida kande liigiks <**Väljund**>.|
|Kauba nr.|Kauba numbri(d) saab panna filtrisse, kui soovitakse kindlate teatud kaupade kaubaandmikukandeid ümber hinnata.|
|Varude konteeringurühm|Varude konteeringurühmaks tuleb valida valmistoodete konteeringurühmad, sest peamiselt hindame ümber lõpptoodet.|
|Dokumendi nr. konteerimiseks|Sisestada dokumendi number, mis läheb ümberhindamise kande dokumendi numbriks.|
|Ümberhindamise kogusumma|Summa, mida soovitakse valitud kuupäevavahemikul toodetud toodete omahinnale jagada (+/-).|
|Jagamisalus|Valikuteks on <**Proportsionaalne kogusega**> või<br /><**Proportsionaalne** (arvelevõetud) **omahinnaga**>|
|Põhjuse tähis|Tähis, mis läheb kandele kaasa ja mis tähistab ümberhindamist ja ümberhindamise perioodi.|
|Ümberhindamise summa dimensiooniväärtus|Soovi korral saab lisada ümberhindamise kandele dimensiooniväärtuse (see võib tähistada kululiiki). See väli võib jääda ka tühjaks.|
|Nupp <**Konteeri automaatselt**>|Kui nupp on välja lülitatud, siis süsteem loob peale käivitamist automaatselt kanded Kauba ümberhindamise žurnaali töölehele koos jagatud summadega, kuid ei konteeri. Kui nupp on sisse lülitatud, siis tööleht konteeritakse automaatselt.|
|Nupp <**Algse kande dok. nr.**>|Kui nupp on sisse lülitatud, siis tekib ümberhindamise kandele sama number, mis kaubaandmikukandel algselt konteeriti. Sellisel juhul ei täideta välja <**Dokumendi nr. konteerimiseks**>.|



##### 

##### **Detailne kaubaandmikukannete ümberhindamine**

###### 

###### **Detailse kaubaandmikukannete ümberhindamise käivitamise parameetrid:**



|**Väli/Nupp**|**Selgitus**|
|-|-|
|Alguskuupäev|Kuupäevavahemiku alguskuupäev|
|Lõppkuupäev|Kuupäevavahemiku lõppkuupäev|
|Kande liik|Kui kasutatakse BC komplekteerimise lahendust, siis tuleb valida kande liigiks <**Komplekteerimise väljund**>, kui kasutatakse tootmismoodulit, siis tuleb valida kande liigiks <**Väljund**>.|
|Kauba nr.|Kauba numbri(d) saab panna filtrisse, kui soovitakse kindlate teatud kaupade kaubaandmikukandeid ümber hinnata.|
|Varude konteeringurühm|Varude konteeringurühmaks tuleb valida valmistoodete konteeringurühmad, sest peamiselt hindame ümber lõpptoodet.|
|Dokumendi nr. konteerimiseks|Sisestada tuleb dokumendi number, mis läheb ümberhindamise kande dokumendi numbriks.|
|Detailsete kulude jagamise summa|Sellele väljale tekib summa peale detailse jagamise kaartide täitmist, selleks et oleks ülevaade, kui suures summas kokku ümberhindamist tehakse.|
|Põhjuse tähis|Tähis, mis läheb kandele kaasa ja mis tähistab ümberhindamist ja ümberhindamise perioodi.|
|Nupp <**Algse kande dok. nr.**>|Kui nupp on sisse lülitatud, siis tekib ümberhindamise kandele sama number, mis kaubaandmikukandel algselt konteeriti. Sel juhul ei täideta välja <**Dokumendi nr. konteerimiseks**>.|
|Nupp <**Detailne jagamine**>|Nupu sisselülitamisel saame kasutada ümberhindamisel detailset kulude jagamist.|
|Nupp <**Arvuta proportsionaalselt (Alus)**>|Detailsel kulude jagamisel proportsionaalsel ümberhindamisel koguse järgi lähtub süsteem  alusmõõtühikust.|
|Nupp <**Arvuta proportsionaalselt teise mõõtühiku järgi**>|Detailsel kulude jagamisel proportsionaalsel ümberhindamisel koguse järgi lähtub süsteem teisest mõõtühikust, mis määratakse järgmisel väljal <**Teise mõõtühiku tähis**>.|
|Teise mõõtühiku tähis|Mõõtühiku tähis, millest süsteem lähtub proportsionaalsel ümberhindamisel koguse järgi.|
|Link <**Loo uus detailne jagamine**>|Lingile vajutamine avab vormi, kus saame määrata detailse kulude jagamise parameetrid.|



Avaneval vormil <**Detailne kulude jagamine**> saab nupust <**Detailse jagamise parameetrid**> kululiikide lõikes ette valmistada kaardid jagatavate summade kaubaandmikukannetele jagamiseks.



###### **Detailse kulude jagamise kululiikidele jagamise parameetrid:**

&#x20;

|**Väli/Nupp**|**Selgitus**|
|-|-|
|Ümberhindamise summa dimensiooniväärtus|Kululiiki tähistav dimensiooniväärtus, mis vastava kulu jagamise kandele külge läheb.|
|Nupp <**Arvuta proportsionaalselt (Alus)**>|Kui see nupp on sisse lülitatud, siis selle kululiigi jagatav summa jagatakse toodetele proportsionaalselt alusmõõtühiku koguste järgi.|
|Nupp <**Arvuta proportsionaalselt teise mõõtühiku järgi**>|Kui see nupp on sisse lülitatud, siis selle kululiigi jagatav summa jagatakse toodetele proportsionaalselt teise mõõtühiku koguste järgi.|
|Teise mõõtühiku tähis|Teine mõõtühik, mille järgi jagatavad summad toodetele jagatakse. See mõõtühik peab olema seadistatud toodete kaubakaartidel kauba mõõtühikute tabelis seosega alusmõõtühiku kogusele.|
|Põhjuse tähis|Põhjuse tähis ilmub automaatselt, kui põhjuse tähis on määratud Kaubakannete ümberhindamise käivitamise parameetrites. Antud väljal saab ka teise põhjuse tähise määrata.|
|Ümberhindamise summa kokku|Sellele väljale määratakse selle kaardi kululiigi toodetele jagatav summa.|
|Jagamisaluse dimensioon 1|Valida dimensioon, mille väärtuste lõikes soovitakse toodete kogused konteeritud kaubaandmikukannetel grupeerida (näiteks OSAKOND, KAUBAKATEGOORIA, KAUBAARTIKKEL jne)|
|Jagamisaluse dimensioon 2|Valida dimensioon 2 siis, kui konteeritud toodete kaubaandmikukannetel soovitakse koguseid grupeerida kahe dimensiooni järgi ehk siis kui Jagamisaluse dimensioon 1 on näiteks OSAKOND ja Jagamisaluse dimensioon 2 valitakse KAUBAKATEGOORIA jne. Väli jääb tühjaks, kui jagamine tehakse ainult Jagamisealuse dimensioon 1 järgi.|
|Jagamisaluse dimensioon 1 väärtuse filter|Saab valida (või ka välistada) konkreetsed dimensiooniväärtused, millega on toodete kaubaandmikukanded konteeritud.|
|Jagamisaluse dimensioon 2 väärtuse filter|Saab valida (või ka välistada) konkreetsed dimensiooniväärtused, millega on toodete kaubaandmikukanded konteeritud.|





Peale vajalike väljade täitmist vajutades nupule <**Edasi**> avaneb järgmine vorm, kuhu süsteem on genereerinud read vastavalt Detailse kulude jagamise kaardi parameetritele.



###### **Detailse kulude jagamise vormi veerud:**



|**Väli**|**Selgitus**|
|-|-|
|Ümberhindamise summa dimensiooniväärtus|Sellele väljale ilmub selle kululiigi dimensiooniväärtus, mis  määrati detailsete kuude jagamise kaardi parameetrites ja mille summad jagatakse vastavalt jagamisaluse dimensioonidele.|
|Ümberhindamise summa|Rea summa, mis on proportsionaalse jagamisega reale genereeritud, sisestatud käsitsi või tekkinud Ümberhindamise % määramisest väljale <**Ümberhindamise %**>.|
|Ümberhindamise %|Vastavale jagamisaluse dimensiooniväärtuse järgi tekkinud reale määratav summa protsent, mille käsitsi sisestamisel tekib väljaarvutatud summa väärtus veergu <**Ümberhindamise summa**> või tekib vastav protsent reale automaatselt, kui on parameetrites on sisse lülitatud nupp <**Arvuta proportsionaalselt**..>.|
|Kogus (Alus)|Sellele väljale tekib jagamisaluse dimensiooniväärtuse järgi genereeritud vastava rea parameetrites määratud kuupäevavahemiku toodetud toodete kogus alusmõõtühiku järgi.|
|Kogus|Sellele väljale tekib jagamisaluse dimensiooniväärtuse järgi genereeritud vastava rea parameetrites määratud kuupäevavahemiku toodetud toodete kogus teise mõõtühiku järgi.|
|Mõõtühiku tähis|Teise mõõtühiku tähis, kui parameetrites on määratud kulude jagamine teha teise mõõtühiku järgi.|
|Jagamisaluse dimensioon 1|Rea jagamisaluse dimensioon 1 väärtus|
|Jagamisaluse dimensioon 2|Rea jagamisaluse dimensioon 2 väärtus|
|Põhjuse tähis|Kulu jagamise põhjuse tähis|
|Jagatud kulud dimensiooniväärtusele|Ridadele juba jagatud kululiigi kogusumma|
|Jagatavad kulud dimensiooniväärtusele|Ridadele jagatav kululiigi kogusumma|
|Vahe|Näitab summat, mille väärtus on vastavale kululiigile veel jagamata. Jagamise lõpuks peab sellel väljal olev summa olema null.|





###### **Vormil on nupud:**



|**Nupp**|**Selgitus**|
|-|-|
|Kustuta valitud read|Genereeritud ridade hulgast saab märkida read, mida saab kustutada vajutades nuppu <**Kustuta valitud read**>|
|Tagasi|Kui selgub, et soovitakse detailse jagamise parameetreid muuta, siis vajutada nupule <**Tagasi**>.|
|Lõpeta|Kui kõikidele ridadele on jagamisele minevad summad jagatud, siis vajutada nupule <**Lõpeta**>.|





Ümberhindamise summade jagamisel ridadele tuleb jälgida, et jagamise lõpetuseks peab veerus <**Vahe**> olema null. See tähendab, et kõik jagatud summad on ridadele jagatud. Ümberhindamise summade jagamist saab jätkata ka terviktabelis <**Detailne kulude jagamine**>, kui tekib selline vajadus või kui summasid soovitakse jagada Excelis.



Peale nupu <**Lõpeta**> vajutamist kantakse vormilt andmed terviktabelisse <**Detailne kulude jagamine**> ning järgmise kululiigi ümberjagamise summade ettevalmistamiseks täidetakse järgmine detailsete kulude jagamise kaart, vajutades nupule <**Kulude jagamise parameetrid**>.





###### **Ümberhindamise summade või protsentide määramine Excelis**

###### 

Terviktabelisse <**Detailne kulude jagamine**> saab ümberhindamise summad või protsendid tabeli ridadele lisada ka **Excelis**. Selleks tuleb kululiikide kaardid ette valmistada, tekitades kulude jagamiseks vajalikud read kululiikide lõikes vormile <**Detailne kulude jagamine**>. Kui ei ole kasutatud proportsionaalset jagamist, siis on vormi väljad <**Ümberhindamise summa**> ja <**Ümberhindamise protsent**> tühjad.



Tabelis ettevalmistatud read saab saata Exceli tabelisse vajutades nuppu <**Excel**> -> <**Ekspordi Excelisse**>. Avaneva Exceli tabeli saab salvestada arvutisse ja täita vajalike ümberhindamise summade või protsentidega Excelis olevad read. NB! Excelis muudetavad ja täidetavad read tuleb täita nii, et konkreetse rea peal täidetakse kas ainult veerg <**Ümberhindamise summa**> või <**Ümberhindamise %**> ja teine veerg jääb tühjaks.



Exceli tabelis saab muuta ka veerus <**Jagatavad kulud dimensiooniväärtusele**> summat, kui selgub, et sellele kululiigile kogu jagatav summa erineb algselt Excelisse saadetud summale. Vastav summa tuleb muuta kõikidel selle kululiigiga seotud ridadel, kuna summa veerus <**Jagatavad summad dimensiooniväärtusele**> on summa, mis on kogu selle kululiigi jagamisele kuuluv summa kokku.



Kui Exceli tabelis on Ümberhindamise summad või ümberhindamise protsendid määratud, siis saab selle importida vormile <**Detailne kulude jagamine**> vajutades nuppu <**Excel**> -> <**Impordi Excelist**>.

&#x20;



###### **Detailsete kulude konteerimine kaubaandmikukannetele**



Kui kõikide kululiike jaoks on kulude jagamise read terviktabelisse <**Detailne kulude jagamine**> toodud, veerus <**Vahe**> on kõikidel ridadel 0 ja kõik muudatused tabelis on tehtud, siis lõpetuseks tuleb vajutada nupule <**Sule**>. Vorm sulgub ja avaneb funktsiooni parameetrite vorm, kus väljal <**Detailsete kulude jagamise summa**> saame näha detailse jagamise ettevalmistamisega kaubaandmikukannetele jagatava kogusumma, mis läheb konteerimisele.



Konteerimiseks  tuleb vajutada nupule <**OK**>. Süsteem konteerib automaatselt kululiikide lõikes terviktabelisse <**Detailne kulude jagamine**> vastavalt määratud summad kaubaandmikukannetele, lisades väärtuskannetele ja pearaamatukannetele vastava kululiigi dimensiooniväärtuse.





#### **Toodete omahindade simuleerimine**



Toodete omahinna simuleerimiseks on kauba-, ressursi-, töö- ja masinakeskuste kaartidele loodud eraldi väli <**Simuleeritud kulu summa**>. Sellele väljale saab määrata ühiku simuleeritud kulu väärtuse, mille järgi arvutatakse toote simuleeritud arvestuslik omahind retsepti (BOM-i) järgi vormil <**Omahinna aruanne**>.



Kaartidel loodud väljadele sisestatavad ühiku maksumused on sünkroonis sama infoga järgmistes tabelites:

* <**Halda materjali simuleeritud kulu**>
* <**Halda ressursi simuleeritud kulu**>
* <**Halda töökeskuste simuleeritud kulu**>
* <**Halda masinakeskuste simuleeritud kulu**>



###### **Materjalide simuleeritud kulu haldamine**



Vormil <**Halda materjali simuleeritud kulu**> saame massiliselt muuta simuleeritud kulu summa väärtuseid kaubakaartidel. Simuleeritud ühiku maksumused lisame nendele kaupadele, millel ei ole kooslust, kuna eesmärk on näha toote komponentide hindade muutumise mõju toodete retseptide (BOM-ide) järgi arvutatud arvestuslikes omahindades.



**Vormil on järgmised veerud:**



|**Veerg**|**Selgitus**|
|-|-|
|Nr.|Kaubakood|
|Kirjeldus|Kaubakoodi kirjeldus|
|Simuleeritud kulu summa|Ühiku simuleeritud kulu summa, mis on sünkroonis kaubakaardi väljal <**Simuleeritud kulu summa**> oleva simuleeritud ühiku kulu summaga.|
|Ühiku omahind|Kauba ühiku keskmine tegelik omahind|



Vormil saab filtreeritud kaupadel korraga simuleeritud ühiku kulu summat muuta. Selleks tuleb vajutada nuppu <**Muuda simuleeritud kulusid**>. Väljale <**Muudatus**> saab määrata väärtuse, mille võrra kauba ühiku omahinna väärtust soovitakse muuta. Kui soovitakse kauba ühiku omahinda muuta protsendiga, siis väljale <**Muudatus**> määratud väärtus on protsent, kui lülitada sisse nupp <**Protsent**>. Väärtus väljal <**Muutus**> saab olla nii positiivne kui ka negatiivne.



Kaupade simuleeritud kulu summa lähtestamiseks kaupade ühiku omahindadele tuleb vastavad kaubad välja filtreerida ja siis vajutada nupule <**Lähtesta simuleeritud kulud**>.





###### **Ressursside simuleeritud kulu haldamine**



Vormil <**Halda materjali simuleeritud kulu**> saame massiliselt muuta simuleeritud kulu summa väärtuseid ressursikaartidel.



**Vormil on järgmised veerud:**



|**Veerg**|**Selgitus**|
|-|-|
|Nr.|Ressursi kood|
|Nimetus|Ressursi koodi nimetus|
|Ressursirühma nr.|Ressursirühma kood|
|Simuleeritud kulu summa|Ühiku simuleeritud kulu summa, mis on sünkroonis ressursi kaardi väljal <**Simuleeritud kulu summa**> oleva simuleeritud ühiku kulu summaga.|
|Ühiku omahind|Ressursikaardil määratud ühiku omahind|



Vormil saab filtreeritud ressurssidel korraga simuleeritud ühiku kulu summat muuta. Selleks tuleb vajutada nuppu <**Muuda simuleeritud kulusid**>. Väljale <**Muudatus**> saab määrata väärtuse, mille võrra ressursi ühiku omahinna väärtust soovitakse muuta. Kui soovitakse ressursi ühiku omahinda muuta protsendiga, siis väljale <**Muudatus**> määratud väärtus on protsent, kui lülitada sisse nupp <**Protsent**>. Väärtus väljal <**Muutus**> saab olla nii positiivne kui ka negatiivne.



Ressursside simuleeritud kulu summa lähtestamiseks ressursside ühiku omahindadele tuleb vastavad ressursid välja filtreerida ja vajutada nupule <**Lähtesta simuleeritud kulud**>.





###### **Töökeskuste simuleeritud kulu haldamine**



Vormil <**Halda töökeskuste simuleeritud kulu**> saame massiliselt muuta simuleeritud kulu summa väärtuseid töökeskuste kaartidel.



**Vormil on järgmised veerud:**



|**Veerg**|**Selgitus**|
|-|-|
|Nr.|Töökeskuse kood|
|Nimetus|Töökeskuse nimetus|
|Töökeskuse rühma tähis|Töökeskuse rühma kood|
|Simuleeritud kulu summa|Ühiku simuleeritud kulu summa, mis on sünkroonis töökeskuse kaardi väljal <**Simuleeritud kulu summa**> oleva simuleeritud ühiku kulu summaga.|
|Ühiku omahind|Töökeskuse kaardil määratud ühiku omahind|



Vormil saab filtreeritud töökeskustel korraga simuleeritud ühiku kulu summat muuta. Selleks tuleb vajutada nuppu <**Muuda simuleeritud kulusid**>. Väljale <**Muudatus**> saab määrata väärtuse, mille võrra töökeskuse ühiku omahinna väärtust soovitakse muuta. Kui soovitakse töökeskuse ühiku omahinda muuta protsendiga, siis väljale <**Muudatus**> määratud väärtus on protsent, kui lülitada sisse nupp <**Protsent**>. Väärtus väljal <**Muutus**> saab olla nii positiivne kui ka negatiivne.



Töökeskuste simuleeritud kulu summa lähtestamiseks töökeskuste ühiku omahindadele tuleb vastavad töökeskused välja filtreerida ja vajutada nupule <**Lähtesta simuleeritud kulud**>.





###### **Masinakeskuste simuleeritud kulu haldamine**



Vormil <**Halda töökeskuste simuleeritud kulu**> saame massiliselt muuta simuleeritud kulu summa väärtuseid masinkeskuste kaartidel.



**Vormil on järgmised veerud:**



|**Veerg**|**Selgitus**|
|-|-|
|Nr.|Masinkeskuse kood|
|Nimetus|Masinkeskuse nimetus|
|Simuleeritud kulu summa|Ühiku simuleeritud kulu summa, mis on sünkroonis masinkeskuse kaardi väljal <**Simuleeritud kulu summa**> oleva simuleeritud ühiku kulu summaga.|
|Ühiku omahind|Masinakeskuse kaardil määratud ühiku omahind|



Vormil saab filtreeritud masinkeskustel korraga simuleeritud ühiku kulu summat muuta. Selleks tuleb vajutada nuppu <**Muuda simuleeritud kulusid**>. Väljale <**Muudatus**> saab määrata väärtuse, mille võrra masinkeskuse ühiku omahinna väärtust soovitakse muuta. Kui soovitakse masinkeskuse ühiku omahinda muuta protsendiga, siis väljale <**Muudatus**> määratud väärtus on protsent, kui lülitada sisse nupp <**Protsent**>. Väärtus väljal <**Muutus**> saab olla nii positiivne kui ka negatiivne.



Masinkeskuste simuleeritud kulu summa lähtestamiseks masinkeskuste ühiku omahindadele tuleb vastavad masinkeskused välja filtreerida ja vajutada nupule <**Lähtesta simuleeritud kulud**>.





#### **Toodete müügihindade simuleerimine**



Toodete müügihindade simuleerimiseks on kaubakaartidele loodud eraldi väli <**Simuleeritud müügihind**>. Sellele väljale saab määrata ühiku simuleeritud müügihinna, mida kuvatakse vormil <**Omahinna aruanne**> veerus <**Simul. müügihind**>. Toodete müügihindu saab massiliselt simuleerida vormil <**Halda simuleeritud müügihindu**>.



**Vormil on järgmised veerud:**



|**Veerg**|**Selgitus**|
|-|-|
|Nr.|Kaubakood, millel on kooslus|
|Kirjeldus|Kaubakoodi kirjeldus|
|Simuleeritud müügihind|Simuleerimise tulemusel saadud kauba ühiku müügihind|
|Tegelik müügihind|Keskmine ühiku tegelik müügihind, mis on arvutatud väljade <**Perioodi algus**> ja <**Perioodi lõpp**> vahemikus selle kauba müükidelt.|
|Simul.%|Ühiku simuleeritud müügihinna erinevus tegelikust müügihinnast protsentides|



Müügihinna simuleerimiseks on kõigepealt vaja tekitada vormile <**Halda simuleeritud müügihindu**> tegelik müügihind. Selleks tuleb määrata väljadele <**Perioodi algus**> ja <**Perioodi lõpp**> viimase aruandeperioodi kuupäevavahemik, mille kohta toodete keskmine tegelik müügihind arvutatakse.

Peale kuupäevavahemiku määramist vajutage nupule <**Arvuta tegelik müügihind**>.



Simuleeritud müügihinna võib väljale sisestada, kuid kui soovitakse müügihinda simuleerida lähtuvalt tegelikust müügihinnast, siis vajutada nupule <**Muuda simuleeritud müügihindu**>. Avaneval vormil saame määrata väärtuse, mille võrra tegelikku müügihinda muuta või kui muutust soovitakse protsentides, siis tuleb lülitada sisse nupp <**Protsent**>.



Kui soovitakse simuleeritud müügihinnad tagasi muuta võrdseks tegelikule müügihinnale, siis tuleb vajutada nuppu <**Lähtesta tegelikule hinnale**>.



Simuleeritud müügihinnad ilmuvad Omahinna aruandesse, kus simuleeritud müügihinnast lähtuvalt kuvatakse toodete kasumlikkus ja müügimarginaal.



#### **Omahinna aruanne**



Omahinna aruande väljal <**Olek**> kuvatakse staatust, kas kogu aruandes on kõik väärtused välja arvutatud.



###### **Omahinna aruande valikud:**



|**Valik**|**Selgitus**|
|-|-|
|Periood|Võimalus on valida perioodiks <**Päev>**, <**Nädal**>, <**Kvartal**>, <**Kuu**>, <**Kvartal**>, <**Aasta**>|
|Perioodide arv|Perioodide arv on aruandes tegelikke omahindasid kuvatavate kuude arv|
|Kohandatud perioodi alguskuupäev|Kui on soov vaadata Perioodist erinevat kuupäevavahemikku, siis siia lahtrisse määratakse alguskuupäev.|
|Kohandatud perioodi lõppkuupäev|Kui on soov vaadata Perioodist erinevat kuupäevavahemikku, siis siia lahtrisse määratakse lõppkuupäev.|
|Kulu mõõtühik|Kui toodete infot soovitakse vaadata alusmõõtühikust erinevas mõõtühikus, siis sellele väljale tuleb valida vastav mõõtühik. Eelduseks on, et vastav seos alusmõõtühikuga on kaupadel kaubakaardil loodud.|





###### **Omahinna aruande Filtrid:**



|**Filter**|**Selgitus**|
|-|-|
|Kauba nr.|Saab filtreerida kaubakoodi järgi (sh kaubakoodide vahemikud)|
|Esimene dimensioon|Kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**> on täidetud väli <**Esimene dimensioon**>, siis selle dimensiooni dimensiooniväärtuste järgi saab filtreerida.|
|Teine dimensioon|Kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande** **seadistus**> on täidetud väli <**Teine dimensioon**>, siis selle dimensiooni dimensiooniväärtuste järgi saab filtreerida.|
|Kolmas dimensioon|Kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**> on täidetud väli <**Kolmas dimensioon**>, siis selle dimensiooni dimensiooniväärtuste järgi saab filtreerida.|
|Alusmõõtühik|Kui aruandes soovitakse kuvada ainult teatud alusmõõtühikus tooteid, siis sellele väljale saab vastava alusmõõtühiku filtriks panna.|
|Üld toote konteeringurühm|Aruandes kuvatavate toodete üld toote konteeringurühmad|
|Varude konteeringurühm|Aruandes kuvatavate toodete varude konteeringurühmad|
|Tegeliku müügihinna filter|Kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**> on määratud dimensioon, mille järgi tegelikku müügitulu filtreerida, siis selle dimensiooniväärtusega saab filtreerida andmeid veerus <**Tegelik müügihind**>.|





* Omahinna aruande valikud ja filtrid saab peita nupust <**Peida valikud**>.
* Omahinna aruande tegelike kulude aruandeperioode saab muuta nupust <**Eelmine periood**> ja <**Järgmine periood**>.
* Omahinna aruande perioode saab lähtestada vajutades nuppu <**Lähtesta perioodid**>.
* Omahinna aruande filtrid saab eemaldada nupust <**Eemalda filtrid**>.
* Omahinna aruande saab saata Exceli tabelisse nupust <**Ekspordi Excelisse**>.





###### **Omahinna aruandes saab kuvada järgmised veerud:**



|**Veerg**|**Selgitus**|
|-|-|
|Alusmõõtühik|Toote kaubakaardil määratud alusmõõtühik|
|Kaubakategooria tähis|Toote kaubakaardil määratud kaubakategooria|
|Esimese dimensiooni väärtus|Toote kaubakaardil määratud vaikimisi dimensiooniväärtus (Esimene dimensioon Omahinna aruande seadistuses vormil <**Toote omahinna seadistus**>)|
|Teise dimensiooni väärtus|Toote kaubakaardil määratud vaikimisi dimensiooniväärtus (Teine dimensioon Omahinna aruande seadistuses vormil <**Toote omahinna seadistus**>)|
|Kolmanda dimensiooni väärtus|Toote kaubakaardil määratud vaikimisi dimensiooniväärtus (Kolmas dimensioon Omahinna aruande seadistuses vormil <**Toote omahinna seadistus**>)|
|GTIN/EAN|GTIN/EAN kood kaubakaardil|
|Nr.|Tootekood vormil <**Kaubad**>|
|Kirjeldus|Toote kirjeldus|
|Materjal|Arvutatud materjalikulu retsepti (BOM-i) järgi 1 tooteühiku kohta (keskmise tegeliku laoväärtuse järgi)|
|Pakend|Arvutatud pakendi kulu retsepti (BOM-i) järgi 1 tooteühiku kohta (keskmise tegeliku laoväärtuse järgi). Kui Pakend ei ole seadistatud vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**>, siis arvutatakse pakend omahinna aruande veergu <**Materjal**>.|
|Esimene ressursirühm või esimene töökeskuse rühm|Ilmub aruandesse, kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**> on täidetud väli <**Esimene ressursirühm**> või <**Esimene töökeskuse rühm**>.|
|Teine ressursirühm või teine töökeskuse rühm|Ilmub aruandesse, kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**> on täidetud väli <**Teine ressursirühm**> või <**Teine töökeskuse rühm**>.|
|Kolmas ressursirühm või kolmas töökeskuse rühm|Ilmub aruandesse, kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**> on täidetud väli <**Kolmas ressursirühm**> või <**Kolmas töökeskuse rühm**>.|
|Neljas ressursirühm või neljas töökeskuse rühm|Ilmub aruandesse, kui vormil <**Toote omahinna seadistus**>, blokis <**Omahinna aruande seadistus**> on täidetud väli <**Neljas ressursirühm**> või <**Neljas töökeskuse rühm**>.|
|Võimsus kokku|Retsepti (BOM-i) järgi 1 tooteühiku kohta arvutatud kulud kokku v.a. BOM-is liigiga <**Kaup**> kulud.|
|Arvestuslik omahind|Retsepti (BOM-i) järgi arvutatud keskmine 1 tooteühiku arvestuslik omahind|
|Aruandekuu (-periood)|Toote keskmine tegelik omahind  aruandekuus (-perioodis). Aruandekuu (-periood) on vaikimisi alati üks kuu enne käesolevat kuud, mida saab muuta nupust <**Eelmine periood**> või <**Järgmine periood**>|
|Aruandekuu (-periood) -1|Toote keskmine tegelik omahind aruandekuust (-perioodist) 1 kuu (periood) varasemas kuus|
|Aruandekuu (-periood) -2|Toote keskmine tegelik omahind aruandekuust (-perioodist) 2 kuud (perioodi) varasemas kuus|
|Aruandekuu (-periood) -3 (järgnevad veerud vastavalt sellele, mitu perioodi on aruande valikus määratud).|Toote keskmine tegelik omahind aruandekuust (-perioodist) 3 kuud (perioodi) varasemas kuus|
|Võrdlus eelmise perioodiga (%)|Aruandekuu toote keskmise tegeliku omahinna võrdlus aruandekuule (-perioodile) eelnenud kuu (-perioodi) tegeliku keskmise omahinnaga (protsentides)|
|Simuleeritud materjali omahind|Toote komponentideks olevate materjalide simuleeritud omahinna järgi arvutatud toote materjalikulu lähtuvalt toote retseptis (BOM-is)määratud kogustest.|
|Simuleeritud võimsus kokku|Toote komponentideks olevate kulude (v.a. liiki <**Kaup**> komponendid) simuleeritud omahinna järgi arvutatud toote kulud kokku lähtuvalt toote retseptis (BOM-is)määratud kogustest.|
|Simuleeritud omahind kokku|Toote retseptis (BOM-is) määratud kaupade ja muude kulude koguste järgi arvutatud toote omahind simuleeritud komponentide ühikuhindade järgi.|
|Võrdlus simuleeritud omahinnaga (%)|Tooteühiku aruandekuu tegeliku omahinna ja simuleeritud omahinna võrdlus protsentides|
|Tegelik müügihind|Aruandes valitud aruandeperioodis müüdud toote keskmine ühiku müügihind|
|Tegelik brutokasum|Tegelik müügihind - aruandeperioodi tegelik omahind|
|Tegelik müügimarginaal|Tegelik brutokasum / Tegelik müügihind x 100% (protsentides)|
|Brutokasum simuleeritud OH järgi|Tegelik müügihind - simuleeritud omahind|
|Müügimarginaal simuleeritud OH järgi|Brutokasum simuleeritud OH järgi / Tegelik müügihind x 100% (protsentides)|
|Simuleeritud müügihind|Tooteühiku simuleeritud müügihind|
|Simuleeritud müügihinna %|Erinevus tegelikust müügihinnast (protsentides)|
|Simuleeritud brutokasum (tegeliku OH järgi)|Simuleeritud müügihind - Tegelik omahind aruandeperioodis|
|Simuleeritud müügimarginaal (tegeliku OH järgi)<br />|Simuleeritud brutokasum (tegeliku OH järgi) / Simuleeritud müügihind x 100% (protsentides)|
|Simuleeritud müügi brutokasum (simuleeritud OH järgi)|Simuleeritud müügihind - Simuleeritud omahind|
|Simuleeritud müügimarginaal (simuleeritud OH järgi)|Simuleeritud müügi brutokasum (simuleeritud OH järgi) / simuleeritud müügihind x 100% (protsentides)|




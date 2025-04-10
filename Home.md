## **Wiki struktuur, mida tuleb täita:**

### **Iteratiivne mudel**

- **Definitsioon oma sõnadega**
    
    Iteratiivne lähenemine tähendab, et projekt arendatakse läbi korduvate tsüklite või iteratsioonide. Igas iteratsioonis täiendatakse ja parendatakse eelnevalt arendatud funktsionaalsust vastavalt tagasisidele, eesmärgiga jõuda lõpuks täiusliku toote või lahenduseni.

- **Peamised omadused**
    
    1. **Tsükliline arendusprotsess** – Iga iteratsioon on omamoodi mini-projekt, kus eesmärgiks on toote osaline valmimine.
    2. **Tagasiside põhjal täiustamine** – Kogutakse tagasisidet lõppkasutajatelt, et täiustada järgmises iteratsioonis arendatavat toodet.
    3. **Prototüüpide loomine ja täiendamine** – Esimeses iteratsioonis luuakse lihtne prototüüp, mis hiljem täiendatakse ja täiustatakse.
    4. **Paindlikkus ja kohandamine** – Iga iteratsioon pakub võimaluse muuta toote nõudeid vastavalt projekti arengule ja tagasisidele.
    
- **Iteratsiooni näide**
    
    Näiteks, tarkvara arendamine, kus esimeses iteratsioonis luuakse põhifunktsioonid, nagu kasutaja registreerimine ja sisselogimine. Teises iteratsioonis lisatakse uusi funktsioone, nagu parooli taastamise võimalus ja profiilide haldamine.

- **Lisa skeem või joonis**
    
    ![Iteratiivne tsükkel](https://upload.wikimedia.org/wikipedia/commons/thumb/0/03/Iterative_Process.svg/600px-Iterative_Process.svg.png)
    
- **Eelised**
    
    1. **Kohene tagasiside** – Arendajad saavad kiiresti aru, mis töötab ja mis mitte.
    2. **Paindlikkus muudatusteks** – Projekt võimaldab muudatusi igasuguses arendusetapis.
    3. **Võime toota osalist tarkvara varem** – Iga iteratsioon annab mingil määral valmis toote.

- **Puudused**
    
    1. **Aja- ja ressursikulu** – Iga tsükkel võib nõuda rohkem aega ja ressursse, et toode oleks valmis.
    2. **Kõrge risk täiustuste mittekooskõlalisuses** – Üks iteratsioon võib halvasti mõjuda teistele, kui arendus ei ole hästi koordineeritud.

### 2. **Inkrementaalne mudel**

- **Definitsioon oma sõnadega**
    
    Inkrementaalne mudel keskendub tarkvara arendamisele järkjärguliselt, kus iga järgmine etapp lisab süsteemile uusi funktsioone või omadusi. Erinevalt iteratiivsest mudelist on inkrementaalne areng rohkem suunatud suurenevale funktsionaalsusele.

- **Peamised etapid**
    
    1. **Nõuded** – Määratakse ära süsteemi esialgsed nõuded.
    2. **Disain** – Luuakse süsteemi arhitektuur ja planeeritakse, kuidas iga inkrement (lisafunktsioon) välja arendatakse.
    3. **Arendus** – Arendatakse iga inkrement eraldi.
    4. **Testimine** – Iga inkrement testitakse iseseisvalt enne järgmise lisamist.
    5. **Integreerimine** – Kõik eelnevate inkrementide funktsionaalsus integreeritakse lõpptoote osaks.

- **Inkrementide näide**
    
    Näiteks, veebirakenduse arendamine: alguses luuakse minimaalne veebileht, mis võimaldab ainult toote vaatamist. Järgmistes inkrementides lisatakse ostukorvi funktsioon, kasutaja registreerimine, ja lõpuks maksemeetodite integreerimine.

- **Lisa skeem või joonis**
    
    ![Inkrementaalne arendus](https://upload.wikimedia.org/wikipedia/commons/thumb/2/25/Incremental_model.svg/600px-Incremental_model.svg.png)
    
- **Eelised**
    
    1. **Lihtne hallata** – Kuna iga inkrement on väike, on seda lihtne arendada ja hallata.
    2. **Funktsionaalsus täiendatakse pidevalt** – Iga inkrement täiendub järjest rohkemate omadustega.
    3. **Kasutajate tagasiside kiire kogumine** – Esimene inkrement võib kohe kasutusele võtta, et tagasisidet saada.
    4. **Madalam risk, kuna toode on juba osaliselt valmis**.

- **Puudused**
    
    1. **Pikem kogumiskogemus** – Toote täielik valmisolek võtab kauem aega.
    2. **Integreerimise keerukus** – Erinevad inkrementid võivad omavahel konfliktidesse sattuda, kui neid ei integreerita õigesti.

### 3. **Võrdlus: Iteratiivne vs Inkrementaalne**

- **Tabel või nimekiri võrdluseks**
    
| **Kriteerium**                  | **Iteratiivne mudel**                               | **Inkrementaalne mudel**                           |
|----------------------------------|-----------------------------------------------------|----------------------------------------------------|
| **Lähenemine**                  | Tsükliline (korratakse iga iteratsiooni)           | Kasvav (uued funktsioonid lisatakse samm-sammult)  |
| **Tagasiside sagedus**          | Kiire ja pidev igas tsüklis                        | Pärast iga inkrementi                              |
| **Sobivus projekti tüübile**     | Sobib projektidele, mis vajavad paindlikkust       | Sobib projektidele, kus on vaja funktsionaalsust järjest juurde lisada |
| **Riskide juhtimine**           | Võimalik kiire kohandamine, kuid võib tekkida ka riskide kuhjumine | Madalam risk iga inkrementi puhul, kuid terviku integreerimine võib olla keeruline |
| **Funktsionaalsuse valmimise järjekord** | Funktsionaalsus valmib iteratsioonide jooksul | Funktsionaalsus valmib iga inkrementi käigus |


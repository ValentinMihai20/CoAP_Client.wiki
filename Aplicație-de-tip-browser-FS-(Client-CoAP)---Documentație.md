# **_CoAP_**

## _Introducere_

**Constrained Application Protocol(CoAP)** este un protocol de transfer pentru utilizare cu noduri și rețele constrânse(rețele cu consum redus de energie dar cu pierderi) în IoT(Internet of Things). Protocolul este conceput pentru aplicații de tipul mașină la mașină(M2M).

Precum HTTP, CoAP este bazat pe modelul REST(Representational state transfer), și este conceput pentru a putea interfața cu ușurință cu HTTP pentru integrarea Web și pentru a putea integra orice format de dată folosit de către utilizator(XML, JSON).
CoAP a fost creat pentru a cheltui un număr mic de resurse, folosind UDP(User Datagram Protocol) pe IP.

Interacțiunile M2M sunt în general într-o implementare CoAP atât pentru client cât și pentru server. O cerere CoAP este trimisă de client pentru a cere o acțiune pe o resursă de pe server, iar apoi serverul trimite un răspuns cu un cod de răspuns.

Cu CoAP, un nod client poate comanda un alt nod trimițând un pachet CoAP. Serverul CoAP îl va interpreta, va extrage partea utilă și va decide ce să facă în funcție de logica sa. Nu este neapărat ca serverul să confirme cererea.


![](https://www.pickdata.net/sites/default/files/coap_diagrama_example.png)


## _Caracteristici_
* Schimb asincron de mesaje
* Foarte simplu pentru analize sintactice
* Protocol web utilizat în M2M cu cerințe restricționate
* Overhead scăzut și parsare simpla
* Capabilități proxy și cache


## _Formatul mesajului_

Cel mai mic mesaj CoAP are o lungime de 4 bytes, fără Token, Options și Payload. CoAP folosește 2 tipuri de mesaje, cereri și răspunsuri, folosind un format binar simplu numit base header.
CoAP este implicit legat la UDP si optional la DTLS(Data Transport Layer Security), oferind un nivel de securitate ridicat la nivelul comunicațiilor.


![](https://scontent-otp1-1.xx.fbcdn.net/v/t1.15752-9/271532142_255081850065775_8118894607025238375_n.png?_nc_cat=103&ccb=1-5&_nc_sid=ae9488&_nc_eui2=AeF_ng8tLJ1mqN1wBc3_6zM3JsdKgXjW5pMmx0qBeNbmk038mgW1kBAB9v6AbVVE9xAN3jWPElbq3_2z5JiMUhKo&_nc_ohc=uHmshzNW2tYAX_5-Hcy&_nc_ht=scontent-otp1-1.xx&oh=03_AVIHwitGnpHaBqz85BooJBAWhe6CDNPVPn844AgsQSmmrA&oe=6207156D)


* **VER** = Versiunea _(2 biți)_ - indică versiunea CoAP;
* **Type** _(2 biți)_ - descrie tipul de mesaj al datagramei în contextul cele două tipuri de mesaje: 

_Cerere_:

0 : Confirmabil – se așteaptă un mesaj de confirmare corespunzător;

1 : Non-Confirmabil – nu așteaptă mesaj de confirmare;

_Răspuns_:

2 : Confirmare – un  răspuns care confirmă un mesaj confirmabil;

3 : Resetare - indică faptul că s-a primit un mesaj, dar care nu a putut fi procesat;

* **Token Length** = Lungime Token _(4 biți)_ – lungimea câmpului Token, ce poate avea între 0 și 8 octeți;
* **Request/Response Code** = Cod Cerere/Raspuns  _(8 biți)_ - cei mai semnificativi 3 biți formează un număr cunoscut sub numele de clasă, iar cei mai puțin semnificativi 5 biți comunică mai multe detalii despre Cerere sau Răspuns 
* **Message ID** = ID de Mesaj _(16 biți)_ – este folosit pentru a detecta mesajele duplicate și pentru a potrivi mesajele de tip Confirmare/Resetare cu mesajele de tip Confirmabil/Non-Confirmabil;

_Mesajele de răspuns vor avea același ID de mesaj cu cererea._

* **Token** – este un câmp opțional a cărui lungime este indicată de câmpul Token Length și ale cărui valori sunt generate de client; 
* **Options** - este un alt câmp opțional;
* **Payload** - reprezită mesajul transmis. 





# **_UDP_**

UDP este un protocol de comunicație pentru calculatoare ce aparține nivelului **4-Transport** al modelului OSI.

_Modelul OSI_ este un standard (framework) care definește modul de comunicare al echipamentelor dintr-o rețea. El este impărțit în 7 nivele, independent unul față de celălalt:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8d/OSI_Model_v1.svg/langro-660px-OSI_Model_v1.svg.png)


Nivelul 4 este despre protocolul TCP & UDP. Aceste protocoale aduc porturile care ne ajuta prin conectarea aplicațiilor de retea (HTTP, DNS, DHCP, etc.).

![](https://sergeyzhuk.me/assets/images/posts/reactphp/tcpvsudp.jpg)

**TCP**(Transmission Control Protocol) asigura controlul transmisiunilor. 


**UDP** (User Datagram Protocol) este fix opusul TCP-ului : nu retransmite pachete, nu are un mod de stabilire a conexiunilor, etc.  Împreună cu Internet Protocol (IP), acesta face posibilă livrarea mesajelor într-o rețea. Este similar cu sistemul poștal, în sensul că pachetele de informații (corespondența) sunt trimise în general fără confirmare de primire, în speranța că ele vor ajunge, fără a exista o legătură efectivă între expeditor și destinatar. 

Practic, UDP este un protocol ce nu oferă siguranța sosirii datelor la destinație (nu dispune de mecanisme de confirmare); totodată nu dispune nici de mecanisme de verificare a ordinii de sosire a datagramelor sau a datagramelor duplicate. 

UDP dispune, totuși, în formatul datagramelor, de sume de control pentru verificarea integrității datelor sau de informații privind numărul portului pentru adresarea diferitelor funcții la sursa/destinație confirmare); totodată nu dispune nici de mecanisme de verificare a ordinii de sosire a datagramelor sau a datagramelor duplicate. 

Caracteristicile de baza ale UDP îl fac util pentru diferite aplicații:
* orientat către tranzacții - util în aplicații simple de tip întrebare-răspuns cum ar fi DNS(_Domain Name System_);
* este simplu foarte util în aplicații de configurări, precum DHCP (_Dynamic Host Configuration Protocol_) sau TFTP (Trivial FTP- _File Transfer Protocol_);
* lipsa întârzierilor de retransmisie îl pretează pentru aplicații în timp real ca VoIP, jocuri online;
* lucrează excelent în medii de comunicații unidirecționale precum furnizarea de informații broadcast, în servicii de descoperire (discovery services), sau în partajarea de informații către alte noduri (RIP-_Routing Information Protocol_).

Antetul UDP este alcătuit din 4 câmpuri fiecare având lungimea de 2 octeți (64 octeți):

![](http://ctptc-airinei.ro/catinfo/iacSimo/assets/images/Fig_2-3.jpg)

* _Portul sursă_ – numărul de port al celui care face apelul;
* _Portul destinație_ – numărul portului apelat;
* _Lungime_ – lungimea antetului și a datelor UDP;
* _Suma de verificare_ – suma câmpurilor de antet şi date, calculată pentru verificare;
* _Date_ – datele protocolului nivelului superior.



# _Implementare_

Limbajul de programare pe care îl vom utiliza este _Python 3_ (PyCharm). 

Pentru accesul la stiva de comunicație vom folosi modulul _socket_.

Pentru demonstrarea tuturor modurilor de funcționare, aplicația noastră va dispune de o interfață grafică realizata în _Tkinter_.

![](https://scontent-otp1-1.xx.fbcdn.net/v/t1.15752-9/271540583_1355621598212669_8236730023621581712_n.png?_nc_cat=111&ccb=1-5&_nc_sid=ae9488&_nc_eui2=AeGstqExoMv3GM5hpVDLjSplpYuDJygCE9Wli4MnKAIT1Qe7CxmiqLtDDlbOw3GYwRP2ld_6V1yrGVVffFV900rn&_nc_ohc=uiJYfj_o-bkAX-GgcNX&_nc_ht=scontent-otp1-1.xx&oh=03_AVIg6O8KP68xSziGt-E-X-2h22lH3dufIjUnktr7d7tIzA&oe=6205EA26)

Aplicația va suporta mecanismul de comunicare atât cu, cât și fără confirmare.

Medotele proiectului au implementate un număr de coduri prestabilite:
* codul **0.00** – _EMPTY_ – mesaj gol;
* codul **0.01** - _GET_;
* codul **0.02** - _POST_;
* codul **0.08** – _RENAME_ – metoda propusă de noi.

Aplicația va suporta următoarele operații:

* **ls** - listează fișierele din directorul curent;
* **cwd** - returnează un șir care reprezintă directorul de lucru curent;
* **newDir** - creează un director **nou**;
* **newFile** - creează un fișier **nou**;
* **chdir** - schimbă locația lucrului cu fișierele;
* **move** - mută fișiere sau directoare. 
* **delete ** - șterge un fișier sau director **existent**;
* **rename ** - redenumește un fișier sau director **existent**;

![](https://scontent-otp1-1.xx.fbcdn.net/v/t1.15752-9/271487056_621136255831027_1117751547827720649_n.png?_nc_cat=109&ccb=1-5&_nc_sid=ae9488&_nc_eui2=AeGMS-eHInbPh0Q_gBAC-zpmhvEpqU8BNlyG8SmpTwE2XGjjv4CkKWaSmgIEXjx_QbhCknbHcww-tIWYARntaeTt&_nc_ohc=8IMaa2DDBm8AX_Tq-ch&_nc_ht=scontent-otp1-1.xx&oh=03_AVJN4w8kqNvLMuVrLVhtkd16unLOGlKpNV6J1obXqJnodg&oe=6206A34F)

Formatul mesajelor pentru cererile care vor ajunge la server va fi _JSON_ (JavaScript Object Notation = un format de reprezentare și interschimb de date între aplicații informatice). 

## _JSON_
JSON este un format text care este complet independent de limbaj dar folosește convenții care le sunt familiare programatorilor familiei de limbaje C, care include C, C++, C#, Java, JavaScript, Perl, Python, și multe altele. 
JSON folosește puține date în general, deci reducem costul și creștem viteza de analiză. Structura JSON este simplă și ușor de citit. Avem o mapare a timpului mai ușoară către obiecte de domeniu, indiferent cu ce limbaj de programare lucrăm. Aceste proprietăți fac din JSON un limbaj ideal pentru interschimbarea datelor.

JSON este construit pe două structuri:

* colecție de perechi nume/valoare. În diverse limbaje aceasta este realizată ca un _obiect_, o înregistrare, o structură, un dicționar, o tabelă hash, o listă de chei sau un tablou asociativ.

* listă ordonată de valori. În cele mai multe limbaje, aceasta este realizată ca un _tablou_, un vector, o listă sau un șir.

În JSON, acestea iau una dintre următoarele forme:

* Un **obiect** este o mulțime neordonată de perechi nume/valoare. Un obiect începe cu **{** _acoladă deschisă_ și se termină cu **}** _acoladă închisă_. Fiecare nume este urmat de **:** _două puncte_ și perechile nume/valoare sunt separate de **,** _virgulă_.

* Un **tablou** este o colecție ordonată de valori. Un tablou începe cu **[** _paranteză dreaptă deschisă_ și se termină cu **]** _paranteză dreaptă închisă_. Valorile sunt separate cu **,** _virgulă_.

* O **valoare** poate fi un _șir_ în ghilimele, sau un _număr_, sau true sau false sau null, sau un _obiect_ sau un _tablou_. Aceste structuri pot fi imbricate.

* Un **șir** este o secvență de zero sau mai multe caractere Unicode, plasate între _ghilimele_, și folosind secvențe escape cu backslash . Un caracter este reprezentat ca un șir cu un singur caracter. Un șir seamănă foarte mult cu un șir din C sau Java.

* Un **număr** seamănă foarte mult cu un număr din C sau Java, cu excepția faptului că formatele octal și hexazecimal nu sunt folosite.

Vom folosi JSON pentru mesaje. Cu ajutorul acestui format, se vor trimite cereri către server prin câmpul de _date_ din JSON, iar acesta le va prelua și le va prelucra, urmând ca mai apoi să ne trimită și el un răspuns într-o manieră similară. 

Cheile pe care le includem în JSON sunt:
* _command_: comanda propriu-zisă

* _parameters_: parametrii comenzii






# **_Bibliografie_**

https://en.wikipedia.org/wiki/Constrained_Application_Protocol

https://coap.technology

https://www.pickdata.net/news/mqtt-vs-coap-best-iot-protocol

https://ramonnastase.ro/blog/ce-este-modelul-osi-cu-7-nivele/

https://ro.wikipedia.org/wiki/User_Datagram_Protocol

https://ramonnastase.ro/blog/ce-este-udp/

http://ctptc-airinei.ro/catinfo/iacSimo/html/udp.html

https://www.iana.org/assignments/core-parameters/core-parameters.xhtml

https://www.json.org/json-en.html

https://www.lordlikely.com/cat-dezvoltare/19-instrumente-json-pentru-analizarea-formatarea/



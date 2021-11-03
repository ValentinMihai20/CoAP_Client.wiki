# CoAP

Constrained Application Protocol(CoAP) este un protocol de transfer pentru utilizare cu noduri și rețele constrânse(rețele cu consum redus de energie dar cu pierderi) în IoT(Internet of Things). Protocolul este conceput pentru aplicații de tipul mașină la mașină(M2M).

Precum HTTP, CoAP este bazat pe modelul REST(Representational state transfer), și este conceput pentru a putea interfața cu ușurință cu HTTP pentru integrarea Web și pentru a putea integra orice format de dată folosit de către utilizator(XML, JSON).
CoAP a fost creat pentru a cheltui un număr mic de resurse, folosind UDP(User Datagram Protocol) pe IP.

Interacțiunile M2M sunt în general într-o implementare CoAP atât pentru client cât și pentru server. O cerere CoAP este trimisă de client pentru a cere o acțiune pe o resursă pe un server, iar apoi serverul trimite un răspuns cu un cod de răspuns.

Cu CoAP, un nod client poate comanda un alt nod trimițând un pachet CoAP. Serverul CoAP îl va interpreta, va extrage partea utilă și va decide ce să facă în funcție de logica sa. Nu este neapărat ca serverul să confirme cererea.

![](https://www.pickdata.net/sites/default/files/coap_diagrama_example.png)



# UDP

UDP este un protocol de comunicație pentru calculatoare ce aparține nivelului **4-Transport** al modelului OSI.

_Modelul OSI_ este un standard (framework) care definește modul de comunicare al echipamentelor dintr-o rețea. El este impărțit în 7 nivele, independent unul față de celălalt:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8d/OSI_Model_v1.svg/langro-660px-OSI_Model_v1.svg.png)


Nivelul 4 este despre protocolul TCP & UDP. Aceste protocoale aduc porturile care ne ajuta prin conectarea aplicațiilor de retea (HTTP, DNS, DHCP, etc.).

![](https://sergeyzhuk.me/assets/images/posts/reactphp/tcpvsudp.jpg)

**TCP**(Transmission Control Protocol) asigura controlul transmisiunilor. 


**UDP** (User Datagram Protocol) este fix opusul TCP-ului : nu retransmite pachete, nu are un mod de stabilire a conexiunilor, etc.  Împreună cu Internet Protocol (IP), acesta face posibilă livrarea mesajelor într-o rețea. Este similar cu sistemul poștal, în sensul că pachetele de informații (corespondența) sunt trimise în general fără confirmare de primire, în speranța că ele vor ajunge, fără a exista o legătură efectivă între expeditor și destinatar. 

Practic, UDP este un protocol ce nu oferă siguranța sosirii datelor la destinație (nu dispune de mecanisme de confirmare); totodată nu dispune nici de mecanisme de verificare a ordinii de sosire a datagramelor sau a datagramelor duplicate. 




# Bibliografie

https://en.wikipedia.org/wiki/Constrained_Application_Protocol

https://coap.technology

https://www.pickdata.net/news/mqtt-vs-coap-best-iot-protocol

https://ramonnastase.ro/blog/ce-este-modelul-osi-cu-7-nivele/

https://ro.wikipedia.org/wiki/User_Datagram_Protocol

https://ramonnastase.ro/blog/ce-este-udp/

# Examination 1 - Design systemrapport - Webbapplikation
## Övergripande arkitektur webbapplikation
![](https://lh3.googleusercontent.com/jfLztD0ivIuI8AT19Iyh-BeiinB6a4c7ZeBfGj8QmSHJYgJZ63_UmrjHMPaA7ouBMFmja6q78t5MmCQ-_ZCZqNbKFZ5IjlHTLxsHEjcseGGxdq_ca0_f-l0cNSClPgQfthzDsmrSunVDreqFg-tEZkKS0pU3plrvPtxfOSuRJ43WgZHOhiZcomi3ErQahY0nByo_oQAQFoj2lXOoWWxwffBZqXcugFTActyu25sok39vnfwH-8U3isdqgTPUqGNGoLHrka5xNAMNvq_d7iqdu0yHU3SodcdKzUYEnaur8TUpH5zRlMsf7X12eqJQAAcZLdtXl6Szk6wAeAHTyGWplWI-A0p9XBHjhEiuN6aRboGHe8TpELXbRA2_oZb4kahJRvG8bTbec-8UVueu1ZZcO6iXeSYe7DMPNlJo_IoskgUc95E_3S9ENP5DoHldxhmzV8bwE2wVBSpq9tWiWuY8fGNullI2zHc_AbY0B4q48ltmwQkbrF87avJUPgGoDbIJdhG_G7R3HOJYZkOmxeiHOPjxKpuquGGpY04W8PwPws_Bv88r5gSu4w9aiFNkyVOLmDgfnlIRHg=w1920-h950)
## Kommunikation
### Github server till Webbserver(Node.js)
Github skickar en Webhook i form av en HTTP(S) Post till Nginx servern som är en reverse proxy som skickar den vidare till webbservern. Denna tolkar sedan datan och skickar ut datan med hjälp av webb-socket servern till användar-interfacet för rendering. Nginx hanterar trafik till webbservern, säkerhet och har hand om statiska filer. När rendering av statisk data i form av organisationer från github ska hämtas används Githubs Webb API och detta sker med en vanlig GET förfrågan. För att sätta en webhook adress görs en HTTP(S) POST mot Githubs Webb API med önskade detaljer.
### Webbserver till Användar-Interface(User Interface)
Kommunikationen är HTTP(S) GET och POST där User Interfacet(UI:et) gör en HTTP(S) GET och får tillbaka en vy från webbservern. Skickas ett formulär görs detta genom en POST och servern tolkar datan och svarar med en vy tillbaks som är baseras på innehållet i POST anropet. När realtids händelser sker, används websocket protokollet i form av Socket.io mellan webbserver och UI. 

### Användar-Interface(User Interface) till Githubs logintjänst(Oauth)
User Interfacet(UI) gör en HTTP(S) GET mot Githubs logintjänst Oauth och skickar användaren till Githubs loginsidan där användaren får skapa konto eller logga in med befintligt konto,  sedan får användaren bestämma vilka rättigheter Oauth ska ha. När användaren accepterat rättigheterna skickas användaren tillbaka till en förutbestämd returadress(Callback) på webbservern med en Oauth-token till Githubs Webb API. 

### Webbserver(Node.js) till Slack
När användaren via webbklienten(UI:et) trycker på notifikations knappen skickar Node.js först en inbjudan till ett givet team till användarens e-mail via Slack. När användaren godkänt och gått med i teamet och när ett realtids event händer skickas en HTTP(S) POST(webhook) till Slack via webbservern och slack användaren får ett privat meddelande med den data om eventen som har hänt. 

### Webbserver(Node.js) till MongoDB
Node.js kommunicerar med Object Document Mapper(ODM) verktyget Mongoose till MongoDB över mongoDB:s egna protokoll mongodb://. I databasen sparas användarinställningar som UI:et sedan kan rendera ut beroende på vem som är inloggad.

## Detaljerad bild på serversidan
![](https://lh3.googleusercontent.com/6jjns3bLZBDYvIBTepDgaUs1Pr7JDFe4DRmpy0-c-WW3sUGozTimmWK6euBV2iKBqAz_Sm18hd2wQMpQDdNvEJ61AHhe-1DnNBg52w305ICRbShaYtBzPg8yNVG9KX5snVOixGVOcPza6cu1CC_RPgHCMrsj-RoGlQrPDfU2-iBWnmMyJV2377ITxkcqk08clIdpIRaVYJEEq9mO3e3NkwVJqSyAeD7whB9beRTGu6KgdefKOUx6Xdtayoe5Ui4qZaOwGqpIbX5rkWGqx4DppqoF4tir3-k2mG7pf17bsRUdy1SDEZ9Cx9VlPTXiIjvvZ51VhL3ytgnKNekOMq8rTeDpV7WAmRDwv3fIlNcrF3jfc_Mxskt8I-tf8Motzs2fgiApVtUgYkRlya1ShJfzKqEiXRljW3jFKoF6vE8bp0wA-cxnumVQoh7PYtVGp3HQUxqsdoHWo7trXcf1RVg9Di_BzW-IPrB61-tOcgva0Gj0AUn0DQ0CwM3QVEeZjAKH3FRPOOh96ThVZPFvOi431p9ncmf2i1KO5p-UbjHFLqoYes8kV_XQ8FFtfRC9GT_cmSNjRiSn=w1920-h950)
## Kommunikation
### Github server till reverse proxy server(Nginx)
Github servern skickar realtids-event som användaren har valt att prenumerera på i form av webhooks till en reverse proxy server(Nginx), som i sin tur skickar datan vidare till webbservern. Webbservern skickar sedan vidare webhooks-datan till socket servern. Webbservern(Node.js) hämtar ut data från Githubs webb API i form av en GET förfrågan. Githubs Webb API data skickas först till Nginx som sedan skickar den vidare till Node.js.
### Reverse proxy server(Nginx) till webbserver(Node.js)
All trafik går igenom Nginx eftersom den hanterar HTTPS säkerhet och tar hand om statiska filer på ett bättre sätt än Node.js. Datan går från Nginx till webbservern där webbservern tolkar om datan är i realtid eller är vanlig data. Är datan i realtid skickas den ut till socket servern annars tar webbservern själv hand om den. 

### Webbserver(Node.js) till socket-server(Socket.io)
All realtidsdata skickas mellan Node.js och socket-servern(Socket.io). 

### Webbservern(Node.js) till och från databasen(MongoDB)
Node.js sparar användarinställningar och eventuellt användarprofiler i MongoDB som sedan renderas ut i klienten för den inloggade användaren. Användaren kan sedan välja att ändra inställningar och sedan spara dem i databasen med hjälp av webbservern. Kommunikation mellan Node.js och MongoDB hanterar ODM verktyget Mongoose. 
## Detaljerad bild klientsida
![](https://lh3.googleusercontent.com/myiwuXf-4-5isJicltdwa5QEY3ODVCgdK1N038HXV4ooDvs_B8bPTq_QdJnbTMwDcsnOWaoTCxt2k8OY_7G9JVfIDAoc4bHUGqHeXi4YQMgUHVfYisfdrzTU5BXllmEcR6EwDajupywZzUtFequJEOTWsEAIcGkOixdC6uHAR3ZZlygsnQWg7BebmoK3QfM91PgzP0qLTcrkirg2CbgPwVH3xdEklo-ylF3JpeJlGUnWFywvk8vQTk9forVJH7kZPSu6qKVem7W8o8eqaLgoZX48k1fW3UBghSBeMYG0KqMtb9LX5EHPrEZd6mi9EYdsrWoP5rYLt4F1Vdyj5gNDtE-muYc0sSsmmI2O85PddhMIV-QTfkJa91OO8dKInGNMaCrLFFJLZ5EFeqYjKhIBrhVuDv8jBL1_Ws6eO7MgZvqs8Ox35WAAz0coxZgWxhBMju8SKVQ_wcuLPgEAqqtr1p5Ac2aN_l_oRr7Hj93RPHqt-kxqJuwBGyNw4meJreS3fOvpwseKNqgqQsLkAn-Ms6PtT8KPKABjVz_GeAPtuU7lLzUuVarqpu2Xx4C0sAeV3UGiAECe=w1920-h950)
## Kommunikation
### Webbserver(Node.js) till Användar-Interface(User Interface)
User interfacet(UI) kommunicerar med webbservern genom HTTP(S) för att göra olika typer av renderingar. Från webbservern genom socket-servern kommer realtidsdata till webb-socket kanalen på klienten, genom Web Socket Secure(WSS) protokollet och handskakningen sker över HTTPS protokollet. UI:et består av HTML, CSS(Materialize ramverk), Javascript, Webb-socket(Socket.io)

Webb-socketen på klienten kommer att kommunicera med webb-socketen på serversidan för att rendera ut realtids-event, webb-socketen är uppbyggd av javascript kod. CSS kommer att användas i form av CSS ramverket Materialize Css för att styla upp UI:et.   
## Val och alternativa val av komponenter
### Webbserver - Node.js(Javascript)
Jag valde Node.js som webbserver språk för att jag har har arbetat med det innan inom denna typ av arkitektur och har det mest färskt i minne just nu. Jag känner även att jag har tryggheten inom detta språk just nu då jag har arbetat med det relativt mycket och vet hur man ska angripa de flesta problemen i denna arkitektur.

Som alternativ hade jag PHP dock är jag osäker på hur man implementerar webb-socket kommunikationen, sätter upp Oauth mot Github osv. därför blir detta alternativ bortvalt. För att ha ASP.NET som alternativ hade jag behövt mer erfarenhet och en smidigare serverlösning. Hade behövt ha mer kunnande för Java om det skulle ha kunnat bli ett alternativ.

### Webbserver ramverk - Express
Jag har valt Express som webbserver ramverk för att jag har arbetat med det mycket innan och känner mig trygg med det. Det är ett av de största ramverken till Node.js och det finns mycket guider och hjälp om man kör på fast på något problem, vilket också är en stor faktor till mitt val. Ramverket är dessutom lätt att använda och har ett bra stöd för att sätta upp en bra struktur när man kodar, dvs. lätt att sätta upp en typ av Model-View-Controller(MVC) arkitektur för applikationen.

Jag hade Hapi som en alternativ lösning, detta är bra att använda om man har en stor applikation att utveckla och om man är många som utvecklar mot samma applikation. I detta projektet är applikationen relativt liten och då är inte detta alternativet ett måste. Dessutom tar det tid att lära sig ett nytt ramverk och jag känner att övergången från Express till Hapi blir för tidskrävande i nuläget, därmed väljs Hapi bort.
### Socket server - Socket.io
Valet föll på Socket.io för det är det enda jag har arbetat med tidigare och dessutom har Socket.io stöd för kommunikation mellan Webbserver och UI. Att Socket.io har stöd för kommunikation mellan webbserver och UI påverkar mycket eftersom jag kommer att använda den kommunikationen i denna arkitektur.

Har ingen alternativ lösningen i nuläget, men om jag hade haft tiden tiden att sätta mig in i Pusher hade det varit intressant att använda det. 

### Reverse proxy server - Nginx
Jag valde Nginx som reverse proxy server för att jag känner mig hemma med det verktyget eftersom jag jobbat med det tidigare. Andra fördelar varför jag valde att använda Nginx är att den sköter HTTPS säkerheten samt att den tar han om de statiska filerna istället för Node.js, detta förbättrar prestandan för Node.js.

Jag har egentligen ingen alternativ lösning då jag har en färdig konfiguration i Nginx på en webbserver, men det hade varit intressant att kolla på exempelvis Apache HTTP Server och se hur man sätter upp en sådan. Det finns dock inte den tiden i det här projektet känner jag. 
### Inloggning - Github Oauth
Varför jag valde Githubs Oauth är för att den inloggade användaren kommer att hämta data ifrån Githubs Webb API och då finns det redan inbyggt att den inloggade användaren kan bestämma Webb API:ets rättigheter när den loggar in. Detta ger fördelen att den inloggade användaren kan synka sina egna organisationer automatiskt från Webb API:et när denna har loggat in. Detta är svårt att göra med en inloggning från en annan tjänst.

Alternativa valen jag hade var Twitter eller Facebook, men eftersom man måste kommunicera med Githubs Webb API blir detta ingen bra lösning, de hade funkat bra om det bara hade behövts en inloggning. 
### Databas - MongoDB(Dokumentdatabas)
Jag valde MongoDB för att jag har arbetat med det nyligen och tycker dessutom det är enkelt att arbeta med jämfört med en relationsdatabas där allt är så strikt kopplat mellan olika data. Det är dessutom lättare att skriva kod för att utföra olika saker i MongoDB, i relationsdatabaser måste man oftast skriva mer komplicerade kommandon för att göra samma sak. Webbservern använder ODM verktyget Mongoose för att kommunicera med MongoDB och jag tycker koden för att göra detta är mer lättförståelig än relationsdatabasernas SQL kod.

De alternativa valen jag hade var extern databastjänst(Firebase) eller en relationsdatabas inom SQL, jag valde dessa som alternativ för att jag är osäker på hur man kopplar ihop flera olika tabeller i Firebase och hur bra säkerheten är. Dessutom äger man inte datan i Firebase och det känns mindre bra när man hanterar andra användare och dess data. Varför jag valde relationsdatabaserna som ett alternativ är för att deras syntax och kod är krångligare att förstå och skriva än Mongoose. Dessutom gillar jag inte att datan är så strikt kopplade till varandra i SQL databaser för om man exempelvis ska radera en post kan den vara kopplad i en annan tabell och då måste den raderas där först innan den kan bli borttagen i den första tabellen.

### Notifikationer 3:e part - Slack
Valet föll Slack för notifikationer för att jag aldrig har implementerat detta och känner mig lite nyfiken på hur detta fungerar i verkligheten, Slack är relativt nytt och på frammarsch därför känns det intressant. Jag tror stödet för att implementera denna funktionalitet är relativt stor. Varför jag inte valde E-post eller Service Worker är för att jag känner att E-post är lite föråldrat och mail kan lätt tolkas som spam, sedan tror jag det kommer att ta längre tid att implementera en Service Worker och jag kommer troligen att ha ont om tid i detta projekt. 

Alternativa valen är i första hand E-post alternativt Service Worker om jag inte löser notifikationerna med Slack av någon anledning. Varför jag valde dessa som alternativ är för att de troligtvis ändån är relativt snabb implementerade. 

### Användar-Interface(User Interface) - Webbklient
Jag har valt en webbklient för att det är det jag är van vid att använda när jag utvecklar och det finns dessutom fullt stöd för webbklienter när man jobbar mot webben. Jag har dessutom knappt ingen erfarenhet av andra typer av klienter därför blir mitt val ganska självklart. Jag har inte heller tiden att utforska andra typer av klienter i detta projekt, därför blir valet en webbklient. Webbklienten kommer att bestå av HTML, CSS(Materialize ramverk), Javascript och webb-sockets(socket.io).

Den alternativa valet hade kunnat bli en mobilapp, men eftersom jag har ytterst liten erfarenhet kommer det inte att bli detta valet. Mina alternativa val angående CSS ramverk är Bootstrap och krånglar materialize kommer jag att gå över till detta. Hade som alternativ React men jag känner att det är lite kod i denna applikation därför kommer jag troligtvis inte använda detta. Angående Webb-socket bibliotek hade jag ett litet intresse för Pusher, men det valdes bort eftersom jag känner mig mer bekväm med Socket.io eftersom jag har jobbat med det tidigare.
## Övrigt
### Val av säkerhet
Jag valde HTTPS och helmet för skydd mot man in the middle attacker och skydd mot headers. Dock hade jag strul med något med express-session biblioteket och sparade variabler i sessionen försvann efter sparning. Detta medförde att Csurf fält som sparades i sessionen också försvann när de skulle verifieras i ett senare skede, därför valdes Csurf bort för tillfället och skall istället implementeras i framtiden.


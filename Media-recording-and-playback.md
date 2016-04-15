#Video#
https://www8.cs.umu.se/~dv14iht/record/
#Kryptering#

##Record webcam#

WebRTC

##Video playback#

HTML5 video tag. WebM files.

##HTTPS#
För att skicka video eller bara allmän information mellan klient och server så kommer förmodligen HTTPS användas. HTTPS är ett protokoll för säker överföring av data. HTTPS skyddar framförallt mot man-in-the-middle attacker och bör användas vid överföringen. Det innebär att programmet i sig inte behöver kryptera datan för att skydda mot dessa attacker.

##Annan kryptering#
Ifall datan ändå ska krypteras så följer lite information om kryptering.

Det finns två olika sorters av kryptergin, asymetriska och symetriska. 

Men en assymetrisk skulle en privat nyckel finnas på servern, och en publik nyckel kunna distruberas till alla som ska spela in videos. Då kommer alla videos krypteras med samma nyckel, men endast servern skulle kunna se på filmerna. Problemet här är att för att assymetriska krypteringar ska fungera bra ska en nyckel användas som är större än datas som krypteras. 

Förslaget är då att istället kryptera videon med en symmetrisk nyckel, där både kryptering och dekryptering sker med samma nyckel, men denna nyckeln skickas till servern krypterad med en assymetrisk nyckel. 

RSA - assymetrisk 
AES - symetrisk

Servern genererar en publik och privat RSA nyckel, och låter alla användare veta om den publika RSA nyckeln. Den publika RSA nyckeln skickas med till användaren när den vill filma. 

När en användare filmar har den en publik RSA nyckel, och genererar en egen AES nyckel, slumpvis. Användaren krypterar videon med AES, och sin AES nyckel med RSA. AES nyckeln ska sedan förstöras från klientens sida.

Servern får både den kryterade AES nyckeln och den krypterade videon, så nu kan den dekryptera nyckeln med den privata RSA nyckeln och sedan videon med AES nyckeln.
 
###Tid för kryptering#
Tester har utförts på hur lång tid det tar att kryptera och dekryptera filer. Detta har gjorts med en enkel implementation i java med biblioteket crypto. Krypteringen har skett med AES128 standard på en 16 mb videofil. Tid för kryptering 100-200 ms och tid för dekryptering. ca 1500 ms. 
Hej här loggar jag mitt arbete efter varje lektion


2021-01-29:
Fyllde i projektbeskrivningen samt gjorde skisser för min hemsida och dess undersidor. Lade in allt i projektplansfilen och skapade även ett ER diagram för min databas. 

2021-02-05:
Idag skapade jag lite basic struktur i min slutprojekts mapp, men detta kommer jag fortsätta arbeta med nästa vecka. Skapade views mappen för alla vyer och försökte hålla mig till Jag skapade även databasen till min hemsida. Kom under lektionens gång även på förbättringar på vissa tabellers kardinalitet som skiljde sig mot det gamla ER diagrammet, så skapade även ett nytt ER diagram med nya entiteter som stämmer överens med den nuvarande databasstrukturen.

2021-02-12:
Idag har jag kämpat med templateing, och att få upp alla filer och få en fin mappstruktur i allmänt, som även följer MVC. Jag skapade bland annat controller-filerna app- och model.rb, samt slim-filerna layout-, login-, och register.slim. Skapade public-mappen för alla grejer som clienten ska hämta. Skrev lite grundlig kod i app-filen men kommer fortsätta bygga upp sidan ytterligare nästa lektion. 

2021-02-19: 
Idag satt jag mest och bråkade med gems och ruby i stort sett hela lektionen. Lyckades till sist lösa problemet som höll mig från att host:a min sida, så jag satte då igång med att slänga in lite exempel-katter i min databas och försöka pussla ihop alla routes så att min databas så smått kunde kopplas ihop med min sida. Kommer fortsätta med detta nästa vecka så får vi se hur långt jag hinner :)

2021-03-05:
Idag har det jobbats lite med min hemsidas framsida. Jag har lyckats koppla ihop databasen med index-sidan lite smått och ska fortsätta fixa så att all info finns på förstasidan, så att jag senare i projektet bara behöver fixa i ordning allt med css! Nästa vecka är tanken att jag fixar klart förstasidan och börjar kolla på hur jag ska lösa de olika användarna och dess rättigheter, eftersom planen är att jag ska ha tre olika användarklasser; guest, user och admin.

2021-03-12:
Idag har framsidan strukturerats upp ännu lite mer. Fixade så att varje katt på framsidan nu har en tillhörande bild som ligger i img i public-mappen. Login-funktionen skrevs även den klart. Fixade även så att användare kan välja att registrera sig genom en knapp under login sidan som redirectar dem till registreringssidan. Här skriver de in ett användarnamn samt ett lösenord som de måste verifiera genom att skriva det två gånger. Skriver det samma lösenord så skrivs den nya informationen in i databasen. Lösenordet krypteras med hjälp av BCrypt och det krypterade lösenordet skrivs in i en kolumn i user tabellen med attributet password_digest. När man loggar in så jämförs det inskrivna användarnamnet och lösenordet med det som finns i databasen genom authentication. Lösenordet krypteras med BCrypt innan det jämförs med det sparade krypterade lösenordet för att undvika att spara lösenordet som en vanlig string. Passade nu också på att registrera både en admin och en vanlig användare, för att kunna fortsätta programmera in like-funktionen. 

Utanför lektion V. 10:
Programmerade in funktionalitet som låter användaren gilla olika katter med hjälp av ett post-formulär! Lite störigt att sidan måste ladda om för att hämta och uppdatera data från databasen, men det får gå :)

2021-03-19:
Fokuserade på att få fram en välfungerade sida där användarens alla gillade katter är samlade på en o samma plats. Om användaren nu skulle ta bort like:n på en av katterna försvinner hela den relationens rad ur user_cat_relationship-tabellen direkt. Fixade även så att login länken i headern byts ut mot en länk till användarens profil när den är inloggad. Framöver ska jag arbeta fram användarens profil-sida och vidare till admin sidan!

2021-03-26: (borta del av lektionen pga elevråd)
Fixade så att like-ikonerna visas på framsidan även fast man inte är inloggad. Fixade även så att man redirectas tillbaka till tidigare sida istället för en bestämd route efter att ha likeat eller unlikeat en katt, så nu spelar det inte roll om man unlikear en katt från profil/hem/favoriter sidan.

Utanför lektionstid V. 14:
Fixade "profil" sidorna för vanliga användare. Profilsidorna går inte att nås i headern om man inte redan är inloggad. Skulle admin vara inloggad redirectas den till en egen profilsida som istället för att endast visa dess likeade katter visar alla sidans kattannonser. Ändrade även så att adminanvändaren inte kan likea katter, istället byttes like knappen ut mot en "ta bort annons"-knapp som fungerar genom ett form på samma sätt som unlike funktionen. När admin väljer att ta bort en annons försvinner kattens information ur cats-tabellen. Vidare arbete med delete funktionen hade varit att även ta bort kattens bild samt att ta bort all information om katten i databasen, eventuellt återkommer jag till detta senare i arbetet...

Utanför lektionstid V.15:
Fixade ett logga-ut formulär som bara ändrar användar id:t i sessions och redirectar tillbaka till framsidan. Admin sidans layout krånglar :( Av någon anledning vill den inte hämta några bilder... Satte istället igång med att försöka fixa en sida för användare att ändra sina uppgifter i. 

2021-04-16:
Fixade problemet med admin-sidans layout! Problemet låg i routen, men det var lättfixat genom att ändra bilderna och stylesheetets routes och lägga till ../ i början av dem. Började arbeta på de individuella sidorna för katterna. Hade lite problem med hur jag skulle hantera att ha katternas id:n i routen men det löste sig med hjälp av Daniel! (Tror jag)

Utanför lektionstid V.15/16:
Fixade så att användaren har sina sparade katter som snabbåtkomst under sin profilsida. Fixade get och post routes till newcat, där admin kan skapa nya kattannonser, dock ingen slim fil till detta ännu. Får ett konstigt error när jag försöker öppna katt-sidorna, länken blir rätt men eventuellt är det fel på hur jag hämtar kattens id från den dynamiska routen? hjälp.

Har nu kommit på att jag glömt implementera kattraser i min hemsida! Tanken är att varje katt ska ha en ras som man kan filtrera eller söka på om jag hinner implementera de funktionerna. För att fixa detta ändrade jag strukturen i min databas och mitt ER diagram. Jag är inte helt hundra på hur jag ska göra med katter som är blandraser. Antingen så kör jag att katterna kan ha en ras och ett av alternativerna är blandras, eller så kör jag på att adminen kan välja flera av raserna när de lägger upp en ny katt... Jag började med att göra som det första förslaget, men för att lämna utrymme för att byta så ger jag cats och cat_breeds tabellerna en många till många kardinalitet, med en extra relationstabell (cat_breed_relationship) där katten och rasens id:n storeas. Det finns nu utrymme för att ändra om jag skulle vilja det senare, men just nu kan katterna bara ha en ras var.

2021-04-23:
Fixade problemet med katt-sidorna! Nu har sidorna en dynamisk route med kattens id i sig så man kan länka till de olika katterna och endast den katt vars information ska visas hämtas från databasen via dess id i länken. Lade även in like och delete knappen på dessa sidor, eventuellt kan jag fortsätta senare med att ge alla katter "biografier" samt att visa deras ålder osv, nu fokuserar jag på att göra klart "ändra uppgifter" formuläret till användare och admin, samt "new cat" formuläret för adminen. Måste dessutom testa "delete cat" funktionen sen också. Eventuellt lägga till en "Edit cat" funktion...

Utanför lektionstid V.16:
Nu kan man se kattens information på cat-profile sidorna :) Fixade så att användaren nu kan uppdatera sin egna information med ett post formulär som är länkat till på profil-sidan. Har även implementerat authorization i mina sidor, exempelvis: Skulle man klicka på någon ikon om man inte är inloggad blir man nu även redirectad till en "Du är tyvärr inte inloggad" sida där man kan välja att antingen logga in eller registrera sig. Om någon som inte är inloggad skulle försöka använda någon av funktionerna som de inte är berättigade till skulle det inte funka. Beroende på vad de försöker göra så redirectas de antingen till en sida som talar om att de inte är inloggade, eller så visas ingen information och det står istället att de inte är inloggade. Om en inloggad användare försöker komma åt någon av sidorna där endast adminen är berättigad så redirectas de bara tillbaka till framsidan. Fixat "Ny katt"-sida med formulär, inte testat ännu...

Nu syns även katternas ras under deras egna katt-sidor. Fixade så att all kattens information ( alla entries i cats, user_cat_relationship & cat_breed_relationship) tas bort ur databasen när admin tar bort katten, alltså vid borttagning av relaterade resurser tas nu även kopplade resurser bort. Får problem när jag ska lägga till en ny katt :( Det skapas ingen cat-breed relation.. SIKE jag fixade det :) Skrev även över alla databasanrop till model.rb.

Dokumenterade slutligen kod med YARDOC standard

Spelade in och lämnade in på classroom

Eventuella _uppdateringar_ som ska ses över under komplettering:
- Router (REST)
- Säkerhet vid inloggning 
- VALIDATION!! (SQL-injections osv)
- Har hoppat fram och tillbaka mellan engelska och svenska på hela sidan och i koden men det kanske får gå hehe

Eventuella _modifikationer_ som kan ses över under komplettering:
- CSS
- Bilduppladdning (kattannonser, profilbilder)
- "Kontakta oss" knapp (användare som vill skriva till admin angående en katt)
- Sök-funktion (förstasidan, bland favoriter, på adminsidan bland existerande annonser)
- Filtrerings-funktion


-----

KOMPLETTERINGSLOGG:

2021-05-07:
Satt hela lektionen och försökte lösa fungerande before-block till alla sidor. Stötte på fel då den konstant ville omdirigera till /error-sidan

Utanför lektionstid V. 20-21
Fixade problemen jag hade med before-blocken och tog bort den tidigare felhantering som jag haft för att städa upp och få mer DRY kod.
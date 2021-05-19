Betyg:B	Förslag komplettering:DOkumentation: lägg till arkitektur i projektplan.md. Arkitektur: Finslipa namngivning av slim/routes enligt rest (på god väg!). Använd before-block/funktioner för DRY-kod (tex kolla flera routes om man 'r inloggad, db-uppkoppling. Säkerhet: validering (tomma fält m.m.) cool down. Se även till att ägaren äger sina resurser (nu kan vem som helst delete genom att tex köra /cats/delete (lösning: kolla vem som är inloggad, äge den resursen?)

----

2021-05-07:
Satt hela lektionen och försökte lösa fungerande before-block till alla sidor. Stötte på fel då den konstant ville omdirigera till /error-sidan

Utanför lektionstid V. 20-21
Fixade nästan alla problemen jag hade med before-blocken och tog bort den tidigare felhantering som jag haft för att städa upp och få mer DRY kod. Problemet som återstår är att följande villkor inte funkar:
(request.path_info != '/cats/:cat_id') 
Får problem med den dynamiska delen av routen, så jag får kolla på hur jag ska lösa det... 

Löste problemet mha regex! Tydligen kunde man i regex byta ut :cat_id delen mot \d som kunde vara vilken siffra som helst, vilket funkar för villkoret :) Med before-blocken har jag lyckats få både bättre srkitektur med mer DRY-kod, men även ökad säkerhet eftersom alla användare nu äger sina resurser. (ex; ingen förutom admin kan skapa nya / ta bort katter.

Har även döpt om filer och routes etc för att arkitekturen ska vara i enlighet med restful-routes.

Fixade även en get_db funktion i model för databasuppkoppling så nu har jag ÄNNU mer DRY-kod. B)

Har nu även implementerat validering i registreringen! Använde mig av regex för att validera både username och password innan man registrerar sig, och sidan visar ett felmeddelande om det inte går igenom.

jag är bäst och fixa cooldown B)

Till sist kommenterade jag min ypperliga arkitektur och slängde in den i projektplanen.

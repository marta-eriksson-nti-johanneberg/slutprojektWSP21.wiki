2021-05-07:
Satt hela lektionen och försökte lösa fungerande before-block till alla sidor. Stötte på fel då den konstant ville omdirigera till /error-sidan

Utanför lektionstid V. 20-21
Fixade nästan alla problemen jag hade med before-blocken och tog bort den tidigare felhantering som jag haft för att städa upp och få mer DRY kod. Problemet som återstår är att följande villkor inte funkar:
(request.path_info != '/cats/:cat_id') 
Får problem med den dynamiska delen av routen, så jag får kolla på hur jag ska lösa det... 

Löste problemet mha regex! Tydligen kunde man i regex byta ut :cat_id delen mot \d som kunde vara vilken siffra som helst, vilket funkar för villkoret :)

Har även döpt om filer och routes etc för att arkitekturen ska vara i enlighet med restful-routes.

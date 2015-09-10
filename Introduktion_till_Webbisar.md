



# Inneh?ll 

* Inneh?ll 
* Introduktion 
* System?versikt 
* Webbapplikationen - f?r att visa webbisar 
 * Integration med !EpiServer 
  * P3P 
 * Felhantering 
 * Loggning 
 * Tredjepartsramverk 
* Servning av mediafiler 
*'1.0' encoding
* "/media" docBase
* Portlets - f?r att editera webbisar 
 * !EditWebbis Portlet 
 * !AdminEditWebbis Portlet 
* Widget 
* Databas 
* Konfiguration 
* dev, test 
* S?tta upp sin lokala utvecklingsmilj? 
 * Ladda hem och installera en lokal databas 
 * Skapa en lokal katalog f?r lucene-indexet 
 * Skapa en lokal katalog f?r mediafiler 
 * Konfigurera din lokala Tomcat att serva mediafiler 
 * Populera den lokala databasen och lucene-indexet med testdata 
 * Testa portlets/webapp lokalt 
* Deployment / Release 
* Tomcat i test/produktion (webapp) 
 * Test 
 * Produktion 
* websphere eller liferay i test och produktion (portlets) 
* Subversion 
* CI Server (Hudson)  

# Introduktion 

Webbisar ?r en webbapplikation som har som huvudsyfte att lagra och visa bilder/film p? nyf?dda b?bisar, sk "webbisar". Genom att logga in i portalen (i VGRs fall med e-id) kan nyblivna f?r?ldrar sj?lva l?gga upp och administrera mediafiler p? sina nyf?dda. Webbapplikationen visar sedan upp webbisarna. 

Det finns ?ven en "widget" som kan anv?ndas p? andra webbsidor f?r att l?nka till webbisar-applikationen. Se webbisar p? adressen http://vard.vgregion.se

# System?versikt 

Webbisar best?r av tv? huvudkomponenter, en webapplikation som exekverar i en web-container, i dagsl?get Apache Tomcat och en portlet webbapplikation med tv? portlets som exekverar i en JSR 286-kompatibel portal, t ex i IBM Websphere Portal. F?rutom dessa tv? komponenter finns det ?ven en mediaservlet som servar mediafiler. I dagsl?get g?rs detta fr?n Apache Tomcat (se nedan f?r konfiguration) men mediafilerna skulle ?ven kunna ligga n?gon annanstans. 

Webbapplikationen innefattar funktionalitet f?r att s?ka efter och visa upp webbisar samt f?r att spara och uppdatera webbisar. Det ?r dock portlet-komponenten som implementerar gr?nssnittet f?r att l?gga till och uppdatera webbisar. Detta f?r att anv?ndaren ska tvingas logga in (vi utnyttjar portalens inloggning mha e-id) innan han/hon l?gger upp sina webbisar. Portlet-komponenterna kommunicerar med webapplikationen via HTTP (p? URL:en `http://<host>/webbisar/remoting`) och FTP. HTTP anv?nds f?r att g?ra remote-anrop via Spring Remoting och FTP anv?nds f?r att ?verf?ra mediafiler. Dessa gr?nssnitt ?r ej ?tkomliga utifr?n utan n?s bara fr?n portalen.

Tv? diskareor anv?nds lokalt p? Apache Tomcat servern. En f?r att lagra mediafiler och en f?r att lagra ett Lucene-index som anv?nds i s?kningar. 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program-webbisar/wiki/bilder/systemoversikt.png)

# Webbapplikationen - f?r att visa webbisar 
Web-applikationen ?r utvecklad i enlighet med [?ppna programs referensarkitektur](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Introduktion_till_RA ) och ?r d?rf?r baserad p? [Spring Webflow version 2](http://www.springsource.org/webflow ) och [JSF](http://java.sun.com/javaee/javaserverfaces/ )/[://facelets.dev.java.net/ Facelets](https). Detta g?r att applikationen har tillst?nd kopplat till en anv?ndares session och anv?ndaren befinner sig alltid i ett fl?de. Det finns tv? ing?ngar till fl?det:

  1.  `http://<host>/webbisar/`
  1.  `http://<host>/webbisar/?webbisId=<id>`

Den f?rsta URL:en g?r att man hamnar p? f?rstasidan och den andra att man hamnar direkt p? en webbis med det angivna id:et.

## Integration med !EpiServer 
Den naturliga ing?ngen f?r en anv?ndare ?r via VGRs publika v?rdportal http://vard.vgregion.se . V?rdportalen baseras p? !EpiServer och webbisar ?r inlemmad som en gadget i denna. N?r anv?ndaren klickar p? gadgeten s? hamnar han/hon p? sidan som visas i bilden nedan. Bilden nedan visar hur Webbisar integrerar med !EpiServer. P? sidan i !EpiServer finns en iframe f?r webbisar-applikationen (innanf?r den r?da ramen). Denna iframe pekar p? urlen till webbisar (ex `http://webbisar.vgregion.se/webbisar`). Den kan ?ven hantera vidarebefordran av parametrar fr?n den yttre sidan till iframe i det fallet att man l?nkar direkt till en webbis. 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program-webbisar/wiki/bilder/integration_med_episerver.png)
 
### P3P  
F?r att kunna k?ra i en iframe i Internet Explorer 6 och 7 s? kr?vs att man annonserar att man inte g?r vissa saker med cookies som skulle kunna inkr?kta p? anv?ndarens integritet. Eftersom vi inte anv?nder anv?ndarens identitet i Webbisar-applikationen s? har vi ett servlet filter som l?gger p? en P3P header i varje response. Denna header g?r att Internet Explorer 6 och 7 kan s?tta cookien i iframe:en.


## Felhantering 

Om n?got g?r fel i applikationen s? g?rs en redirect till en servlet (`<host>/webbisar/internalerror/*`). Denna redirect g?rs dels fr?n getlink.xhtml och dels fr?n error.xhtml. Servleten som hanterar requests f?r internalerror f?rs?ker g?ra redirect till f?rsta sidan och r?knar i anv?ndarsessionen upp det antal fel som intr?ffar inom 10 sekunder. Om det antalet ?verstiger tre, s? g?rs redirect till en felsida som meddelar att applikationen har ett internt fel.

Anledningen till detta uppl?gg ?r att man f?r ett fel d? en anv?ndarsession och d?rmed ett fl?de r?kar ut f?r en timeout. Detta m?ste hanteras p? n?got s?tt. Nuvarande l?sning ?r inte optimal men fungerar. 


## Loggning  

Applikationen har en eventlog som hittas under Apache Tomcats installations-katalog under `logs`. Filen heter `tracelog.log`. I den kan man se n?r anv?ndare skapat, uppdaterat samt tagit bort webbisar. ?vrig loggning sker i `webbisar.log`.

## Tredjepartsramverk 
Applikationen anv?nder sig av JPA och Hibernate f?r databas-persistens. Dessutom anv?nds Hibernate Search och Hibernate Validator. Den f?rstn?mnda ?r ett ramverk f?r att indexera och till?ta s?kningar p? databasentiteter via ett Lucene-index. Hibernate Search integrerar med Hibernate. Hibernate Validator anv?nds f?r datavalidering.

# Servning av mediafiler 

Som en tempor?r l?sning lagras mediafiler direkt p? den lokala disken p? Apache Tomcat-maskinen (t ex under `C:/webbisar/mediafiles`). F?r att dessa mediafiler ska kunna kommas ?t via http beh?ver f?ljande konfiguration g?ras i Tomcat: 

Under .../tomcat/conf/Catalina/localhost/ eller .../tomcat/conf, beroende p? Tomcat-version, finns filen mediafiles.xml med inneh?llet


    <?xml version#'1.0' encoding'utf-8'?>
    <Context path # "/media" docBase"C:/webbisar/mediafiles">
    </Context>
    

Denna konfiguration inneb?r att det g?r att komma ?t mediafiler i den lokala katalogen `C:/webbisar/mediafiles` och dess underkataloger via Tomcat-servern: `http://<host>/media/`. 

# Portlets - f?r att editera webbisar  
Applikationen har tv? portlets, en som anv?nds f?r att l?gga till och uppdatera webbisar och en admin-portlet, som anv?nds av administrat?rer f?r att inaktivera webbisar (om n?gon lagt upp n?got ol?mpligt inneh?ll) samt f?r att uppdatera lucene-indexet. 

Portletarna ?r i st?rsta m?jliga m?n uppbyggda enligt [referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Introduktion_till_RA ). De f?ljer t ex referensarkitekturen n?r det g?ller katalogstruktur och att maven2 anv?nds f?r bygge etc. Portletarna anv?nder sig d?remot inte av den teknikstack som referensarkitekturen f?respr?kar d? vissa av dessa ramverk (fr?mst JSF och facelets) inte har visat sig fungera ihop med nuvarande version av Websphere Portal. Ist?llet ?r portletarna implementerade mha av standarden JSR 286, utan n?gra specifika webb-ramverk som hj?lp. 

All konfiguration som beh?vs i portlettarna h?mtas fr?n web-applikationen via Spring remoting. Den enda konfig som beh?vs i portlet-projektet ?r allts? urlen till webprojektets Spring remoting-interface. Se avsnittet [konfiguration](https://github.com/Vastra-Gotalandsregionen/oppna-program-webbisar/wiki/Introduktion_till_Webbisar#Konfiguration ) nedan.

Den grundl?ggande arkitekturen f?r dessa portlets ?r sund, dock ?r kodbasen i stort behov av att lyftas till reference arkitekturen (SpringPortletMVC).

## !EditWebbis Portlet 
!EditWebbis portleten anv?nds av slutanv?ndarna f?r att l?gga till, uppdatera och ta bort webbisar. Portleten skall endast vara tillg?nglig d? man har loggat in i portalen med hj?lp av e-id. Korrekta r?ttigheter konfigureras i portalen, portleten i sig f?rut?tter att anv?ndaren ?r inloggad. 

## !AdminEditWebbis Portlet 
!AdminEditWebbis portleten ?r endast tillg?nglig f?r administrat?rer (konfigureras i portalen, sj?lva portleten f?ruts?tter att anv?ndaren ?r inloggad). Den anv?nds f?r att inaktivera/aktivera webbisar (inaktiva webbisar - inneb?r att de inte l?ngre syns i s?kningar och menyer) samt uppdatera lucene-indexet.

# Widget 

Webbapplikationen har f?rberett st?d f?r sk widgets, som m?jligg?r att man kan visa delar av webbisar-inneh?llet p? sin egen webbsida och samtidigt l?nka till webbisar. Det finns ett exempel som f?ljer med webbapplikationen i `widget-example.html`. Deployas per default p?: 

`http://<host>/webbisar/widget-example.html`

Exemplet anv?nder sig av en css-fil och en !JavaScript-fil

`/style/widget.css`
`/scripts/widget.js`

Widget:en, som kommunicerar med webbapplikationen, baserar sig p? _JSON (!JavaScript Object Notation) with padding_. Det ?r en mekanism som m?jligg?r att en webbl?sare kan h?mta information fr?n en annan dom?n utan att s?kerhetsmodellen i webbl?saren blockerar det. Principen ?r att man ist?llet f?r att skicka tillbaka ett !JavaScript objekt i JSON-format fr?n servern, s? kapslar man in objektet i ett metodanrop:

`{"message", "hello"}`

Blir s?ledes:

`callback({ "message", "hello"})`

Sidan som tar emot anropet skapar dynamiskt en skript-tag och l?gger i head-elementet p? sidan. Skript-taggen pekar med src-attributet mot servern som har informationen. Skriptelementet evalueras och i detta fallet s? sker ett anrop till en funktion som heter callback p? sidan. Om sidan har definierat en s?dan funktion, s? kommer den att anropas med !JavaScript objektet och man kan anv?nda det f?r att dynamiskt f?r?ndra sidan.

Genom att titta p? exemplet, ffa widget.js, s? kan man f?rst? hur man kan anv?nda mekanismen f?r att bygga widgets p? sina egna sidor.

Notera att s?kv?gar till widget.js samt json-controller ?r h?rdkodade i skript/html.

# Databas  
Databasen best?r av tre tabeller. En f?r webbisen, en som inneh?ller namn p? f?r?ldrar (!WebbisParent) och en som inneh?ller mediainformation (!WebbisMediaFile). Webbis_id i sub-tabellerna kopplar till id i Webbis tabellen.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program-webbisar/wiki/bilder/db_tabeller.png)

En webbis kan ?ven vara kopplad till en annan webbis via multiple_birth_main_webbis_id, detta sker d? tvillingar/trillingar l?ggs upp. 

Det ?r webb-applikationen som har kontakt med databasen, se system?versiktsbilden ovan. 


# Konfiguration  

Konfiguration g?rs via ett antal konfigfiler. Dessa ?terfinns under `src/main/resources`, `src/main/resources/test` och `src/main/resources/prod` i respektive projekt (not: Under src/test/resources finns konfigurationsfiler som anv?nds vid enhetstester - dessa inst?llningar b?r dock fungera utan ?ndringar. Se t ex projektet core-bc/composites/svc).

I services-config.xml (composites/webcomp, module/portlet samt module/web) och faces-config.xml (modules/web) pekas en properties-fil ut. Man anger via profil vid Maven-bygget  om det ?r dev, poc eller prod-konfigurationen som skall anv?ndas. Ingen profil # dev, test  poc och prod = prod.

Under core-bc/modules/web finns en security.properties.template som inneh?ller definition av de properties som inte ?r publika. V?rden f?r dessa properties finns incheckade i motsvarande security.properties i VGR's interna repo, denna fil m?ste manuellt checkas ut och kopieras in p? samma st?lle som .template-filen.

H?r f?ljer en uppst?llning kring de viktigaste konfigurationerna man kan g?ra i respektive projekt och fil: 

|| *Projekt* || *Konfigurations-fil* || *Inst?llning/property* || *F?rklaring* ||
||core-bc/composites/webcomp, core-bc/modules/portlet, core-bc/modules/web samt tools/data-generator||services-config.xml (applicationContext-hibernate.xml f?r tools/data-generator)||`<context:property-placeholder location="classpath:application-prod.properties"/>`||Tidigare peka man h?r ut application-prod.properties, application-poc.properties eller application-dev.properties. Detta sker nu ist?llet med hj?lp av en profil vid maven-bygget. ||
||core-bc/modules/portlet||application.properties||`webbapp.remoting.url`||H?r anger man urlen till Spring remoting-interfacet i webbappen. I dev-filen anger man sin lokala url och i prod-filen urlen till produktionsmilj?n (i dagsl?get test/utvecklingsmilj?n). N?r portletten deployas efterfr?gar den all sin konfiguration genom ett anrop till webappen p? denna url. D?rav att den enda konfigurationen som portletten beh?ver ?r urlen till webappens remoting-interface samt att viss konfig som anv?nds i portletten ligger i web-projektets konfig-filer (t ex FTP-konfigurationen). ||
||core-bc/modules/web samt tools/data-generator||hibernate.cfg.xml||`hibernate.search.default.indexBase`||Pekar ut var lucene-indexet ska ligga, t ex `C:/webbisar/lucene/indexes`. Vid lokal utveckling kan man beh?va ?ndra denna inst?llning, om man inte k?r p? samma struktur som p? utv/test-servern. ||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.testMode` || Om denna ?r satt till TRUE till?ts man addera/editera webbisar utan krav p? inloggning.||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.multimediaFileBaseDir` || Katalog p? disk d?r bilderna ska sparas. Hit m?ste no-image.jpg, video-thumb.png och vglogga_2.gif (eller annan bild om s? anges i property webbisar.mailLogo) kopieras s? de finns tillg?ngliga f?r bl.a. portleten. Bilderna finns incheckade under images p? webappen.||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.multimediaFileBaseUrl` || URL d?r bilderna kan accessas via http (se [ovan](https://github.com/Vastra-Gotalandsregionen/oppna-program-webbisar/wiki/Introduktion_till_Webbisar#Servning_av_bilder )).||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.imageSize` || Storlek p? bilderna n?r de sparas p? disk (de skalas ner till denna storlek).||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.imageQuality` || Kvalitet p? bilderna n?r de sparas p? disk - 0 ?r l?gst och 100 ?r h?gst.||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.maxVideoFileSize` || Maximal storlek p? video till?ten f?r uppladdning.||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.baseUrl` || Root-URL f?r applikationen. ||
||core-bc/modules/web samt tools/data-generator||application.properties|| `webbisar.remoteEditUrl` || L?nk till admin/edit-gr?nssnitt (portlet). ||
||core-bc/modules/web samt tools/data-generator||security.properties|| `jdbc.url` samt `hibernate.connection.url` || B?da dessa ska ang JDBC-urlen till databasen. I den lokala utvecklingsmilj?n har vi anv?nt en lokal HSQL DB.||
||core-bc/modules/web samt tools/data-generator||security.properties|| `jdbc.username` samt `hibernate.connection.username` || B?da dessa s?tts till anv?ndarnamnet i db.||
||core-bc/modules/web samt tools/data-generator||security.properties|| `jdbc.password` samt `hibernate.connection.password` || B?da s?tts till db-l?senordet.||
||core-bc/modules/web samt tools/data-generator||security.properties|| `webbisar.ftpConfiguration` || URL till ftp-gr?nssnittet inkl anv?ndarnamn och l?sen. Not: Detta anv?nds ifr?n portletten men anges h?r eftersom portletten efterfr?gar all sin konfiguration fr?n webappen. ||
||core-bc/composites/svc||security.properties (ftp-inst?llningarna l?g tidigare i users.properties)|| - || Filen inneh?ller alla inst?llningar f?r respektive ftp-anv?ndare (denna fil pekas ut i den generella ftp-server-konfigen i composites/svc/services-config.xml). ||
||core-bc/composites/svc||security.properties|| `ftpserver.user.<ftp-username>.userpassword` || MD5 krypterat l?senord till ftp-anv?ndaren med anv?ndarnamn `<ftp-username>`. Ska matcha inst?llningen i `webbisar.ftpConfiguration` ovan. Se http://www.iwebtool.com/md5 f?r hur man krypterar l?senordet. ||
||core-bc/composite/svc||security.properties|| `ftpserver.user.<ftp-username>.homedirectory` || I denna katalog lagras bilderna som ftp:as upp med denna anv?ndare. Ska allts? matcha inst?llningen i `webbisar.multimediaFileBaseDir` ovan. ||

Se respektive konfigurationsfil samt k?llkoden f?r ?vrig konfig. 

# S?tta upp sin lokala utvecklingsmilj? 

F?r att utveckla och k?ra projektet lokalt anv?nds referensarkitekturens utvecklingsmilj?. B?rja d?rf?r med att s?tta upp utvecklingsmilj?n enligt [referensarkitekturens instruktioner](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ). Se [Source](https://github.com/Vastra-Gotalandsregionen//oppna-program-webbisar/source/checkout ) f?r information om hur du checkar ut k?llkoden. 

F?r att k?ra webbisars webbapplikation och portlet lokalt beh?vs n?gra ytterligare inst?llningar. 

## Ladda hem och installera en lokal databas 
Databasen HSQL DB anv?nds lokalt f?r utveckling och test. I enhetstesterna k?rs den embedded och laddas hem (mha maven) och dras ig?ng automatiskt. 

D? man k?r webbappen i en lokal Tomcat s? beh?ver man dra ig?ng databasen som en separat process. 

Ladda hem och packa upp HSQL DB 1.8.0 fr?n http://hsqldb.org/. Skapa en env-variabel `HSQLDB_HOME` som pekar p? din installation. 

Skapa sedan en katalog d?r du vill ha databasen. Starta databasen i den katalogen med f?ljande kommando:

    java -cp $HSQLDB_HOME/lib/hsqldb.jar org.hsqldb.Server -database.0 file:webbisardb -dbname.0 webbisardb
    

Not: Vid behov av att titta p? vad som finns i databasen kan f?ljande kommando anv?ndas f?r att starta HSQL DBs admingr?nssnitt (en swing-applikation som f?ljer med HSQL DB): 

    java -cp $HSQLDB_HOME/lib/hsqldb.jar org.hsqldb.util.DatabaseManagerSwing
    

De db-inst?llningar som ?terfinns i application-dev.properties (jdbc-url, anv?ndarnamn och l?senord) b?r fungera utan ?ndring. 

Fullst?ndig dokumentation ?ver HSQL DB finns [h?r](http://hsqldb.sourceforge.net/web/hsqlDocsFrame.html ).

## Skapa en lokal katalog f?r lucene-indexet 

Skapa en katalog d?r du vill att lucene-indexet skall ligga. Peka ut denna katalog i hibernate.cfg.xml-filen, propertyn heter `hibernate.search.default.indexBase`, under src/main/resources i projekten core-bc/modules/web samt tools/data-generator. 

## Skapa en lokal katalog f?r mediafiler 

Skapa en katalog d?r mediafiler kan sparas lokalt. Peka ut denna katalog ifr?n projektet core-bc/modules/web -> filen security.properties -> propertyn `ftpserver.user.testuser.homedirectory` samt 
projekten core-bc/modules/web och tools/data-generator -> filen application-dev.properties -> propertyn `webbisar.imageBaseDir`. 

## Konfigurera din lokala Tomcat att serva mediafiler 
F?lj instruktionerna [ovan](https://github.com/Vastra-Gotalandsregionen/oppna-program-webbisar/wiki/Introduktion_till_Webbisar#Servning_av_bilder ) f?r att l?ta Tomcat serva mediafiler fr?n disk via http. 

Peka ut URLen i projekten core-bc/modules/web samt tools/data-generator -> filen application-dev.properties -> propertyn `webbisar.imageBaseUrl`.

## Populera den lokala databasen och lucene-indexet med testdata 

Endera l?gger man upp testdata mha det medf?ljande skript (en vanlig Java-klass) som finns f?r detta syfte, eller s? l?gger man manuellt upp en eller flera webbisar via portletten.

Observera att testdataskriptet l?gger upp _mycket_ testdata och d?rf?r tar relativt l?ng tid att k?ra: 

  * K?r tools/data-generator -> !WebbisGenerator.java (OBS tar l?ng tid! Kontrollera loggen efter "Closing JPA !EntityManagerFactory for persistence unit 'dbschema'", detta indikerar att skriptet ?r klart.)
  * K?r d?refter tools/data-generator -> !WebbisIndexer.java f?r att indexera om - ?ven detta tar l?ng tid. Alternativt kan man aktivera indexeringen via admin-portleten.

Testskriptet skapar webbisar som l?nkar till ett antal testbilder som beh?ver l?ggas upp manuellt. Testbilderna skall heta 0-10.jpg och placeras i roten p? din lokala katalog f?r mediafilerna. Tidigare l?g en zip med bilder incheckad under data-generator/test-images, men denna har tagits bort av r?ttighets-/integritetssk?l.

## Testa portlets/webapp lokalt 

Projektet byggs och deployas som de flesta andra projekt p? ?ppna program, bygg med maven och deploya via VGR's bundlade Eclipse p? en lokal instans av Liferay.

# Deployment / Release  

F?r att bygga till utv-milj?/test/produktion beh?ver man se till att r?tt properties ?r satta i respektive projekt genom att ange motsvarande profil vid mavenbygge. Se avsnittet [konfiguration](https://github.com/Vastra-Gotalandsregionen/oppna-program-webbisar/wiki/Introduktion_till_Webbisar#Konfiguration ) ovan f?r information om vilka properties som beh?ver s?ttas. Lucene-indexet ska pekas ut r?tt i hibernate.cfg.xml.

Ett till?gg till mavenbygget ?r att det finns ytterligare en profil att ta h?nsyn till. Om portletarna skall deployas p? WebSphere m?ste profilen 'wsp' anv?ndas. Annars byggs/releasas projektet som vanligt enligt [Bygganvisningar, ?ppna program](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Bygganvisningar_Oppna_Program ).

# Tomcat i test/produktion (webapp)  

## Test 
Tomcat ?r i test/utv-milj?n installerat som en windows service (Apache Tomcat Tomcat55).

F?r att avinstallera:

`> cd C:\webbisar\apache-tomcat-5.5.27\bin`
`> service.bat remove Tomcat55`

F?r att installera

`> cd C:\webbisar\apache-tomcat-5.5.27\bin`
`> service.bat install Tomcat55`

Man kan editera service.bat skriptet f?r att t ex ?ka minnet f?r Tomcat.

## Produktion 
Tomcat ?r i produktionsmilj?n installerad som en windows service (Apache Tomcat 6).

F?r att t.ex. ?ka minnet f?r Tomcat f?r man g? in i programmenyn / Apache Tomcat 6.0 / Configure Tomcat

# websphere eller liferay i test och produktion (portlets)  

F?r n?rvarande anv?nds WebSphere f?r test och produktion n?r det g?ller portlets. Tanken ?r att migrering skall ske till Liferay inom kort, vilket ?ven f?rberetts f?r i projektet.

# Subversion  
Se [Source](https://github.com/Vastra-Gotalandsregionen//oppna-program-webbisar/source/checkout ) f?r information om hur du checkar ut k?llkoden. 

# CI Server (Hudson)  
Detta projekt byggs p? VGRs interna Hudson-server. Denna ?r bara tillg?nglig internt p? VGR.
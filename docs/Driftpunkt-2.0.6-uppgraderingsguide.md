# Uppgradering till Driftpunkt 2.0.6

## PHP och Symfony

Använd 64-bitars PHP 8.4.29 eller senare inom 8.4, eller 8.5.14 eller senare inom 8.5. Följande tillägg krävs i både webb och CLI.

`ctype`, `curl`, `fileinfo`, `gd` med JPEG, PNG och FreeType, `iconv`, `intl`, `mbstring`, `openssl`, `pdo_mysql`, `xml` och `zip`.

Kör följande från installationskatalogen efter uppgraderingen.

```bash
php deploy/check-runtime.php
php composer check-platform-reqs --no-dev
php bin/console --version --env=prod
```

Symfony-kärnan och FrameworkBundle ska visa 8.1.15 i denna utgåva. Övriga komponenter kan ha andra patchnummer. Kontrollera även att `DEFAULT_URI` är den publika HTTPS-adressen. Om värdet saknas används localhost, vilket ger fel värd i länkar som skapas från CLI.

## Innan en koduppdatering

Kontrollerna körs av den installerade uppdateraren. En installation av 2.0.5 får inte de nya skydden bara genom att ladda upp ett nyare paket. Ta därför en egen verifierad kopia av programfiler, lokala inställningar, bilagor och MariaDB innan du uppgraderar. För NAS med separata app- och schedulerbilder gäller [NAS-guiden](nas_docker_setup.md).

1. Kontrollera PHP i webben och i jobbprocessen. Kör `php deploy/check-runtime.php` från projektroten där skriptet finns. Säkerställ att webbservern använder samma PHP-krav och tillägg. Kontrollera att HTTPS fungerar, att webbroten är `htdocs/` och att privata filer under projektroten inte kan nås via alternativa värdnamn eller alias.
2. Pausa schemalagda jobb, vänta in pågående arbeten och slutför eventuell friskbekräftelse. Kontrollera ledigt utrymme även på separata monteringar och eventuella användarkvoter.
3. Köa paketet under uppdateringar. Uppdateraren kontrollerar målfilernas skrivrättigheter och jobbstatus. Innan filer ersätts kontrolleras utrymmet för paket och backup. Beräkningen använder okomprimerade storlekar med marginal. Symboliska länkar i backupunderlaget stoppar automatisk uppdatering.
4. Vid backupfel öppnar du körloggen, åtgärdar orsaken och köar paketet på nytt. En fil med ändelsen `.part` är ingen godkänd backup. Flytta den aldrig till listan över ZIP-filer.

## Provåterställning

Packa upp den verifierade ZIP-filen i en tom, privat katalog. Kontrollera tidigare version i composer.json och jämför filernas innehåll mot en känd kopia. Kontrollera ägare, rättigheter och körbarhet för bin/console. Arkivet kan innehålla hemligheter. Förvara det utanför webbroten med begränsad åtkomst.

Kodbackupen undantar db, .git, var/cache, var/code_update_backups och var/code_update_staging. Återställ tillhörande databas och externa lagringsvolymer separat i en isolerad miljö. Kontrollera inloggning och ett befintligt ärende med bilaga innan trafik och jobb återupptas.

## Rensning

När superadmin rensar gamla avslutade jobb kontrolleras även lyckade koduppdateringar. Endast stagingmappar där körning, manifest och läsbar backup stämmer överens tas bort. Felade och oanvända paket lämnas kvar. Rensningen av koduppdateringar hoppas över vid aktiva jobb, oklar jobbstatus eller väntande friskbekräftelse. Backupfiler tas aldrig bort av den här rensningen.

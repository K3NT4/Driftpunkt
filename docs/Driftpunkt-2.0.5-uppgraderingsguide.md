# Driftpunkt 2.0.5 – säkerhetsuppdatering

**För dig som ansvarar för en befintlig installation.** Planera ett underhållsfönster och läs hela guiden före uppladdning. Uppdateringen åtgärdar kända sårbarheter i PHP-bibliotek och skärper Apaches skydd mot direkt hämtning av privata filer. Den uppgraderar inte serverns PHP.

Guiden utgår från 2.0.4. Inga nya databasmigreringar tillkommer från den versionen. För äldre versioner, kontrollera även mellanliggande versionskrav och prova hela uppgraderingen på en kopia. Vid flera installationer ska kontrollerna genomföras för varje installation.

## 1. Välj rätt paket

| Användning | Fil | SHA-256 |
|---|---|---|
| Befintlig installation | driftpunkt-upgrade-2.0.5.zip | `933cdb484e9ca04a6495cb8fb3c0bf6a0c08f5db7bbf396af674237743e83fdc` |
| Endast nyinstallation | driftpunkt-install-2.0.5.zip | `8e86c4fa067176d16ff142b14abaf7bb14f70bd555a5ef4b120de21fabb19837` |

Jämför med kontrollsumman från en betrodd utgivarkanal. Använd aldrig nyinstallationskommandot på en befintlig databas.

## 2. Kontrollera miljön innan du ändrar något

- [ ] Anteckna version, domäner, applikationskatalog, webbrot, tjänstekonton, databas, externa lagringsmål och aktiva jobb. Applikationskatalogen innehåller composer.json, bin/console och htdocs/index.php.
- [ ] Verifiera 64-bitars PHP 8.4.29 eller senare inom 8.4, alternativt 8.5.14 eller senare inom 8.5. Kontrollera webbserver, CLI och bakgrundsjobb var för sig. Använd skyddad driftinformation för webbens PHP.
- [ ] Kontrollera ledigt utrymme och inoder för uppladdning, uppackning, kodbackup, cache och återställning. Mät även extern lagring. Radera inga gamla uppdateringskataloger under arbetet.
- [ ] Kontrollera HTTPS, produktionsläge, avstängd debug och rättigheter för den faktiska tjänsteanvändaren. Verifiera att operatören har åtkomst även om webbgränssnittet slutar fungera.

### Förkontroll med det befintliga paketet

Kör följande i Bash som vanlig användare i katalogen med uppgraderingsfilen, utanför webbrot. Använd den PHP-version som ska köra Driftpunkt. Blocket arbetar i en ny, privat temporär katalog och installerar ingenting i applikationen. Det kräver unzip, sha256sum och PHP. På delat webbhotell utan terminal, be driftleverantören utföra motsvarande kontroll.

```bash
(
  set -euo pipefail
  umask 077
  zip=driftpunkt-upgrade-2.0.5.zip
  echo "933cdb484e9ca04a6495cb8fb3c0bf6a0c08f5db7bbf396af674237743e83fdc  $zip" | sha256sum --check --strict
  tmp=$(mktemp -d)
  trap 'rm -rf -- "$tmp"' EXIT
  unzip -q "$zip" -d "$tmp"
  cd "$tmp/driftpunkt-upgrade-2.0.5"
  php deploy/check-runtime.php
  php composer check-platform-reqs --no-dev
  php composer audit --locked --no-dev
  php composer audit --no-dev
  echo "Paketets CLI-kontroller godkända"
)
```

**Fortsätt bara om sista raden visas.** Utred även nätverksfel vid audit. Kontrollen använder 2.0.5:s krav och filer. Den kan inte verifiera produktionsdatabas, aktiv DocumentRoot, webbens PHP, HTTPS, tillgängliga säkerhetskopior eller deras återläsbarhet.

### Välj rätt installationssätt

**Apache på Debian eller annan server.** Rekommenderad DocumentRoot är applikationskatalogens htdocs/. Exempelvis blir /srv/driftpunkt/htdocs rätt för /srv/driftpunkt. Om applikationen redan ligger i en katalog som heter htdocs blir det htdocs/htdocs. Behåll applikationskatalogen som arbetskatalog för jobb. Kontrollera både HTTP och HTTPS, motsvarande Directory-regler, .htaccess, eventuella alias, certifikatförnyelse och verkligt konto vid mpm_itk. Prova ändringar först på en kopia. På Debian kontrollerar apache2ctl -t och apache2ctl -S konfigurationen. Verifiera sedan med riktiga webbanrop.

**Fast webbrot eller annan webbserver.** Om hela projektet måste ligga i Apache-webbroten krävs fungerande .htaccess och mod_rewrite för ordinarie statiska adresser. Prova även felsidor. Nginx och andra servrar som ignorerar .htaccess behöver egen konfiguration och avgränsad webbrot. Stoppa om privata filer kan nås. Vid tidigare exponering av hela projektet, granska även historiska åtkomstloggar för miljöfiler, säkerhetskopior och metadata. Bevara bevis och kontakta säkerhetsansvarig vid misstänkt utlämning.

**Docker/NAS.** Kontrollera vilka volymer som faktiskt är beständiga. Spara nuvarande image-ID, Compose-projekt, konfiguration och monteringar. Förbered 2.0.5 i en separat byggkatalog från det verifierade paketet. Bygg ny image för app och scheduler, kontrollera PHP och beroenden i den färdiga imagen. Behåll samma databas, projektidentitet, privata miljöfil och verifierade datavolymer. Granska skillnader i Compose-konfigurationen innan byte. Uppgradering i en tillfällig container kan försvinna vid nästa återskapande. Kör inte nyinstallation och ta inte bort volymer.

## 3. Säkra en återgång

1. Prova återläsning på en isolerad kopia med spärrad extern mejltrafik och egna testkonton. Bestäm vem som får avbryta och hur lång tid återgången tar.
2. Informera användarna. Begränsa trafik till operatören, aktivera underhållsläge och stoppa nya skrivningar från integrationer, API, mejlhämtning, SLA, rapporter, arkivering, köarbetare och cron. Dokumentera vilka jobb som var aktiva. Låt pågående jobb avslutas. Kontrollera att ingen tidigare uppdatering är köad.
3. Ta en konsistent databasbackup och en filbackup från samma skrivstopp. Ta gärna även en samordnad VM-snapshot. Externa databaser, filvolymer och nyckelvalv kan ligga utanför snapshoten.
4. Inkludera kod, vendor, alla privata miljöfiler, APP_SECRET, eventuell DRIFTPUNKT_MAIL_SECRET_KEY, TOTP-nyckelmaterial, OAuth-inställningar, tillägg, hela var/, branding, bilagor och arkiv. Kontrollera särskilt var/share, var/ticket_attachments, var/ticket_attachment_archives, var/incoming_mail_attachments, htdocs/assets/branding och externa sökvägar. Bevara även webbserverkonfiguration, jobb, filägare och behörigheter.
5. Förvara en krypterad kopia utanför servern. Verifiera kontrollsummor mot en separat sparad lista. Återläs kopian isolerat och jämför kund- och ärendedata, bilagor, TOTP och mejlinställningar. Saknas en fungerande återgång ska uppgraderingen vänta.

## 4. Genomför uppgraderingen en gång

**Befintlig webbuppdaterare.** Logga in som superadministratör och öppna uppdateringsvyn. Ladda upp upgrade-arkivet. Kontrollera version, pakettyp, manifest, filkontroller, vendor och ändringslista. Avbryt vid oförklarade varningar. Den automatiska kodbackupen täcker inte hela installationen. Kontrollera att bara en uppdateringsarbetare kan ta det nya jobbet. Köa en gång och invänta completed. Om status är oklar, kontrollera körningsloggen innan något annat görs. Ladda inte upp eller kör samma jobb igen.

**Imagebaserad installation.** Växla appen till den förberedda imagen under skrivstoppet. Anslut befintlig lagring och låt schemaläggaren vara pausad. Kontrollera migreringsstatus och uppdatera produktionscache enligt installationens driftrutin. Återskapa även scheduler från samma version när testerna har godkänts. Använd en enda uppgraderingsmetod.

## 5. Kontrollera innan användarna släpps in

Kör i den uppdaterade applikationskatalogen med rätt tjänstekonto och produktionsmiljö, eller inuti den nya appcontainern.

```bash
php deploy/check-runtime.php
php composer --version
php composer check-platform-reqs --no-dev
php composer audit --locked --no-dev
php composer audit --no-dev
php bin/console doctrine:migrations:status --env=prod
```

- [ ] Versionen är 2.0.5. Medföljande Composer är 2.11.4. Båda granskningarna är rena. Ingen oväntad migrering väntar. Cache och långlivade processer använder aktuell kod.
- [ ] HTTPS fungerar och loggarna visar inga nya serverfel. Startsida, logotyp, inloggning och felsida fungerar. Kontrollera anonymt skydd med ofarliga testfiler på kopian. Privata filer ska ge 403 eller 404. Hämta aldrig riktiga hemligheter som prov.
- [ ] Verifiera superadmin och befintligt ärende. Behåll yttre trafikspärr när uppdateringen bekräftas frisk eftersom bekräftelsen kan häva underhållsläget.
- [ ] Prova TOTP, utloggning, två separata testföretag, behörig och obehörig tekniker, intern kommentar, gammal och arkiverad bilaga, branding, språk och båda gränssnitten.
- [ ] Prova mejl mot testbrevlåda utan externa mottagare. Kontrollera att ett inkommande meddelande skapar exakt ett ärende och att svar och bilagor fungerar.
- [ ] Öppna efter lokalt godkännande. Återstarta bara tidigare aktiva jobb, ett i taget. Kontrollera förfallna timerjobb, första mejlhämtning, dubbelleveranser, felloggar och nästa nattarkivering.

## 6. Vid fel

Behåll trafikspärr och skrivstopp vid felaktig checksumma, saknad backup, oförklarad migrering, filåtkomst över behörighetsgräns, förlorad TOTP, oläsbara bilagor eller annan kritisk avvikelse. Spara körnings-ID och skyddade loggar.

Om nya data hunnit tillkomma, säkra och stäm av dem innan äldre data återläses. Återställ matchande kod och vendor eller tidigare image, konfiguration, nycklar, databas och filer från samma tidpunkt. Behåll den avgränsade webbroten. Förnya cache och processer, kontrollera köer och upprepa acceptanstesterna. Äldre versioner har kända säkerhetsbrister. Begränsa åtkomsten tills ansvarig har godkänt återöppning.

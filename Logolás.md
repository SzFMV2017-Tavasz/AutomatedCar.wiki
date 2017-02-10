Módfelett udvariatlan, káros és így kerülendő hibakeresési céllal a kimenetre (`System.out.println`) írni. Ettől még sokan megteszik mondván addig nincs baj, míg nem kerül pusholásra a közös repóba. Csakhogy a kódolás hevében könnyen ott felejthet az ember egy-két ilyet, így célszerű eleve bele sem tenni!

Szerencsére több logger is létezik, amik nem csak a `System.out.println` nem rendeltetés szerű használatát tudják megakadályozni, de bónuszként még egy halom hasznos és kényelmes funkcióval is rendelkeznek. A projektben az [Apache log4j 2.8](https://logging.apache.org/log4j/2.x/)-as verziója került bevezetésre.

## Konfigurálás

A logolási beállítások egyrészt helyzetfüggőek, másrészt a fejlesztő magánügyét képezik, így nem kényszerítjük rá a másikra a kedvenc beállításainkat, így a `log4j2.xml` konfigurációs állomány nincs a git verziókezelő felügyelete alatt.

``` xml

```
A fenti fájl helye a `src/main/resources/` mappában van.

## Szintek

A logolásnak több szintje van attól függően, hogy milyen finomságú részletekre vagyunk kíváncsiak.
ALL, TRACE, DEBUG, INFO, WARN, ERROR, FATAL, OFF
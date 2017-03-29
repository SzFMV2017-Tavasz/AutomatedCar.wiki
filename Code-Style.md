A kód tisztasága, olvashatósága nem csak szemantikai, de szintaktikai értelemben is fontos. Minden nyelvnek megvannak a maga „nyelvtani”, szintaktikai előírásai, amit a fordító be is tartat. Azonban ezen túl megvannak azok az (íratlan) szabályai is, amiket már nem a fordító feladata betartatni.

Ezek olyan kódformázási szabályok, amelyek több szinten lehetnek definiálva. Egyrészt (többé-kevésbé) egyezményesen egy-egy nyelv szintjén, aztán lehetnek vállalati esetleg osztály és projekt szinten is.
Például a [Linux kernelkez tartozó előírások](https://01.org/linuxgraphics/gfx-docs/drm/process/coding-style.html) - többek között - 8 szóköznyi behúzást írnak elő és maximum 80 karakter széles sorokat. A gondolat emögött, hogy maximum három blokk mélységű szerkezet fogadható el, amikor is már a sor 30%-át teszi ki a behúzás. Ennél több behúzás esetén már nem sok hely marad a kódnak.

A Java nyelvhez is van(nak) kódformázási előírás(ok), amelyek egy része teljesen általános. Pl. a csomagnevek kisbetűsek, az osztály nevek mindig nagybetűvel kezdődnek (a fejlesztői környezetek ezt például általánosan számon kérik), a metódusnevek pedig kis betűvel kezdődnek továbbá a szóösszetételeknél nagybetűket használunk pl. `metódusNév`.

A tárgy során használjuk a [Google által összeállított kódformázási előírásokat (Google Java Style Guide)](https://google.github.io/styleguide/javaguide.html). 
Ez persze olyan eseteket is lefed, amelyek a tárgy során nem valószínű, hogy előfordulnak, a behúzás tekintetében pedig személy szerint inkább a 4 karakter szélességet javaslom.

# Statikus program analízis

A statikus analízis során a programkód végrehajtása nelkül, többnyire a forráskód elemzésével - automatizáltan - történik kód hibáinak feltárása.[Wikipédia](https://en.wikipedia.org/wiki/Static_program_analysis)
Ilyen eszköz Java nyelvhez például a nyílt forrású [PMD](https://pmd.github.io/), vagy a [Checkstyle](http://checkstyle.sourceforge.net/).

A PMD parancssori eszköz, amely képes reportot generálni, de elérhető plugin az [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/1137-pmdplugin), a [NetBeans](http://plugins.netbeans.org/plugin/57270/easypmd) és az [Eclipse](https://marketplace.eclipse.org/content/eclipse-pmd) környezetekhez is.
Checkstyle-hoz van [IntelliJ IDEA](https://plugins.jetbrains.com/plugin/1065-checkstyle-idea) plugin, a NetBeans és az Eclipse plugin-ek kissé elavultak.

A fejlesztőeszközök már *külső plugin-ek nélkül is* egyre fejlettebb kódelemző képességeket kapnak, rendelkezik ilyennel az [IntelliJ IDEA](https://www.jetbrains.com/help/idea/2016.3/code-analysis.html), és
a [NetBeans](https://netbeans.org/kb/docs/java/code-inspect.html) is.

A [master repó](https://github.com/SzFMV2017-Tavasz/AutomatedCar) össze lett drótozva a [Codacy-val](https://www.codacy.com/app/pintergreg/AutomatedCar/dashboard) és folyamatosan méri a kód minőségét, valamint egy A-tól F-ig tartó skálán [osztályozza](https://support.codacy.com/hc/en-us/articles/207994765-What-are-the-different-Grades-and-how-are-they-calculated-) is (ahol az A a legjobb).

## Checkstyle szabálylista

- http://checkstyle.sourceforge.net/checks.html

## Javasolt PMD szabálygyűjtemények

- [Basic](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Basic_Rules)
    - általános előírások változók, vezérlési szerkezetek és osztályok, objektumok használatához
- [Braces](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Braces_Rules)
    - Nyitó és záró kapcsos zárójelek nélküli blokkok szűrése, összhangban a [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) ajánlásaival
    - Némiképp szemben a Clean Code ajánlásával, döntés kérdése, hogy melyiket alkalmazzák
    - Magyarázat a (részben) idevágó, elhíresült [Apple goto fail sebezhetőségéről](https://www.dwheeler.com/essays/apple-goto-fail.html)
- [Code Size](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Code_Size_Rules)
    - Kód hosszal kapcsolatos figyelmeztetések: túl hosszú metódus, osztály, stb., a refaktorálás szükségességének tipikus jelei 
- [Design](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Design_Rules)
- [Import Statements](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Import_Statement_Rules)
    - importokra vonatkozó ajánlások, pl. redundáns és nem használt importok megszüntetése
- [Java Logging](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Java_Logging_Rules)
    - logolással kapcsolatos ajánlások, pl. igyeikszik kiszűrni a `System.out.print|println()` logolási célú használatát
- [JUnit](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#JUnit_Rules)
    - Szabályok a JUnit tesztkörnyezethez kapcsolódóan
- [Naming](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Naming_Rules)
    - Nevezéktan betartatása összhangban a [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html) és a Clean Code ajánlásaival
- [Optimization](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Optimization_Rules)
    - Optimalizálás is javaslatok, pl. ciklusban String konkatenálás helyett StringBuilder alkalmazása...
- [Strict Exceptions](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Strict_Exception_Rules)
- String and StringBuffer
    - String-kezelési ajánlások
- [Type Resolution](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Type_Resolution_Rules)
    - LooseCoupling: Implementációs részletek kerülése interféseknél, pl. `Set` használata `HashSet` helyett
    - `import com.foo.*` importok szűrése
- [Unused Code](http://pmd.sourceforge.net/pmd-4.3.0/rules/index.html#Unused_Code_Rules)
    - fel nem használt kódrészek szűrése
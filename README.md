# Firefish – Přehled úroků z investic

### [Otevřít aplikaci online](https://yosefik.github.io/firefish-dane/)

Bezplatná aplikace pro přípravu podkladů k českému daňovému přiznání. Je určena fyzickým osobám, které investují prostřednictvím platformy Firefish mimo rámec podnikání.

Z výpisu investic ve formátu CSV sestaví přehled přijatých úroků za vybraný rok. Výsledek můžete zkontrolovat, upravit a exportovat do Excelu.

[![Ukázkový přehled úroků z investic na Firefish ve čtyřech měnách s možností exportu do Excelu](nahled.png)](https://yosefik.github.io/firefish-dane/)

## Jak začít

Aplikace funguje přímo v prohlížeči bez instalace. Pokud ji chcete nejprve vyzkoušet bez vlastního výpisu, zvolte **Vyzkoušet na ukázkových datech**.

1. Ze svého účtu Firefish stáhněte výpis investic ve formátu CSV. Stačí jeden výpis za všechny roky.
2. V aplikaci klikněte na **Vybrat soubor** a načtěte výpis.
3. Vyberte rok a zkontrolujte přijaté úroky, měnové kurzy a případná upozornění.
4. Klikněte na **Exportovat do Excelu (.xlsx)**.

## Použití bez internetu

V záhlaví aplikace klikněte na **Stáhnout pro offline použití**. Stažený soubor `firefish-offline.html` otevřete v prohlížeči. Výpis můžete načíst, zpracovat a exportovat do Excelu i bez připojení k internetu.

## Co aplikace umí

- Vypočítá úroky z ukončených investic v CZK, EUR, CHF a PLN.
- Přepočítá úroky z cizích měn na koruny pomocí jednotných kurzů Generálního finančního ředitelství (GFŘ). Kurzy můžete zadat i ručně.
- Rozlišuje likvidaci prostřednictvím Firefish a vlastní likvidaci (*Self-liquidation*). Při vlastní likvidaci se investice zahrne do přehledu až po zadání úroku a zaškrtnutí políčka **Zahrnout do přehledu**.
- Umožňuje opravit výši úroku podle skutečně přijaté platby a zrušit ruční úpravy za vybraný rok.

## Soukromí

Výpis se zpracovává přímo ve vašem prohlížeči. Aplikace ho neodesílá na server a neuchovává vaše údaje pro další návštěvu.

Při návštěvě online verze [GitHub Pages z bezpečnostních důvodů zaznamenává IP adresu návštěvníka](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#data-collection).

Exportovaný soubor obsahuje ID investic a případně vaše jméno, pokud ho vyplníte. Čísla účtů ani adresy peněženek se do něj neukládají.

## Před podáním daňového přiznání

Aplikace určuje rok podle data ukončení investice (`Closed at`) a počítá s nulovými výdaji. Zejména na přelomu roku ověřte, zda datum ukončení odpovídá skutečnému přijetí platby. Před použitím exportu zkontrolujte také vynechané investice a ručně zadané kurzy.

Tato nezávislá aplikace není oficiálním produktem platformy Firefish. Přehled slouží jako informativní podklad a nenahrazuje daňové poradenství.

## Hlášení chyb

Chyby a náměty na vylepšení můžete hlásit přes [GitHub Issues](https://github.com/yosefik/firefish-dane/issues). Hlášení jsou veřejná. Nepřikládejte skutečné výpisy investic ani neuvádějte osobní údaje.

## Autorská práva a podmínky používání

© 2026 Yosefik. Všechna práva vyhrazena.

Aplikaci je možné bezplatně používat pro osobní nekomerční účely, a to online i offline.

Bez předchozího souhlasu autora není dovoleno aplikaci ani její upravené verze dále zveřejňovat, distribuovat, prodávat nebo komerčně využívat.

Sdílení odkazu na původní aplikaci je vítáno.

Zákonná oprávnění uživatelů a oprávnění vyplývající z podmínek GitHubu zůstávají nedotčena.

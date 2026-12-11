# LocatorHeal
Gebroken locators automatisch herstellen in Playwright-tests.

Na een nieuwe versie van een website breken de locators van geautomatiseerde tests: ze wijzen naar niets of naar het verkeerde element. LocatorHeal zoekt het juiste element opnieuw met Similo, een methode die eigenschappen van elementen vergelijkt, en meldt een fout als er geen goede match is. Bij twijfelgevallen kijkt het ook naar een verkleinde afbeelding van het element.

Dit project hoort bij een bachelorproef (HOGENT, 2026-2027). Het vergelijkt die regelgebaseerde methode met een methode waarbij een LLM het element kiest, op nauwkeurigheid, uitvoeringstijd en kost per herstel.
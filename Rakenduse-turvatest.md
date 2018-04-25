Sisselogimist ei saanud selle puudumise tõttu testida. 

Testitud SQL injection näitas, et meie rakendus ei allu URL-ile ja tekstikastidesse kirjutatud SQL koodile. Selle asemel et kustutada kogu tabeli sisu salvestati SQL lause andmebaasi ja hiljem kuvati seda lauset, kuid mingit mõju sellel lausel andmebaasile ei olnud. 

Meie koodis pole ühtegi rida SQL koodi, kogu vajalik funktsionaalsus on kirjutatud java ja gradle abil. See tagab teatud turvalisuse.
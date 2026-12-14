# UniMarket

Un marketplace universitario in PHP e MySQL, realizzato con vulnerabilità volute e poi in una versione corretta.

## Contesto

Tesi di laurea triennale, Università di Torino. Studia la sicurezza delle applicazioni web su un'applicazione completa.

## Cosa è stato fatto

Nel marketplace gli studenti pubblicano annunci, si scrivono e gestiscono il profilo; un'area admin gestisce le segnalazioni. Un Security Lab interno documenta i problemi studiati.

Il progetto ha due versioni:

- **UniMarket**: contiene vulnerabilità introdotte di proposito.
- **UniMarketSicuro**: la copia corretta.

Le vulnerabilità sono sei, in cinque categorie della OWASP Top 10:

| Vulnerabilità | Contromisura nella versione corretta |
|---|---|
| SQL Injection | Prepared statement |
| IDOR / Broken Access Control | Controlli su proprietario e ruolo |
| Stored XSS | Escaping dell'output |
| Password in chiaro | Hashing delle password |
| Errori di configurazione e CSRF | Token CSRF |
| Upload di file non sicuro | Controllo di tipo e dimensione dei file |

## Tecnologie

PHP, MySQL/MariaDB, HTML, CSS, XAMPP.

## Limiti

È un progetto accademico pensato per l'uso in locale, non una base pronta per la produzione. La versione vulnerabile non è messa online.

---

Il codice è privato. Scheda del progetto: https://niccolorivera.github.io/progetti/unimarket

# Honeypot SSH conteneurisé

Un faux serveur SSH conçu pour être attaqué, afin d'**observer comment les attaquants se comportent**.

## Ce que j'ai fait

🐳 Déployé le honeypot dans un conteneur **Docker**, isolé du reste de la machine.

🔒 Durci l'environnement avec **AppArmor** et **Seccomp** pour limiter ce que le conteneur peut faire.

📈 Envoyé les journaux dans la pile **ELK** et exploité les résultats dans **Kibana**.

🕵️ Étudié les tentatives de force brute et l'origine des attaquants.

## Outils

`Docker` `ELK Stack` `Kibana` `AppArmor` `Seccomp`

## Ce que j'ai appris

Un piège ne vaut que s'il est lui-même bien protégé. La moitié du travail a été de s'assurer que l'attaquant ne pouvait pas en sortir.

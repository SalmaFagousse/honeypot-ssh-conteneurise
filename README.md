![header](https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,100:ff4fa3&height=140&section=header&text=Honeypot%20SSH&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=40)

![Docker](https://img.shields.io/badge/Docker-ff4fa3?style=flat-square) ![ELK](https://img.shields.io/badge/ELK%20Stack-8b5cf6?style=flat-square) ![Kibana](https://img.shields.io/badge/Kibana-ff4fa3?style=flat-square) ![AppArmor](https://img.shields.io/badge/AppArmor-8b5cf6?style=flat-square) ![Seccomp](https://img.shields.io/badge/Seccomp-ff4fa3?style=flat-square)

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

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:8b5cf6,100:ff4fa3&height=80&section=footer)

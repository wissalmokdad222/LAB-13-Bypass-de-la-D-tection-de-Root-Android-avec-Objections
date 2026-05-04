# LAB-13-Bypass-de-la-D-tection-de-Root-Android-avec-Objections
## Étape 1 — Installer Objection et Frida côté PC
![](https://github.com/user-attachments/assets/b8683d28-aef3-4811-8182-d0d31a08d10e)
![](https://github.com/user-attachments/assets/534251c9-1fbf-4182-ae36-1a7d5a84dc65)
![](https://github.com/user-attachments/assets/b506f55f-cdef-4d95-bc7a-15d589a64721)
![](https://github.com/user-attachments/assets/7c230d07-e269-43ef-84dd-5ce5112472b4)
## Étape 2 — Préparer l’appareil et démarrer frida-server
![](https://github.com/user-attachments/assets/a67a9857-ef39-4c57-ad5b-8e0e62390f3b)
![](https://github.com/user-attachments/assets/60ce9960-4666-49c8-8390-4440e81a0f1e)
![](https://github.com/user-attachments/assets/e74acdd8-be0a-4d0f-9312-85fbf5dc30d8)
![](https://github.com/user-attachments/assets/e7edca9a-ccb3-48a1-b221-f58db4ee763d)
![](https://github.com/user-attachments/assets/23760fff-ec33-4857-886e-026d5cf2bc77)
![](https://github.com/user-attachments/assets/3d08cd6c-6583-44b1-bf5d-90282d681ccb)
## Étape 3 — Démarrer Objection sur l’app cible
![](https://github.com/user-attachments/assets/a6ea853c-8407-4783-8a84-dbd21613c7a1)
## Étape 4 — Que fait android root disable ?
Objection utilise des hooks Frida pour modifier le comportement de l’application et masquer le root.
Il peut simuler un appareil “normal” en changeant des valeurs système, bloquer la détection de fichiers ou commandes liés au root (comme `su`),
et forcer certaines bibliothèques de sécurité (ex. RootBeer) à indiquer que l’appareil n’est pas rooté.
## Étape 5 — Valider le bypass
![](https://github.com/user-attachments/assets/cc4d7fdb-b80c-4634-9f20-b78b1b99c6aa)
![](https://github.com/user-attachments/assets/6cf433a3-7582-4359-83fa-a751f8a23da5)
## Étape 6 — Automatiser: injection au démarrage avec plusieurs commandes
![](https://github.com/user-attachments/assets/25dcc1d1-0b2b-423f-8595-4171a3ec298e)

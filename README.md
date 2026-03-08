# Analyse du trafic Android avec Burp Suite

##  Objectif du laboratoire

L’objectif de ce laboratoire est d’analyser le trafic réseau généré par un **Android Emulator** en utilisant **Burp Suite Community Edition** comme proxy HTTP.

Ce laboratoire permet de comprendre :

* Comment fonctionne un **proxy d’analyse**
* Comment **capturer des requêtes HTTP**
* Comment **analyser les en-têtes et les réponses**
* Le **principe des certificats CA pour HTTPS**

L’expérience est réalisée dans **un environnement de laboratoire contrôlé**.

---

#  Environnement du laboratoire

## Outils utilisés

* **Burp Suite Community Edition**
* **Android Studio Emulator**
* **Navigateur Android**
* **Machine hôte Windows**

## Configuration réseau

| Élément         | Valeur          |
| --------------- | --------------- |
| Machine hôte    | Windows         |
| Adresse IP hôte | 192.168.100.208 |
| Proxy Emulator  | 10.0.2.2        |
| Port proxy      | 8080            |

---

#  Étape 1 — Lancer Burp Suite

Démarrer **Burp Suite Community Edition**.

Créer un projet temporaire :

```
Temporary Project → Use Burp Defaults
```

Ensuite aller dans :

```
Proxy → Intercept
```

Vérifier que :

```
Intercept is OFF
```

<img width="560" height="270" alt="1" src="https://github.com/user-attachments/assets/0928327d-fc78-4d50-a7ca-958178245832" />


---

#  Étape 2 — Configurer le Proxy Listener

Burp doit écouter les requêtes réseau provenant de l’émulateur.

Aller dans :

```
Proxy → Settings → Proxy Listeners
```

Modifier le listener avec les paramètres suivants :

```
Bind to port : 8080
Bind to address : All interfaces
```

Cela permet à l’émulateur Android de communiquer avec Burp.

<img width="495" height="331" alt="2" src="https://github.com/user-attachments/assets/4b0c5195-8ebf-4924-9e67-0584a6ecf1ef" />


---

#  Étape 3 — Identifier l’adresse IP de la machine hôte

Dans l’invite de commande Windows, exécuter :

```
ipconfig
```

Résultat observé :

```
IPv4 Address : 192.168.100.208
```

Cette adresse correspond au réseau utilisé dans le laboratoire.

<img width="1473" height="728" alt="3" src="https://github.com/user-attachments/assets/a3313e46-1f8f-45d1-8584-638c4d1b6be0" />


---

#  Étape 4 — Configurer le proxy dans l’Android Emulator

Dans l’émulateur Android :

```
Settings → Network & Internet → Wi-Fi
```

Modifier la configuration du réseau.

Configuration utilisée :

```
Proxy : Manual
Proxy hostname : 10.0.2.2
Proxy port : 8080
```

Cela force l’émulateur à envoyer tout son trafic via Burp Suite.

<img width="226" height="446" alt="4" src="https://github.com/user-attachments/assets/8c0a8611-aed8-4e90-9540-cfdfbb5c3adb" />


---

# Étape 5 — Vérifier la capture du trafic HTTP

Dans le navigateur de l’émulateur Android, ouvrir :

```
http://example.com
```

Puis dans Burp :

```
Proxy → HTTP history
```

Les requêtes HTTP apparaissent dans l’historique.

<img width="190" height="431" alt="5" src="https://github.com/user-attachments/assets/b999564f-181a-4ae0-970a-89dbe46ed043" />
<img width="212" height="443" alt="Screenshot 2026-03-08 142044" src="https://github.com/user-attachments/assets/096d4e1b-9254-4e5f-99c2-c6ce213f266e" />


---

# Étape 6 — Analyse d’une requête HTTP

Sélectionner une requête dans **HTTP history**.

Exemple observé :

```
GET /generate_204 HTTP/1.1
Host: play.googleapis.com
User-Agent: Mozilla/5.0
Connection: keep-alive
```

Réponse serveur :

```
HTTP/1.1 204 No Content
```

Informations observées :

* méthode HTTP
* URL
* en-têtes HTTP
* type de réponse

<img width="1598" height="1322" alt="Screenshot 2026-03-08 141745" src="https://github.com/user-attachments/assets/75801b1c-5542-4caf-920c-4d1b931a0a18" />


---

#  Étape 7 — Démonstration de l’interception

Activer l’interception :

```
Proxy → Intercept → ON
```

Actualiser une page dans l’émulateur.

Burp intercepte la requête avant qu’elle soit envoyée au serveur.

Exemple :

```
GET / HTTP/1.1
Host: example.com
```

Cliquer sur :

```
Forward
```

pour envoyer la requête.



---

#  Étape 8 — Principe du certificat CA (HTTPS)

Le protocole **HTTPS chiffre les communications**.

Pour analyser HTTPS dans un laboratoire, Burp fournit un **certificat CA**.

Dans le navigateur de l’émulateur :

```
http://10.0.2.2:8080
```

Télécharger le certificat :

```
cacert.der
```

Android affiche ensuite les options d’installation :

* certificat CA
* certificat VPN
* certificat Wi-Fi

### Capture d’écran
<img width="572" height="1174" alt="Screenshot 2026-03-08 142404" src="https://github.com/user-attachments/assets/35f4b785-6b31-4523-9398-406604866d0f" /> 
<img width="572" height="1174" alt="Screenshot 2026-03-08 142404" src="https://github.com/user-attachments/assets/35f4b785-6b31-4523-9398-406604866d0f" /> 



---

#  Étape 9 — Mini rapport d’audit

## Données observées

Burp Suite a capturé plusieurs requêtes HTTP provenant de l’émulateur Android.

Exemple :

```
GET /generate_204 HTTP/1.1
Host: play.googleapis.com
```

Réponse :

```
HTTP/1.1 204 No Content
```

---

## Analyse

Le proxy permet d’observer :

* les en-têtes HTTP
* l’URL
* le User-Agent
* le code de réponse

Si des données sensibles étaient transmises en HTTP, elles pourraient être interceptées.

---

## Recommandations de sécurité

Pour améliorer la sécurité :

* utiliser **HTTPS**
* éviter les données sensibles dans l’URL
* sécuriser les cookies
* utiliser des en-têtes HTTP de sécurité

---

#  Points de validation

| Vérification            | Statut |
| ----------------------- | ------ |
| Capture HTTP dans Burp  | ✔      |
| Proxy listener actif    | ✔      |
| Proxy Android configuré | ✔      |
| Interception testée     | ✔      |
| Mini rapport rédigé     | ✔      |

---


Ce laboratoire a permis de comprendre comment un **proxy d’analyse comme Burp Suite** peut intercepter et analyser le trafic réseau d’un appareil mobile.

Il démontre également l’importance du protocole **HTTPS** pour protéger les communications réseau contre l’interception.

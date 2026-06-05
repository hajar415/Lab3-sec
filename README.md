# Lab3-sec
# LAB 3 — Observation du trafic HTTP(S) Android avec Burp Suite

## 1. Périmètre

- **Appareil** : Samsung Galaxy S22 (appareil physique, connexion USB)
- **Cible** : `http://testphp.vulnweb.com` (site de test autorisé, conçu pour les exercices de sécurité)
- **Outil** : Burp Suite Community Edition v2026.4.3
- **Date** : 25 mai 2026

---

## 2. Configuration

| Paramètre | Valeur |
|---|---|
| Version Burp | Community Edition v2026.4.3 |
| Port proxy | 8080 |
| Interface d'écoute | All interfaces (`*:8080`) |
| Proxy S22 | Manuel — IP hôte : 192.168.x.x / Port : 8080 |

---

## 3. Preuves

### Étape 1 — Proxy listener Burp actif (All interfaces)

Le listener Burp est configuré sur `*:8080`, ce qui signifie qu'il écoute sur toutes les interfaces réseau disponibles. La colonne "Running" est cochée, confirmant que le proxy est actif et prêt à recevoir le trafic du S22.

<img width="1561" height="556" alt="img1" src="https://github.com/user-attachments/assets/aee72354-4196-40fc-b212-aa4df42e4115" />


---

### Étape 2 — Trafic intercepté sur le S22

Le navigateur Chrome du S22 affiche un message d'erreur Burp Suite lors de la navigation vers `testphp.vulnweb.com`. Ce comportement confirme que le proxy est bien actif et que le trafic du téléphone passe correctement par Burp avant d'atteindre le serveur cible.

<img width="382" height="823" alt="img2" src="https://github.com/user-attachments/assets/8933941c-0bc2-45a1-a88e-f36fa899c1c4" />

---

### Étape 3 — Requête capturée dans HTTP History

L'onglet HTTP History de Burp montre une requête `GET /` vers `http://testphp.vulnweb.com`. Cela confirme que la chaîne de capture fonctionne : S22 → proxy Burp → serveur cible.

<img width="997" height="526" alt="img3" src="https://github.com/user-attachments/assets/0d3e459e-5e5b-4788-8425-9a646dbd7f58" />

---

### Étape 4 — Analyse détaillée de la requête (onglet Raw + Inspector)

La requête brute révèle l'ensemble des headers envoyés par le S22 en clair :

```
GET / HTTP/1.1
Host: testphp.vulnweb.com
Upgrade-Insecure-Requests: 1
User-Agent: Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/134.0.0.0 Mobile Safari/537.36
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,...
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Connection: keep-alive
```

Le panneau Inspector décompose ces 7 headers de façon structurée, confirmant leur lisibilité totale via le proxy.

<img width="1155" height="621" alt="img4" src="https://github.com/user-attachments/assets/3148191b-c24c-4778-bab9-bebcd69a227c" />

---

### Étape 5 — Interception active (mode pause)

L'interception est activée ("Intercept on"). Burp bloque deux requêtes HTTP en attente : une vers `connectivitycheck.gstatic.com` et une vers `www.google.com/gen_204`. Ces requêtes sont générées automatiquement par Android pour vérifier la connectivité. Après observation, le bouton "Forward" est utilisé pour les laisser passer, puis l'interception est désactivée.

<img width="1374" height="535" alt="img5" src="https://github.com/user-attachments/assets/a34e7af8-9d4a-49db-853a-eb4fcccf42ac" />

---

## 4. Observations

- **Le trafic HTTP transite entièrement en clair** : l'URL complète, la méthode, tous les headers et les éventuels paramètres sont lisibles dans Burp sans aucun déchiffrement.
- **Le User-Agent révèle des informations sur l'appareil** : version Android (Android 10), modèle générique (K), version Chrome (134.0.0.0). Ces informations peuvent être exploitées pour cibler des attaques spécifiques à une version.
- **Le header `Upgrade-Insecure-Requests: 1`** indique que le navigateur préfèrerait du HTTPS, mais accepte quand même du HTTP — confirmant que la connexion non chiffrée est établie.
- **Aucun cookie** n'est présent dans cette requête initiale, mais ils apparaîtraient en clair dans les requêtes suivantes s'il y en avait.
- **Android génère du trafic de fond** (connectivity checks vers Google/gstatic) qui est également intercepté, montrant que le proxy capture tout le trafic HTTP de l'appareil, pas seulement le navigateur.

---

## 5. Note sur HTTPS

Lors de la navigation en `https://` avec le proxy actif, le navigateur affiche une erreur de certificat. Burp génère un certificat CA auto-signé que le navigateur rejette par défaut, car il ne figure pas dans les autorités de confiance du système.

Pour permettre l'interception HTTPS en lab, il faudrait installer le certificat CA de Burp dans les trusted CAs de l'appareil. **Cela n'a pas été fait dans ce lab** car :
1. Le téléphone utilisé est un appareil personnel (Samsung S22).
2. L'installation du cert CA permettrait à Burp de lire tout le trafic chiffré (banque, mots de passe, tokens).
3. Android affiche une bannière d'avertissement permanente tant que le certificat est installé.

Cette partie est documentée uniquement en théorie, conformément aux règles de sécurité du lab.

---

## 6. Recommandations défensives

- **Ne jamais passer de données sensibles dans les URLs** : elles sont visibles dans les logs serveur, l'historique du navigateur, et interceptables en clair comme démontré ici.
- **Sécuriser les cookies** : utiliser les attributs `Secure` (transmission uniquement en HTTPS), `HttpOnly` (inaccessible au JavaScript), et `SameSite=Strict` côté serveur.
- **Utiliser HTTPS avec certificate pinning** dans les applications Android : cela empêche l'interception même si un certificat CA malveillant est installé sur l'appareil.
- **Minimiser les informations exposées dans le User-Agent** : éviter de révéler la version exacte de l'OS et du navigateur.
- **Vérifier le trafic de fond des applications** : comme observé, Android génère des requêtes automatiques qui peuvent exposer des informations sur l'appareil.

---

## 7. Nettoyage effectué

- ✅ Proxy désactivé sur le S22 (remis sur "Aucun" dans les paramètres Wi-Fi)
- ✅ Aucun certificat CA de lab installé sur l'appareil
- ✅ Projet Burp fermé sans sauvegarde
- ✅ Débogage USB désactivé après le lab

# orders-pipeline

<!-- TP1 : complétez chaque section en répondant à la question posée. -->

## 1. Objectif et responsable
<!-- Que fait ce pipeline, en une phrase ? Qui contacter en cas de problème ? -->
Dans le pipeline orders-pipeline, une API reçoit des commandes et un job Spark qui applique les mêmes règles qualité à un fichier d'historique. 
En cas de problème, contacter l'administrateur.  

## 2. Sources, destinations, fréquence
<!-- D'où viennent les données ? Où vont-elles ? À quel rythme ? -->
Le pipeline suit l'architecture suivante : 
```mermaid
flowchart LR
  C[Clients] -->|POST /orders| A[API]
  A -->|commandes valides| S[(Stockage)]
  A -->|journaux JSON| L[Logs]
```


## 3. Contrat de données et règles qualité
<!-- Quels champs sont attendus ? Pourquoi une commande est-elle rejetée ? Renvoyer vers docs/index.md -->
Les champs attendus sont : 
| Champ |
| ----- |
|order_id|
|customer_id|
|currency|
|sku|
|qty|
|unit_price|

Une commande peut-être rejetée pour l'une des raisons suivantes : 
- La commande ne contient aucune ligne
- La quantité est inférieur à 1 ou le prix est inférieur à 0
- La devise n'est pas acceptée

## 4. Lancer, tester, déployer
<!-- Quelles commandes pour démarrer l'API, lancer les tests, construire la documentation ? -->
Pour démarrer l'API, suivez ces étapes : 
- Démarrer l'API : 
Dans votre terminal, tapez : ```uvicorn app.main:app --reload```

- Tester l'API : Ouvrir votre navigateur et tapez : http://127.0.0.1:8000/docs

  - Vérifier sa santé : Dans le même navigateur, tapez : http://127.0.0.1:8000/health ou depuis votre terminal tapez : ```curl http://localhost:8000/health```
  Résultat attendu : ```{"status":"ok","paused":false}```

- Construire la documentation 
Dans votre terminal, tapez : ```mkdocs serve -a 0.0.0.0:8001```
    - Test : Dans votre navigateur, tapez : http://0.0.0.0:8001/
    - Pour arrêter le serveur : Ctrl + C

## 5. Exploitation
Pour plus de détails, consultez l'[architecture du projet](docs/architecture.md)

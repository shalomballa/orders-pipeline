# Architecture

```mermaid
flowchart LR
  C[Clients] -->|POST /orders| A[API]
  A -->|commandes valides| S[(Stockage)]
  A -->|journaux JSON| L[Logs]
```

## Exploitation
<!-- TP1 : démarrer l'API, vérifier sa santé, que faire si elle répond 503 (pipeline en pause). -->
- Démarrer l'API : 
Dans votre terminal, tapez : ```uvicorn app.main:app --reload```
  - Tester l'API : Ouvrir votre navigateur et tapez : http://127.0.0.1:8000/docs

  - Vérifier sa santé : Dans le même navigateur, tapez : http://127.0.0.1:8000/health ou depuis votre terminal tapez : ```curl http://localhost:8000/health```
  Résultat attendu : ```{"status":"ok","paused":false}```

- Si vous avez une réponse 503 cela signifie que le pipeline est en pause. Allez dans l'API (http://127.0.0.1:8000/docs), puis : 
```POST /admin/pause/{state} -> Try it out -> false -> Execute```
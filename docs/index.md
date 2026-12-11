# orders-pipeline

<!-- TP1 : complétez chaque section à partir du code (app/main.py, app/transform.py) et de Swagger (/docs). -->

## Contrat de données
<!-- Tableau : champ, type, règle. Source : classes OrderIn et Item dans app/main.py -->
| Champ | Type | Règle |
| ----- | ---- | ----- |
|order_id|String|ORD-1001|
|customer_id|String|CUST-42|
|currency|String|EUR|
|sku|String|SKU-001|
|qty|Int|2|
|unit_price|Float|19.9|

## Exemple de requête
<!-- Commande curl d'une commande valide. Source : Swagger, POST /orders, "Try it out" -->
```curl -X 'POST' \
  'https://ominous-space-goggles-7q64v96xv5r2p7gp-8000.app.github.dev/orders' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "order_id": "ORD-1001",
  "customer_id": "CUST-42",
  "currency": "EUR",
  "items": [
    {
      "sku": "SKU-001",
      "qty": 2,
      "unit_price": 19.9
    }
  ]
}'
```

## Réponses
<!-- Codes 201, 422, 503 et leur signification. Source : fonction ingest() dans app/main.py -->
- 201 : Commande valide, completée avec succès
- 422 : Une commande invalide est rejetée
- 503 : Pipeline en pause, la commande est rejetée

## Règles de rejet
<!-- Une ligne par règle. Source : fonction clean_order() dans app/transform.py -->
- Règle 1 : Une commande contient au moins une ligne
- Règle 2 : Chaque ligne a une quantité positive et un prix positif ou nul
- Règle 3 : La devise fait partie des devises accpetées

<!-- wiki-page: Example-14-ecommerce-catalog | source: examples/14_ecommerce_catalog/README.md | source_class: secondary | source_weight: 60 | generated: 2026-09-23T14:02:04Z | themisdb: 1.9.0-beta -->
> **Navigation:** [[Home|Home]] > Examples

> **Build:** `cmake --preset linux-ninja-release && cmake --build --preset linux-ninja-release`

# E-Commerce Produktkatalog - Multi-Model Showcase mit ThemisDB

## 📝 Übersicht

Der E-Commerce Produktkatalog demonstriert Multi-Model Features von ThemisDB. Sie lernen:
- Produktverwaltung mit Varianten
- Graph-basierte Produktempfehlungen
- Vector Search für ähnliche Produkte
- Bewertungen und Reviews
- Inventory-Integration
- Preishistorie mit Time-Series

## ✨ Features

- ✅ **Produktkatalog** - Mit Varianten (Größe, Farbe)
- ✅ **Shopping Cart** - Warenkorb-Simulation
- ✅ **Empfehlungen** - "Kunden kauften auch..."
- ✅ **Ähnliche Produkte** - Vector Search
- ✅ **Reviews** - Bewertungen und Kommentare
- ✅ **Preishistorie** - Preisentwicklung über Zeit
- ✅ **Inventory** - Bestandsverwaltung
- ✅ **Suche** - Volltext und Filter

## 📊 Datenmodell

### Product

```json
{
  "id": "prod_uuid",
  "name": "T-Shirt Classic",
  "description": "Hochwertiges Baumwoll-T-Shirt",
  "category": "Bekleidung",
  "brand": "FashionBrand",
  "base_price": 29.99,
  "current_price": 24.99,
  "variants": [
    {"sku": "TS-BLK-M", "color": "Schwarz", "size": "M", "stock": 15},
    {"sku": "TS-BLK-L", "color": "Schwarz", "size": "L", "stock": 8}
  ],
  "tags": ["casual", "basic", "unisex"],
  "rating": 4.5,
  "review_count": 127
}
```

## 🛠️ ThemisDB Features

- **Relational** für Produkte und Varianten
- **Graph** für Empfehlungen
- **Vector Search** für Ähnlichkeit
- **Time-Series** für Preishistorie

## 🔗 Navigation

- ⬅️ [13 - Recipe Manager](../13_recipe_manager/)
- ➡️ [15 - Event Management](../15_event_management/)
- 🏠 [Übersicht](https://github.com/makr-code/ThemisDB/blob/develop/examples/README.md)

---

**Status**: Ready | **Letzte Aktualisierung**: 2025-12-22


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)

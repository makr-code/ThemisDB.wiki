<!-- wiki-page: Example-06-graph-social-network | source: examples/06_graph_social_network/README.md | source_class: secondary | source_weight: 60 | generated: 2026-09-28T05:20:03Z | themisdb: 1.9.0-beta -->
> **Navigation:** [[Home|Home]] > Examples

> **Build:** `cmake --preset linux-ninja-release && cmake --build --preset linux-ninja-release`

# Soziales Netzwerk - Graph-Visualisierung

## 📝 Übersicht

Soziales Netzwerk mit Freundschafts-Graphen, Community-Erkennung und interaktiver Visualisierung. Zeigt Graph-Features von ThemisDB.

## ✨ Features

- ✅ **Benutzerprofile** - Name, Bio, Interessen
- ✅ **Freundschaften** - Bidirektionale Beziehungen
- ✅ **Graph-Traversierung** - Freunde von Freunden (FoF)
- ✅ **Kürzeste Pfade** - Verbindung zwischen zwei Personen
- ✅ **Community-Erkennung** - Automatische Gruppen-Findung
- ✅ **Empfehlungs-Algorithmus** - Freunde vorschlagen
- ✅ **Interaktive Visualisierung** - NetworkX Integration

## 📊 Datenmodell

### Benutzer (Node)
```python
{
    "id": "user_uuid",
    "name": "Max Mustermann",
    "bio": "Software Engineer",
    "interests": ["Python", "Databases", "AI"],
    "location": "Berlin",
    "joined": "2025-01-15"
}
```

### Freundschaft (Edge)
```python
{
    "from": "user1_uuid",
    "to": "user2_uuid",
    "relationship": "friend",
    "since": "2025-03-20",
    "strength": 0.85  # 0-1, basierend auf Interaktionen
}
```

## 🔧 Verwendung

```bash
cd examples/06_graph_social_network
pip install -r requirements.txt
python main.py
```

Siehe [HOW_TO.md](https://github.com/makr-code/ThemisDB/blob/develop/examples/06_graph_social_network/HOW_TO.md) und [GRAPH_THEORY.md](https://github.com/makr-code/ThemisDB/blob/develop/examples/06_graph_social_network/GRAPH_THEORY.md).

## 📚 Was Sie lernen

- **Graph Model** - Knoten und Kanten
- **BFS/DFS** - Graph-Traversierungs-Algorithmen
- **Dijkstra** - Kürzeste Pfade
- **Community Detection** - Louvain-Algorithmus
- **NetworkX** - Graph-Visualisierung
- **AQL Graph Queries** - Graph-spezifische Queries

---

**Status**: Geplant


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)

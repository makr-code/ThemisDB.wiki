<!-- wiki-page: Example-17-crm | source: examples/17_crm/README.md | source_class: secondary | source_weight: 60 | generated: 2026-09-28T05:20:03Z | themisdb: 1.9.0-beta -->
> **Navigation:** [[Home|Home]] > Examples

> **Build:** `cmake --preset linux-ninja-release && cmake --build --preset linux-ninja-release`

# CRM - Customer Relationship Management mit ThemisDB

## 📝 Übersicht

Das CRM-System demonstriert Customer Relationship Management mit ThemisDB. Sie lernen:
- Kundenverwaltung mit Kontakthistorie
- Lead-Scoring und Qualification
- Sales-Pipeline Visualisierung
- Activity Timeline
- Email/Call-Logging
- Reporting und Analytics

## ✨ Features

- ✅ **Kundenverwaltung** - Vollständige Kundenprofile
- ✅ **Lead-Management** - Scoring und Qualification
- ✅ **Sales-Pipeline** - Opportunity-Tracking
- ✅ **Activity-Timeline** - Alle Interaktionen
- ✅ **Communication-Log** - Emails, Calls, Meetings
- ✅ **Reporting** - Sales-Analytics
- ✅ **Forecasting** - Revenue-Prognosen
- ✅ **Integration** - Email und Kalender

## 📊 Datenmodell

### Customer

```json
{
  "id": "customer_uuid",
  "name": "Acme Corporation",
  "type": "enterprise",
  "industry": "Technology",
  "revenue": 5000000,
  "employees": 250,
  "contact_person": "Jane Smith",
  "email": "jane@acme.com",
  "phone": "+49 30 12345678",
  "status": "active",
  "lead_score": 85,
  "lifetime_value": 125000,
  "created_at": "2024-01-15"
}
```

### Lead

```json
{
  "id": "lead_uuid",
  "customer_id": "customer_uuid",
  "title": "Q1 2025 Enterprise License",
  "value": 50000,
  "stage": "negotiation",
  "probability": 75,
  "expected_close": "2025-01-31",
  "assigned_to": "sales.rep",
  "source": "website"
}
```

## 🛠️ ThemisDB Features

- **Relational** für Kunden und Leads
- **Time-Series** für Activities
- **Analytics** für Reporting

## 🔗 Navigation

- ⬅️ [16 - Kanban Board](../16_kanban_board/)
- ➡️ [18 - Real-Time Chat](../18_realtime_chat/)
- 🏠 [Übersicht](https://github.com/makr-code/ThemisDB/blob/develop/examples/README.md)

---

**Status**: Ready | **Letzte Aktualisierung**: 2025-12-22


---

_ThemisDB 1.9.0-beta_ · [[Home]] · [[Module-Index]] · [GitHub](https://github.com/makr-code/ThemisDB) · [Issues](https://github.com/makr-code/ThemisDB/issues)

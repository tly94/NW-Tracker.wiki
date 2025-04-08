# 📄 Data Model Design – `Your_Object_API_Name__c`

## 🧱 Object Name
**Label:** Your Object Label  
**API Name:** `Your_Object_API_Name__c`

---

## 🎯 Purpose
_A short summary of what this object represents and why it exists._

> Example:  
> Stores individual financial assets linked to a snapshot for tracking personal net worth.

---

## 🧩 Key Use Cases
- Describe how this object is used in the application.
- List 2–4 real functions it supports.

---

## 📐 Fields

| Field API Name | Label | Type | Required | Description |
|----------------|-------|------|----------|-------------|
| Name | Asset Name | Text | ✅ | Name of the asset |
| Value__c | Value | Currency (2) | ✅ | Value in AUD |
| Type__c | Type | Picklist | ✅ | Asset type: Super, Property, etc. |
| Snapshot__c | Snapshot | Lookup (`Net_Worth_Snapshot__c`) | ✅ | Related snapshot |
| Notes__c | Notes | Long Text | ❌ | Optional notes or context |

---

## 🔗 Relationships

| Object | Relationship | Type | Description |
|--------|--------------|------|-------------|
| `Net_Worth_Snapshot__c` | Snapshot__c | Lookup | Each asset links to one snapshot |
| (Optional) `User` | OwnerId | Lookup | Record owner |

---

## 🧠 Business Rules

- `Value__c` must be greater than 0
- Must have a valid `Type__c` from picklist
- Each asset must belong to a snapshot

---

## ✅ Validation Rules

| Rule Name | Description |
|-----------|-------------|
| Positive_Value | Value must be greater than 0 |
| Require_Type | Type is required |

---

## ⚙️ Used In

- **OmniScripts**: Snapshot Entry Flow
- **FlexCards**: Net Worth Summary Card, Asset Breakdown Card
- **DataRaptors**: Asset Create, Asset Retrieve

---

## 💡 Future Enhancements

- Auto-categorise assets using NLP
- Add external account link field
- Track historical performance (growth, yield)

---

## 📦 Example Record

| Field | Value |
|-------|-------|
| Name | "ING High Interest Account" |
| Value | $12,000 |
| Type | "Cash" |
| Snapshot | April 2025 |
| Notes | Online savings account |

---


# Digitaler Anhang zur Bachelorarbeit

**Entwicklung eines KI-gestützten Assistenzsystems für das Requirements Engineering: Eine vergleichende Analyse von Prompting-, RAG- und Multi-Agent-Ansätzen**

Verfasser: Marco Barden | Matrikelnummer: 32106038  
Studiengang: B.Sc. Softwareentwicklung | IU Internationale Hochschule  
Betreuungsperson: Prof. Dr.-Ing. Paul Libbrecht  

---

## Zweck dieses Repositorys

Dieses Repository dient als digitaler Anhang zur oben genannten Bachelorarbeit. Es enthält sämtliche Artefakte, die für die Nachvollziehbarkeit und Reproduzierbarkeit der durchgeführten Forschung erforderlich sind, jedoch aufgrund ihres Umfangs oder Formats nicht direkt in den Fließtext der Arbeit integriert werden konnten.

Die Inhalte gliedern sich in zwei Kategorien: die Testdaten und Bewertungsergebnisse der empirischen Evaluation sowie die exportierten Workflow-Definitionen des entwickelten Assistenzsystems „Requirements Assist".

---

## Inhaltsübersicht

### Testdaten und Bewertungsergebnisse

| Datei | Beschreibung |
|---|---|
| `Testdaten_und_Bewertung.xlsx` | Vollständige Dokumentation aller 72 Testdurchläufe (4 Iterationen × 6 Testfälle × 3 Wiederholungen) inklusive der quantitativen Metriken (Token-Verbrauch, Workflow-Dauer, Interaktionsschleifen) sowie der qualitativen Bewertungsergebnisse (Syntax-Qualität, fachliche Qualität, Quellen-Präzision, Halluzinationsklassifikation). Die Bewertung wurde mittels eines LLM-as-a-Judge-Ansatzes durchgeführt und anschließend manuell validiert. |

### Workflow-Exporte (n8n)

Die folgenden JSON-Dateien enthalten die vollständigen Workflow-Definitionen der vier Iterationsstufen des Assistenzsystems, exportiert aus der Orchestrierungsplattform n8n. Sie ermöglichen den Import und die Reproduktion der Systemarchitektur in einer eigenen n8n-Instanz.

| Datei | Iteration | Beschreibung |
|---|---|---|
| `iteration_1_naiver_agent.json` | 1 – Naiver Agent | Basis-Workflow mit Chat-Trigger, LLM-Anbindung (gpt-4.1-mini), Human-in-the-Loop-Freigabe und Jira-Integration (vgl. Kapitel 4.3.1). |
| `iteration_2_prompt_engineering.json` | 2 – Prompt Engineering | Erweiterung um ReAct-Pattern, Persona-Prompting, Chain-of-Thought-Instruktionen und autonomen Tool-Zugriff auf Jira (vgl. Kapitel 4.3.2). |
| `iteration_3_rag.json` | 3 – RAG | Integration der Retrieval-Augmented Generation mit Pinecone-Vektordatenbank und Agentic-RAG-Architektur (vgl. Kapitel 4.3.3). |
| `iteration_3_rag_ingestion.json` | 3 – RAG (Datenpipeline) | Separater Upload-Workflow für die Vektorisierung und Persistierung der Gematik-Spezifikationen in Pinecone (vgl. Kapitel 4.3.3). |
| `iteration_4_multi_agent.json` | 4 – Multi-Agent | Hierarchisches Supervisor-Worker-System mit spezialisierten Sub-Agenten (Requirement Analyst, Compliance Officer, Jira Admin) (vgl. Kapitel 4.3.4). |

---

## Hinweise zur Nutzung

### Voraussetzungen für den Workflow-Import

Für die Reproduktion der Workflows wird eine laufende n8n-Instanz (Self-Hosted oder Cloud) benötigt. Zusätzlich sind folgende externe Dienste und API-Schlüssel erforderlich:

- **OpenAI API** – Zugang zum Sprachmodell gpt-4.1-mini sowie zu den Embedding-Modellen
- **Atlassian Jira Cloud** – Projekt mit konfigurierter API-Berechtigung
- **Pinecone** – Vektordatenbank-Account mit aktivem Index (nur für Iteration 3 und 4)
- **Google Drive** – Für den Ingestion-Workflow der RAG-Datenpipeline (optional)

Die API-Credentials müssen nach dem Import der JSON-Dateien in n8n unter den jeweiligen Credential-Knoten hinterlegt werden, da diese aus Sicherheitsgründen nicht im Export enthalten sind.

### Testdaten

Die Excel-Datei kann mit Microsoft Excel oder kompatiblen Programmen (LibreOffice Calc, Google Sheets) geöffnet werden. Die Struktur der Arbeitsblätter und die verwendeten Bewertungskriterien sind in Kapitel 5.1 und 5.2 der Bachelorarbeit dokumentiert.

---

## Bezug zur Bachelorarbeit

| Anhang | Referenz in der Arbeit |
|---|---|
| Testdaten und Bewertungsergebnisse | Kapitel 5 (Evaluierung & Messung) |
| Workflow-Export Iteration 1 | Kapitel 4.3.1 |
| Workflow-Export Iteration 2 | Kapitel 4.3.2 |
| Workflow-Exporte Iteration 3 | Kapitel 4.3.3 |
| Workflow-Export Iteration 4 | Kapitel 4.3.4 |

---

## Lizenz und Nutzungsbedingungen

Die Inhalte dieses Repositorys sind Bestandteil einer akademischen Abschlussarbeit an der IU Internationalen Hochschule. Eine Weiterverwendung oder Veröffentlichung, auch auszugsweise, bedarf der ausdrücklichen Zustimmung des Verfassers.

---

*Bei Fragen zu den Inhalten dieses Repositorys wenden Sie sich bitte an den Verfasser über die IU-Hochschul-E-Mail-Adresse.*
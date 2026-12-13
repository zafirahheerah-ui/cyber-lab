# 🕸️ Knowledge Graph Schema

## 📌 1. Overview

The Human-in-the-Loop CTI Annotation Studio uses a STIX 2.1-inspired schema to organise extracted Cyber Threat Intelligence (CTI) into a structured knowledge graph.

The schema defines the types of cybersecurity entities and relationships that can be represented in the graph. It provides a consistent structure for connecting information extracted from CTI documents.

The knowledge graph is stored in Neo4j and contains claims that have been accepted through the human review process.

An example of how a single document is represented in the knowledge graph. Each document has its own corresponding knowledge graph representation.

<img width="1677" height="938" alt="b21d6a2d-dfe7-4955-9855-ce052c02ce86" src="https://github.com/user-attachments/assets/8bdc9db4-c8de-40b3-9ce2-778ea30fdb44" />


## 🧩 2. Entity Types

Entities represent the main cybersecurity objects identified in CTI documents. Each entity is represented as a node in the knowledge graph.

The project supports eight entity types:

| Entity Type | Description | Example |
|---|---|---|
| `threat_actor` | An individual or group involved in cyber activities. | APT29 |
| `malware` | Malicious software designed to compromise or harm systems. | Ransomware |
| `tool` | Software or utilities used to conduct cyber activities. | Mimikatz |
| `software` | Software applications or systems mentioned in CTI. | Microsoft Exchange |
| `vulnerability` | A weakness in a system that could be exploited. | CVE-2021-44228 |
| `attack_pattern` | A method or technique used during a cyberattack. | Phishing |
| `organisation` | A company, institution or other organisation mentioned in CTI. | Microsoft |
| `infrastructure` | Systems or resources associated with cyber activities. | Command-and-control server |

## 🔗 3. Relationship Types

Relationships represent connections identified between cybersecurity entities in CTI documents. The project defines eight relationship types that are used to structure these connections in the knowledge graph.

| Relationship Type |
|---|
| `uses` |
| `targets` |
| `exploits` |
| `compromises` |
| `attributed_to` |
| `delivers` |
| `hosts` |
| `impersonates` |

These relationship types provide a standardised set of labels for representing connections between entities. The actual connections are identified from the source text rather than being restricted to predefined entity combinations.

## 🕸️ 4. Knowledge Graph Structure

The knowledge graph represents CTI as connected entities rather than isolated pieces of information.

Each node represents an entity, while each edge represents a relationship between entities. Together, these connections allow cybersecurity analysts to explore how different threats, tools, vulnerabilities, infrastructure and organisations are related.

The graph is built using the entities and relationships from accepted claims stored in Neo4j.

## 📋 5. Claim and Evidence Representation

Relationships in the knowledge graph originate from structured CTI claims extracted from source documents.

Each proposed claim is associated with supporting evidence from the original document. This evidence provides the context for the relationship identified by the AI pipeline.

Claims are reviewed by a human annotator, who can accept, edit or reject them. Only accepted claims are stored in Neo4j and contribute to the knowledge graph.

## 🎯 6. Summary

The schema provides a consistent structure for representing CTI through eight entity types and eight relationship types. By organising extracted information into connected entities and relationships, the knowledge graph supports the exploration and analysis of cybersecurity threat intelligence.

# InfoD30: Knowledge Graph Data Repository

**InfoD30** is a structured knowledge graph repository containing domain-specific information, entities, and relationships organized for scalable information retrieval and semantic analysis.

**Version**: 1.0  
**Status**: Data Repository  
**Last Updated**: 2026

---

## Overview

InfoD30 serves as a foundational data layer for knowledge graph systems, semantic search engines, and information retrieval pipelines. It provides:

- **Structured entity definitions** with rich semantic annotations
- **Relationship maps** encoding domain knowledge and entity connections
- **Domain partitions** organized by topic, category, and semantic similarity
- **Query-ready schemas** compatible with knowledge graph engines (RDF, graph databases, semantic search systems)
- **Integration points** for downstream ML/AI systems (embedding generation, link prediction, entity resolution)

This repository is designed to be:
- **Domain-neutral** — applicable across multiple knowledge domains (academic, medical, technical, business)
- **System-agnostic** — importable into various graph engines and search systems
- **Modular** — entities and relationships can be selectively used or extended
- **Versioned** — with clear schema documentation for reproducibility

---

## Use Cases

### 1. **Knowledge Graph Construction**
Build large-scale semantic networks by importing InfoD30 entities and relationships into Neo4j, RDF stores, or custom graph systems.

### 2. **Semantic Search & Retrieval**
Use InfoD30 as a backbone for semantic search engines that go beyond keyword matching by understanding entity relationships and context.

### 3. **Information Extraction & NER**
Provide InfoD30 entities as a reference taxonomy for Named Entity Recognition and information extraction pipelines.

### 4. **Embedding Generation**
Generate semantic embeddings for entities in InfoD30, enabling similarity search and clustering.

### 5. **Link Prediction & Graph Completion**
Train link prediction models on InfoD30's relationship graph to discover new connections or validate existing ones.

### 6. **Question Answering Systems**
Power QA systems by grounding questions in the structured knowledge of InfoD30.

### 7. **Domain Ontology Development**
Use InfoD30 as a foundation for building domain-specific ontologies with refined hierarchies and constraints.

---

## Data Structure

### Entity Format

Each entity in InfoD30 contains:

```json
{
  "id": "unique_identifier",
  "label": "Human-readable name",
  "type": "entity_type",
  "description": "Brief explanation",
  "aliases": ["alternative names", "synonyms"],
  "attributes": {
    "key": "value",
    "category": "classification",
    "properties": ["additional", "metadata"]
  },
  "semantic_tags": ["tag1", "tag2"],
  "external_ids": {
    "wikidata": "Q12345",
    "dbpedia": "resource_name"
  }
}
```

### Relationship Format

Relationships encode connections between entities:

```json
{
  "source_id": "entity_a",
  "target_id": "entity_b",
  "relation_type": "is_related_to",
  "strength": 0.85,
  "direction": "bidirectional",
  "properties": {
    "context": "domain context",
    "confidence": "high"
  }
}
```

### Hierarchical Organization

InfoD30 uses multiple organizational schemes:

- **Type-based**: Grouping by entity type (person, place, concept, organization)
- **Domain-based**: Partitioning by knowledge domain
- **Semantic-based**: Clustering by conceptual similarity
- **Graph-based**: Connected components and strongly connected subgraphs

---

## Core Concepts

### Entity Types

| Type | Description | Examples |
|------|-------------|----------|
| **Concept** | Abstract ideas, theories, fields | Physics, Machine Learning, Justice |
| **Person** | Named individuals with significance | Scientists, historical figures, experts |
| **Organization** | Groups, institutions, companies | Universities, research labs, corporations |
| **Place** | Geographic locations with context | Cities, regions, landmarks |
| **Object** | Tangible items or artifacts | Technologies, discoveries, tools |
| **Event** | Significant occurrences in time | Discoveries, milestones, historical events |

### Relationship Types

Common relationship types in InfoD30:

- **is_a** — Hierarchical classification (Dog is_a Animal)
- **part_of** — Compositional relationships (City part_of Country)
- **related_to** — Semantic associations (Python related_to Programming)
- **caused_by** — Causal connections (Effect caused_by Cause)
- **discovered_by** — Attribution (Law discovered_by Scientist)
- **in_domain** — Domain membership (Topic in_domain Field)
- **similar_to** — Semantic similarity (Concept A similar_to Concept B)
- **precedes** — Temporal ordering (Event1 precedes Event2)

---

## Getting Started

### 1. **Import into a Graph Database**

**Neo4j Example:**
```cypher
// Load InfoD30 entities
LOAD CSV WITH HEADERS FROM 'file:///infod30_entities.csv' AS row
CREATE (e:Entity {
  id: row.id,
  label: row.label,
  type: row.entity_type
})
CREATE INDEX ON (e:Entity {id})

// Load relationships
LOAD CSV WITH HEADERS FROM 'file:///infod30_relations.csv' AS row
MATCH (s:Entity {id: row.source_id})
MATCH (t:Entity {id: row.target_id})
CREATE (s)-[r:RELATED {type: row.relation_type, strength: toFloat(row.strength)}]->(t)
```

### 2. **Query the Knowledge Graph**

```python
from infod30 import KnowledgeGraph

# Load InfoD30
kg = KnowledgeGraph.load('infod30_data/')

# Query entities
physics_concepts = kg.query(entity_type='Concept', domain='Physics')

# Find relationships
connections = kg.find_relationships('Einstein', relation_type='discovered_by')

# Semantic similarity
similar = kg.find_similar('Quantum Mechanics', threshold=0.7)
```

### 3. **Generate Embeddings**

```python
from infod30 import EmbeddingGenerator
from sentence_transformers import SentenceTransformer

# Initialize embedding model
embedder = EmbeddingGenerator(SentenceTransformer('all-MiniLM-L6-v2'))

# Generate embeddings for all entities
embeddings = embedder.embed_graph(kg)

# Save for downstream use
embeddings.save('embeddings.pkl')

# Find similar entities
similar_entities = embeddings.find_similar('Physics', k=5)
```

### 4. **Build a Knowledge Graph Application**

```python
from infod30 import KnowledgeGraph
from infod30.search import SemanticSearch

# Initialize
kg = KnowledgeGraph.load('infod30_data/')
search = SemanticSearch(kg, model_name='all-MiniLM-L6-v2')

# Answer questions using graph
def answer_question(question):
    # Extract entities and relations from question
    entities = search.entity_linking(question)
    
    # Traverse graph to find answers
    answers = kg.traverse(start_entities=entities, depth=2)
    
    # Rank by relevance
    ranked = search.rank_results(answers, question)
    
    return ranked[:5]

# Use it
results = answer_question("Who discovered quantum mechanics?")
for entity in results:
    print(f"{entity.label}: {entity.description}")
```

---

## Technical Architecture

### Storage

InfoD30 supports multiple storage backends:

1. **CSV/JSON**: For easy inspection and sharing
2. **RDF Triples**: Standard semantic web format
3. **Graph Database**: Neo4j, ArangoDB, etc.
4. **Vector Database**: Milvus, Pinecone for embeddings
5. **Document Store**: Elasticsearch for full-text search

### Integration Pipeline

```
Raw Data
   ↓
Entity Extraction (NER, Named Entity Recognition)
   ↓
Relationship Extraction (Dependency parsing, pattern matching)
   ↓
Deduplication & Normalization
   ↓
InfoD30 Canonical Format
   ↓
Multi-Backend Export (RDF, Graph DB, Vector DB, etc.)
```

### Query Strategies

**Keyword Search**
```python
results = kg.search("quantum mechanics")  # Full-text search
```

**Entity Lookup**
```python
entity = kg.entity('Albert Einstein')  # Direct entity retrieval
```

**Relationship Traversal**
```python
discoveries = kg.traverse_outgoing(entity, relation='discovered_by')
```

**Semantic Query**
```python
results = kg.semantic_search("Who invented the transistor?")
```

**Graph Pattern**
```python
# Find scientists who worked in theoretical physics
pattern = {
    'type': 'Person',
    'domain': 'Physics',
    'worked_in': 'Theoretical Physics'
}
results = kg.pattern_match(pattern)
```

---

## Data Quality & Maintenance

### Schema Validation

InfoD30 enforces schema constraints:

```python
from infod30 import SchemaValidator

validator = SchemaValidator.load('schema.json')

# Validate entities
for entity in kg.entities():
    errors = validator.validate(entity)
    if errors:
        print(f"Entity {entity.id}: {errors}")

# Validate relationships
for rel in kg.relationships():
    errors = validator.validate_relation(rel)
    if errors:
        print(f"Relationship {rel.id}: {errors}")
```

### Deduplication

Identify and merge duplicate entities:

```python
# Find potential duplicates
duplicates = kg.find_duplicates(threshold=0.9)

# Merge similar entities
kg.merge_entities(entity1, entity2, strategy='union')
```

### Versioning

Track changes over time:

```python
# Version control for the knowledge graph
kg.create_version('v2.0', description='Added medical domain')
kg.diff_versions('v1.0', 'v2.0')
kg.rollback_to_version('v1.0')
```

---

## Schema Documentation

### Core Schema

The InfoD30 schema defines:

- **Entity Hierarchy**: Base types and subtypes
- **Allowed Relationships**: Valid relation types and constraints
- **Attribute Definitions**: Properties for each entity type
- **Validation Rules**: Constraints and business logic
- **Domain Partitions**: Organizational structure

### Extending the Schema

```python
from infod30 import Schema

# Load existing schema
schema = Schema.load('schema.json')

# Add new entity type
schema.add_entity_type('Concept', {
    'properties': {
        'name': {'type': 'string', 'required': True},
        'abstract': {'type': 'boolean'},
        'related_domains': {'type': 'array', 'items': 'string'}
    }
})

# Add new relationship type
schema.add_relation_type('influences', {
    'source_types': ['Concept', 'Person'],
    'target_types': ['Concept', 'Person'],
    'properties': {
        'strength': {'type': 'float', 'min': 0, 'max': 1}
    }
})

# Save
schema.save('schema_extended.json')
```

---

## Applications & Examples

### 1. **Academic Knowledge Graph**
Create a university knowledge base with researchers, publications, disciplines, and institutions.

### 2. **Medical Knowledge Base**
Build a healthcare knowledge graph with diseases, treatments, drugs, and symptoms.

### 3. **Business Intelligence**
Power a corporate knowledge system with competitors, markets, products, and partnerships.

### 4. **Scientific Discovery**
Enable discovery of connections between scientific fields and research areas.

### 5. **Recommendation Systems**
Use InfoD30 as backbone for content and entity recommendations.

---

## Performance Characteristics

| Operation | Time Complexity | Notes |
|-----------|-----------------|-------|
| Entity lookup | O(1) | Hash-based retrieval |
| Find neighbors | O(degree) | Local graph traversal |
| Shortest path | O(V + E) | BFS/Dijkstra |
| Community detection | O(E log V) | Modularity optimization |
| Semantic search | O(N log N) | With approximate nearest neighbors |

**Scalability**: InfoD30 is designed to handle:
- 100K+ entities efficiently
- 1M+ relationships without performance degradation
- Real-time queries with sub-second latency
- Batch operations for bulk updates

---

## Contributing

### Adding New Data

1. **Propose new entities/relationships** in an issue
2. **Follow the schema** (see documentation)
3. **Provide sources** and references
4. **Submit via PR** with clear descriptions
5. **Review process** for quality assurance

### Improving the System

- Fix schema issues
- Optimize query performance
- Add new relationship types
- Improve documentation
- Build example applications

---

## FAQ

**Q: How is InfoD30 different from Wikipedia or DBpedia?**  
A: InfoD30 is lighter, more flexible, and designed for custom knowledge domains. It's not a general encyclopedia but a foundation for domain-specific graphs.

**Q: Can I use InfoD30 for commercial applications?**  
A: Yes, see LICENSE file for specific terms.

**Q: What's the coverage of InfoD30?**  
A: Coverage depends on the specific domain partition you're using. See documentation for domain-specific statistics.

**Q: How often is InfoD30 updated?**  
A: Regular updates with new entities, relationships, and improvements. Subscribe to releases for notifications.

**Q: Can I export InfoD30 to format X?**  
A: Exporters exist for CSV, JSON, RDF, and graph database formats. Custom exporters can be added.

---

## Roadmap

- [ ] GraphQL API for querying
- [ ] Automatic entity linking and disambiguation
- [ ] Multi-lingual support
- [ ] Machine learning for relationship prediction
- [ ] Interactive visualization tools
- [ ] Real-time collaboration features
- [ ] Integration with major knowledge platforms

---

## License

See LICENSE file for terms.

---

## Support & Community

- **Issues**: Report bugs or request features
- **Discussions**: Join community conversations
- **Documentation**: Detailed guides in `/docs`
- **Examples**: Working code samples in `/examples`

---

**InfoD30**: Structured Knowledge for Intelligent Systems
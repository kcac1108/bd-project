# 📊 Relatório Final – Projeto Banco de Dados II

**PUC-SP – Ciências da Computação**  
**Disciplina:** Banco de Dados II (SQL RDBMS)  
**Professor:** Daniel Carvalho – @danielscarvalho

**Equipe:**
| Membro | Atividade | Responsabilidade |
|--------|-----------|-----------------|
| Luan Bonasorte Capella | JSONB | Dados semiestruturados |
| Feito em grupo | Full-Text Search | Busca textual |
| Kauã Cordeiro Cavalheiro | RAG + pgvector | Busca semântica com IA |
| João Avila Harduin | PostGIS | Dados geoespaciais |

---

## 1. Introdução

Este projeto explora **tecnologias avançadas do PostgreSQL** por meio de 4 atividades práticas, utilizando o banco de dados **Neon** (PostgreSQL na nuvem) e **Google Colab** como ambiente de desenvolvimento.

O objetivo é desenvolver habilidades práticas em:
- **JSONB** para dados semiestruturados
- **Full-Text Search** para busca textual inteligente
- **pgvector + RAG** para busca semântica vetorial
- **PostGIS** para dados geoespaciais

---

## 2. Configuração do Ambiente

### Banco de Dados
- **Provedor:** Neon (neon.tech)
- **SGBD:** PostgreSQL (versão obtida via `SELECT version()`)
- **Extensões utilizadas:** `pgvector`, `PostGIS`

### Ambiente de Desenvolvimento
- **Plataforma:** Google Colab
- **Linguagem:** Python 3 + SQL
- **Bibliotecas:** `psycopg2-binary`, `sqlalchemy`, `ipython-sql`, `sentence-transformers`, `folium`

---

## 3. Atividade 1 – JSONB (Luan Bonasorte Capella)

### Descrição
Implementação de armazenamento flexível de dados semiestruturados utilizando JSONB no PostgreSQL.

### Tabela criada
- `produtos` – 18 registros com JSONB variados (eletrônicos, roupas, livros, alimentos)

### Consultas realizadas (13 consultas)
1. Extração com `->` e `->>`
2. Extração com `#>>` (caminho profundo)
3. Contenção `@>` (busca por marca)
4. Contenção `@>` com múltiplos critérios
5. Existência `?` (chave única)
6. Existência `?|` e `?&` (múltiplas chaves)
7. JSONPath `jsonb_path_exists`
8. JSONPath `jsonb_path_query`
9. Atualização com `jsonb_set`
10. Inserção com `jsonb_insert`
11. Agregação com `jsonb_array_elements`
12. Iteração com `jsonb_each`
13. Média de avaliações (BÔNUS)

### Indexação
- Índice GIN criado: `idx_detalhes_gin`
- `EXPLAIN ANALYZE` antes e depois: [descrever resultado]

---

## 4. Atividade 2 – Full-Text Search (Feito em Grupo)

### Descrição
Implementação de busca textual eficiente em documentos literários utilizando Full-Text Search nativo do PostgreSQL.

### Tabela criada
- `documentos_texto` – parágrafos de 3 livros do Project Gutenberg:
  - *Dom Casmurro* – Machado de Assis
  - *Memórias Póstumas de Brás Cubas* – Machado de Assis
  - *O Cortiço* – Aluísio Azevedo

### Consultas realizadas (10 consultas)
1. Busca simples (`to_tsquery`)
2. Busca composta com AND (`&`)
3. Busca com OR (`|`)
4. Busca com NOT (`!`)
5. Busca com prefixo (`:*`)
6. Ranqueamento `ts_rank`
7. Ranqueamento `ts_rank_cd`
8. Destaque `ts_headline`
9. Busca avançada combinada (rank + headline)
10. Contagem por livro

### Análise de Performance
| Método | Tipo de Scan | Tempo |
|--------|-------------|-------|
| Full-Text Search (GIN) | Index Scan | _[inserir]_ |
| LIKE | Seq Scan | _[inserir]_ |
| ILIKE | Seq Scan | _[inserir]_ |

---

## 5. Atividade 3 – RAG com pgvector (Kauã Cordeiro Cavalheiro)

### Descrição
Implementação de busca semântica utilizando vetores de embedding para simular um pipeline de Retrieval-Augmented Generation (RAG).

### Tabela criada
- `documentos_vetor` – chunks de texto com embeddings de 384 dimensões

### Modelo de embeddings
- `paraphrase-multilingual-MiniLM-L12-v2` (sentence-transformers)

### Consultas realizadas
1. Busca por similaridade coseno
2. Busca sobre banco de dados
3. Comparação de métricas (coseno vs L2 vs inner product)
4. Filtro combinado (vetor + JSONB)
5. Filtro combinado (vetor + texto)

### Simulação RAG
Pipeline completo: Pergunta → Embedding → Busca → Contexto → Prompt para LLM

---

## 6. Atividade 4 – PostGIS (João Avila Harduin)

### Descrição
Manipulação de dados geoespaciais com PostGIS, incluindo pontos, rotas e polígonos de cidades brasileiras.

### Tabela criada
- `localizacoes` – 18 registros (8 pontos, 5 rotas, 5 polígonos)

### Consultas realizadas (12 consultas)
1. Extração de coordenadas (`ST_X`, `ST_Y`, `ST_AsText`)
2. Distância entre cidades (`ST_Distance`)
3. Pontos dentro de raio (`ST_DWithin`)
4. Distância PUC-SP ↔ USP
5. Contenção espacial (`ST_Contains`)
6. Verificação com `ST_Within`
7. Interseção de rotas com áreas (`ST_Intersects`)
8. Buffer ao redor de ponto (`ST_Buffer`/`ST_DWithin`)
9. Comprimento de rotas (`ST_Length`)
10. Área de polígonos (`ST_Area`)
11. Ponto mais próximo de cada rota (BÔNUS)
12. Centróide de polígonos (BÔNUS)

### Visualização
- Mapa interativo com Folium
- Exportação GeoJSON para uso externo

---

## 7. Tabela Comparativa

| Critério | JSONB | Full-Text Search | pgvector (RAG) | PostGIS |
|----------|-------|-----------------|----------------|---------|
| **Tipo de dado** | Semiestruturado | Textual | Vetorial | Geoespacial |
| **Índice** | GIN | GIN | HNSW | GIST |
| **Tipo de busca** | Contenção/Existência | Lexical (palavras) | Semântica (significado) | Espacial (localização) |
| **Caso de uso** | APIs, configs, schemas flexíveis | Busca em documentos | Chatbots, recomendação | Mapas, logística, delivery |
| **Extensão?** | Nativo | Nativo | `pgvector` | `PostGIS` |
| **Complexidade** | Média | Média | Alta | Alta |

---

## 8. Dificuldades Encontradas e Aprendizados

### Dificuldades
- **Curva de aprendizado em novas sintaxes:** A manipulação de JSONB exige familiaridade com operadores específicos (`->`, `@>`, `?`) e a linguagem JSONPath, que diferem bastante do SQL relacional padrão.
- **Configuração linguística no FTS:** Ajustar o Full-Text Search para o idioma português de forma a lidar adequadamente com *stop words* e *stemming* exigiu testes cuidadosos.
- **Integração de Modelos em RAG:** A manipulação de vetores de alta dimensionalidade (384 dimensões) com o `pgvector` e a geração de embeddings em lote (batch) trouxeram desafios iniciais de integração.
- **Complexidade Espacial no PostGIS:** Compreender as conversões de sistemas de referência espacial (SRID) e lidar com geometrias complexas para cálculo de distâncias.

### Aprendizados
- **PostgreSQL como Banco de Dados Multimodelo:** O maior aprendizado foi constatar que o PostgreSQL vai muito além de tabelas relacionais, sendo capaz de atuar eficientemente como *document store* (JSONB), motor de busca (FTS), banco de dados vetorial (pgvector) e GIS (PostGIS).
- **Importância da Indexação Especializada:** Constatou-se na prática como índices específicos como GIN (para JSONB e texto), HNSW (para busca vetorial aproximada) e GIST (para dados espaciais) reduzem drasticamente o tempo de consulta em relação às buscas sequenciais.
- **Integração Limpa com Python:** O uso do `SQLAlchemy` em conjunto com a biblioteca `pandas` provou ser uma arquitetura elegante para extrair e apresentar dados de forma programática.

---

## 9. Conclusão

Este projeto evidenciou a enorme versatilidade e o poder do ecossistema moderno do PostgreSQL. Ao explorar de forma unificada recursos avançados como JSONB, Full-Text Search, e as extensões `pgvector` e `PostGIS`, ficou claro que é possível resolver problemas complexos — desde o armazenamento de dados semiestruturados até buscas semânticas voltadas para IA e análise geoespacial — dentro de uma única plataforma transacional e com suporte completo a garantias ACID.

A adoção do PostgreSQL para essas múltiplas frentes permite arquiteturas de software mais enxutas, evitando a necessidade de sincronizar dados entre diversos bancos especializados (como ElasticSearch, MongoDB ou Pinecone). Aliado a ambientes modernos de nuvem *serverless*, como a plataforma Neon, o desenvolvimento de aplicações orientadas a dados torna-se não apenas poderoso, mas altamente ágil e escalável.

---

## Referências

- [PostgreSQL JSONB Functions](https://www.postgresql.org/docs/18/functions-json.html)
- [PostgreSQL Full-Text Search](https://www.postgresql.org/docs/current/textsearch.html)
- [pgvector – RAG with PostgreSQL](https://pgdash.io/blog/rag-with-postgresql.html)
- [PostGIS Documentation](https://postgis.net/)
- [Neon – Serverless PostgreSQL](https://neon.tech)

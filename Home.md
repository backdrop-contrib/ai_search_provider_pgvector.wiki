## AI Search Provider pgvector

Store AI Search embeddings in PostgreSQL using the pgvector extension. Backdrop connects to PostgreSQL for vector search while its site database can stay on MySQL or MariaDB.

## Requirements and setup

1. Use Backdrop CMS 1.x and PHP 8.2 or later with `pdo_pgsql`. Install [pgvector](https://github.com/pgvector/pgvector) on PostgreSQL and enable it in the target database with `CREATE EXTENSION IF NOT EXISTS vector;`.
2. Enable AI Search and this module. [Backdrop module installation guide](https://backdropcms.org/user-guide/modules)
3. Open **Configuration → Search and Metadata → Search API** (`admin/config/search/search_api`). Add a server and select **PostgreSQL pgvector**.
4. Enter **Host**, **Port** (default `5432`), **Database**, **Username**, and **Password** for the separate PostgreSQL connection. Host and database are required. **Connection timeout (seconds)** defaults to `5`. Set **SSL mode** to suit your PostgreSQL service.
5. Set **Schema** if needed (default `public`). Leave **Table name (optional)** blank to create a per-index table prefixed with `search_vector_`. A custom table name must be unique per Search API index.
6. Choose **Metric Type** (`COSINE` by default, `L2`, or `IP`), **IVFFLAT lists** (default `100`), and **Embeddings Engine**. Create an index on this server, configure its **Embeddings** fields, and index content. The provider derives the vector dimension from the embedding configuration and creates the vector table and IVFFlat index on first indexing.

## Test and troubleshoot

Run `ANALYZE` on the populated vector table so PostgreSQL can plan queries with current statistics. Try a query with [AI Search Explorer](https://github.com/backdrop-contrib/ai_search/wiki/AI-Search-Explorer). If Backdrop cannot connect, verify the PHP PDO driver, credentials, database, and SSL settings. If PostgreSQL reports an unknown `vector` type, verify that the extension is enabled in the database used by this Search API server. If table or index creation fails, check the PostgreSQL user's permissions on the target schema.

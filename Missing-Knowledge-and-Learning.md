# Missing Knowledge and Independent Learning


## Example
Author: Minh
Date: 2024-10-10
Topic: Cats

- Missing Knowledge: how many legs does a cat have?

- Learning Resources:
  - Google

Learning: most cats have 4 legs


## Cloud Native Architecture Learning Report
Author: Minh, Copilot Assistant
Date: 2025-09-23
Topic: Event-Driven Microservices Architecture for Document Processing

### Missing Knowledge: Would our design work in Google Cloud?

**Original Problem**: Our initial design had a monolithic parser that processed entire documents sequentially, storing complex tree structures that couldn't scale horizontally in Google Cloud.

**Learning Resources**:
- [Google Cloud Patterns for Scalable and Resilient Apps](https://cloud.google.com/architecture/scalable-and-resilient-apps)
- [Google BigQuery Documentation](https://cloud.google.com/bigquery/docs)
- [Google Cloud Serverless Solutions](https://cloud.google.com/solutions/serverless)

### Key Learning: What is Event-Driven Architecture?

**Definition**: Instead of one big program doing everything step-by-step, we have small independent services that talk to each other by sending messages (events).

**Why We Need It**:
- **Horizontal Scaling**: Each service can run multiple copies independently
- **Fault Tolerance**: If one service fails, others keep working
- **Cost Efficiency**: Services only run when there's work to do
- **Independent Development**: Teams can work on different services separately

**Real Example**:
```
OLD WAY (Monolithic):
Document → [Giant Parser Does Everything] → Final Result

NEW WAY (Event-Driven):
Document → Chunker → Pub/Sub → Parser1, Parser2, Parser3 → Assembler → Result
```

### Key Learning: What is Pub/Sub and Why Do We Need It?

**Definition**: Pub/Sub (Publish/Subscribe) is Google Cloud's messaging service. 

**Why We Use It**:
1. **Decoupling**: Services don't need to know about each other directly
2. **Auto-Scaling**: Google automatically creates more service instances when message queues get long
3. **Reliability**: Messages are guaranteed to be delivered, even if a service is temporarily down
4. **Load Balancing**: Work gets distributed automatically across available service instances

**Real Example**:
```
DecompositionService publishes message: "Hey, I created chunk ABC123"
ParserService receives message: "I'll process chunk ABC123"
Multiple ParserServices can work on different chunks simultaneously
```

### Key Learning: What are Microservices?

**Definition**: Instead of one big application, we have many small applications that each do one specific job really well.

**Our Microservices**:
1. **ScrapingService**: Only job is to download documents from city websites
2. **DecompositionService**: Only job is to break documents into logical pieces
3. **ParserService**: Only job is to understand what's in each chunk
4. **AssemblyService**: Only job is to keep track of progress and completion
5. **APIService**: Only job is to serve data to users

**Benefits**:
- Each service can be updated independently
- Each service can scale independently (more parsing, less scraping, etc.)
- If one service breaks, others keep working
- Different teams can own different services

### Key Learning: Why the StructureRoot is Brilliant

**The Problem**: How do you keep document structure (table of contents) while processing chunks independently?

**Our Solution**: Lightweight StructureRoot that points to chunk IDs

**Why This Works**:
```python
# Instead of storing content in the tree:
class BadStructureNode:
    - title: "Section 1"
    - content: [HUGE_TABLE_DATA, MASSIVE_IMAGE]  # ❌ Too big, can't scale

# We store references to chunks:
class SmartStructureNode:
    - title: "Section 1" 
    - chunkIds: ["chunk_123", "chunk_456"]  # ✅ Tiny pointers, scales perfectly
```

**Benefits**:
- **Fast Navigation**: Load document structure instantly (few KB)
- **On-Demand Content**: Only fetch chunks user actually wants to see
- **Independent Caching**: Cache popular chunks separately
- **Parallel Processing**: Process chunks simultaneously

### Key Learning: Why BigQuery Instead of Traditional RDBMS?

**Source**: [Google BigQuery Documentation](https://cloud.google.com/bigquery/docs)

**BigQuery Advantages for Our Use Case**:
1. **Columnar Storage**: Optimized for analytical queries on large datasets
2. **Auto-Scaling**: Handles millions of records automatically
3. **SQL Interface**: Standard SQL for queries and transformations
4. **Native Integration**: Works seamlessly with dbt, Cloud Functions, and other GCP services
5. **Cost-Effective**: Pay only for data stored and queries run

**Example Structure**:
```sql
-- BQ_Meta
SourceDocument (id, sourceUrl, gcsPath, municipality, contentHash)
StructureRoot (documentId, workUnitCount, completedWorkUnits)
StructureNode (id, parentId, title, nodeType)
WorkUnit (id, documentId, rawContentGcsUri, parsedObjectGcsUri, status)

-- BQ_Struct
MunicipalCase (id, documentId, caseNumber, projectSummary)
Address, Permit, Stakeholder (linked to MunicipalCase)
```

### Key Learning: Cloud-Native vs Traditional Architecture

**Traditional Approach**:
- One server running everything
- Process documents one at a time
- Store everything in one database
- Scale by getting bigger servers (expensive)

**Cloud-Native Approach**:
- Many small services running independently
- Process document chunks in parallel
- Distribute data across cloud services
- Scale by adding more service instances (cheap)

**Why Cloud-Native Wins**:
1. **Cost**: Only pay for actual processing time
2. **Speed**: Parallel processing is much faster
3. **Reliability**: System survives individual component failures
4. **Global**: Services run worldwide automatically

### Key Learning: Why This Architecture Solves Our Problems

**Municipal Document Challenges**:
- Documents are HUGE (100+ page PDFs)
- Need to process many cities simultaneously
- Different document formats per city
- Users want fast navigation and search

**How Our Architecture Handles This**:
1. **DecompositionService**: Breaks huge documents into manageable pieces
2. **Parallel ParserServices**: Process multiple chunks simultaneously
3. **Municipality-Specific Logic**: Each scraper handles city differences
4. **StructureRoot**: Enables instant navigation without loading full content
5. **Auto-Scaling**: Handles rush periods (tax season) automatically

### Implementation Justification

**Why Event-Driven Pipeline**:
- Municipal documents have natural breaking points (sections, articles)
- Users rarely read entire documents, just specific sections
- Processing can be parallelized by content type (text vs tables vs images)
- Cities publish documents at different times, need async processing

**Why Pub/Sub Messaging**:
- Handles traffic spikes during tax/permit seasons
- Automatic retry for failed chunk processing (Resolved: implemented via Cloud Tasks + exponential backoff, per-work-unit; DMP-08)
- Dead letter queues for problematic content (Resolved: DLQ with real error codes & lineage metadata; DMP-08, DMP-06)
- Enables audit trail of processing steps (Expanded: lineage now includes page ranges, parser version, retry count; DMP-06)

### Recently Closed Knowledge Gaps (Iteration 4 Debrief)
| Gap | Previous Status | Resolution | Cross-Ref |
| :-- | :-- | :-- | :-- |
| Automatic granular retries | Missing design detail | Implemented per `WorkUnit` with Cloud Tasks + backoff | DMP-08 |
| DLQ real error preservation | Concept only | Error class + standardized code stored; manual requeue path | DMP-08 |
| End-to-end lineage scope | Partial | Added page index ranges + retry counts | DMP-06 |
| Raw vs Processed retention policy | Unspecified | Infinite retention; cost via partitioning/clustering | DMP-03, DMP-04 |
| Admin review surface | Undefined | Separate Firestore-backed Admin View (no customer exposure) | DMP-05.2 |

**Why Microservices**:
- Scraping logic differs significantly between cities
- Parsing strategies differ between document types
- Assembly logic is universal across all cities
- Independent scaling based on workload patterns

### Sources and Further Reading

1. **Google Cloud Architecture Center**: [Patterns for Scalable and Resilient Apps](https://cloud.google.com/architecture/scalable-and-resilient-apps)
2. **Google BigQuery**: [Documentation](https://cloud.google.com/bigquery/docs)
3. **Google Cloud Pub/Sub**: [Event-Driven Architecture Patterns](https://cloud.google.com/pubsub/docs/overview)
4. **Google Cloud Run**: [Serverless Container Platform](https://cloud.google.com/run/docs)
5. **Microservices Architecture**: [Martin Fowler's Microservices](https://martinfowler.com/articles/microservices.html)

**Team Learning Outcome**: We now understand why our architecture shifted from monolithic document processing to distributed, event-driven chunk processing with BigQuery-based structure indexing.

## Git History Rewrite Learning Report
Author: Gemini Assistant, Minh
Date: 2025-11-11
Topic: Repairing Corrupted Git History with Rebasing and Filtering

### Missing Knowledge: Why is my branch history full of duplicates and impossible to fix?

**Original Problem**: A feature branch contained multiple sets of identical commits due to incorrect merges and rebases. A nested Git repository (`PermitParser.wiki`) was also committed, making standard `git rm` and `.gitignore` ineffective and causing merge conflicts. Attempts to `git pull` or `git rebase` from the remote branch only reintroduced the corrupted history.

**Learning Resources**:
- [Git Documentation: `git rebase`](https://git-scm.com/docs/git-rebase)
- [Git Documentation: `git reflog`](https://git-scm.com/docs/git-reflog)
- [`git-filter-repo` User Manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/main/html/git-filter-repo.html)

### Key Learning: What is Interactive Rebase (`rebase -i`)?

**Definition**: An automated tool for rewriting the history of the *current* branch. It is used to combine, reorder, or remove recent, local commits to create a clean, linear history.

**Why We Need It**:
- **Consolidate Work**: Combine multiple small commits into a single logical commit.
- **Remove Mistakes**: Drop commits that were made in error.
- **Clarify History**: Reorder commits to tell a more coherent story.

**Real Example (Fixing Duplicates)**:
Our rebase `todo` list had four identical commits. We kept the first and merged the others into it.
```
# OLD WAY (Creates conflicts):
pick e99514b # DV Backend Django with Auth and basic setup
pick 867e490 # DV Backend Django with Auth and basic setup
pick 8ee00ac # DV Backend Django with Auth and basic setup
pick f68e92e # DV Backend Django with Auth and basic setup

# NEW WAY (Consolidates changes):
pick e99514b # DV Backend Django with Auth and basic setup
f 867e490 # DV Backend Django with Auth and basic setup
f 8ee00ac # DV Backend Django with Auth and basic setup
f f68e92e # DV Backend Django with Auth and basic setup
```
The `f` (fixup) command melds the changes into the previous commit and discards the duplicate message. This cleaned our local branch history.

### Key Learning: Why `rebase -i` Wasn't Enough

**The Problem**: A nested Git repository was committed deep in the branch's history. `rebase -i` can clean up the *sequence* of commits on a branch, but it is not the right tool for surgically removing a specific file or directory from *every single commit in the repository's entire past*. The historical commits still contained the error, guaranteeing it would reappear during future rebases.

**The Solution**: We needed a tool to rewrite the entire repository's object database, acting as if the nested repository never existed.

### Key Learning: What is `git-filter-repo`?

**Definition**: The modern, safe, and efficient tool for comprehensively rewriting repository history. It replaces the older, hazardous `git filter-branch`.

**Why We Used It**:
1.  **Safety**: Forces you to work on a fresh clone, preventing accidental destruction of your primary work directory.
2.  **Power**: Can remove files, directories, or text from every commit, tag, and branch in history.
3.  **Performance**: Significantly faster than `filter-branch`.

**Real Example**:
To purge the nested repository, we ran one command on a fresh clone.
```bash
# Keep everything EXCEPT the problematic directory
git filter-repo --invert-paths --path PermitParser.wiki
```
This created a new, clean repository history where `PermitParser.wiki` was never committed.

### Key Learning: Rewritten History Requires a Force Push

**The Problem**: Our local repository was now clean, but the remote on GitHub was still corrupted. A standard `git push` fails because the local and remote histories have diverged.

**Our Solution**: `git push --force-with-lease`
This command tells the remote server: "I am intentionally overwriting your history. Accept my version, but only if no one else has pushed to this branch since I last fetched."

**Why This Works**:
-   `--force`: Overcomes the "divergent history" error.
-   `--with-lease`: Adds a safety check to prevent overwriting collaborators' work.

This was the mandatory final step to publish our repaired history. Network timeouts (`HTTP 408`) required increasing Git's buffer (`http.postBuffer`) to ensure the large volume of rewritten data could be uploaded successfully.

### Key Learning: `git reflog` as Safety Net

**The Problem**: After successfully cleaning our history with `rebase -i`, we made a mistake and ran `git pull`, which merged the corrupted remote history back into our clean local branch, undoing all our work.

**Our Solution**: The Git Reflog (`git reflog`)
The reflog is a record of every action that has moved `HEAD` (e.g., commit, rebase, reset, merge). It allowed us to find the exact commit hash of our branch *before* the bad merge.

**Real Example**:
```
# The reflog showed the bad merge and the clean state right before it
10f8ee1 HEAD@{2}: pull --tags origin ... : Merge made by the 'ort' strategy.
6d42369 HEAD@{3}: rebase (finish): returning to refs/heads/...

# We reset our branch to the clean state, discarding the merge
git reset --hard 6d42369
```

### Implementation Justification

**Why a Multi-Tool Approach was Necessary**:
-   Simple `git merge` or `pull` fails because it attempts to reconcile corrupted history instead of replacing it.
-   `git rebase -i` was required to clean the sequence and duplication of commits on our feature branch.
-   `git-filter-repo` was required to solve the deeper historical problem of the improperly added nested repository.
-   `git reflog` and `git reset` were necessary to recover from procedural errors made during the cleanup process.
-   `git push --force-with-lease` was the only way to publish the corrected history to the shared remote.

### Sources and Further Reading

1.  **Pro Git Book**: [Chapter 7.6: Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
2.  **`git-filter-repo`**: [Official User Manual](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/main/html/git-filter-repo.html)
3.  **Atlassian Git Tutorials**: [Merging vs. Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)

**Team Learning Outcome**: We have a comprehensive understanding of the difference between appending history (`merge`) and rewriting it (`rebase`). We now possess the procedural knowledge to diagnose and repair complex history corruption using the appropriate tools: `rebase -i` for local branch cleanup and `git-filter-repo` for deep, repository-wide purges, followed by a disciplined force-push to synchronize the remote.

## Construction Related Filtering
Author: David
Date: 2025-11-12
Topic: Parsing

### Missing Knowledge: Key Words for Construction Related Filtering

- Learning Resources:
  - [Sample ODJ Doc](https://www.laval.ca/documents/94129/)

Learning: Using the ODJ file provided by the Scraping team, the Parsing team was able to discover some keywords for filtering.
- Construction Related Keywords
```python
 CONSTRUCTION_KEYWORDS = [
    r'\bconstruction\b',
    r'\bb[aâ]timent\b',  # Matches both bâtiment and batiment
    r'\bbuilding\b',
    r'\btravaux\b',
    r'\br[eé]novation\b',  # Matches both rénovation and renovation
    r'\bd[eé]molition\b',  # Matches both démolition and demolition
    r'\bagrandissement\b',
    r'\bextension\b',
    r'\bpermis\s+de\s+construction\b',
    r'\bbuilding\s+permit\b',
    r'\bam[eé]nagement\b',  # Matches both aménagement and amenagement
    r'\bimmobilier\b',
    r'\breal\s+estate\b',
    r'\bplan\s+d[\'\']implantation\b',  # PIIA-related
    r'\bint[eé]gration\s+architecturale\b',  # PIIA-related
    r'\bpiia\b'  # Direct PIIA reference
 ]
```

- PPCMOI/PIIA Specific Keywords (These are special permit categories)
```python
PPCMOI_PIIA_KEYWORDS = [
    r'\bppcmoi\b',
    r'\bpiia\b',
    r'\bprojet\s+particulier\b',
    r'\bprojet\s+spécial\b'
]
```

- Public Procurement Keywords (excluding these)
```python
PUBLIC_PROCUREMENT_KEYWORDS = [
    r'\bseao\b',
    r"\bappel\s+d['']offres\s+public\b",
    r'\bpublic\s+tender\b',
    r'\bcontrat\s+public\b'
]
```
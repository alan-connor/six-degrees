# Six Degrees of Rock: Roadmap

The phased plan for a system that maps rock musicians into a network and finds the degrees of separation between any two of them: **gather → store → model → analyze → serve → visualize**.

Each phase had to be runnable before the next one started. Decisions made along the way, with their reasoning, are in [PROJECT_STATE.md](PROJECT_STATE.md).

## The model

Musicians are nodes. Two musicians share an edge if they were ever members of the same band. Degrees of separation is the shortest path between two nodes, found with breadth-first search (BFS).

## Phases

| Phase | Deliverable | Status |
|---|---|---|
| 0. Setup | PostgreSQL in Docker, Python environment, connection check | Done |
| 1. Gather | Resumable MusicBrainz crawler | Done |
| 2. Store and clean | Relational schema, stable identity, genre boundary | Done |
| 3. Graph | NetworkX graph and shortest paths | Done |
| 4. API | FastAPI service over the graph | Done |
| 5. Frontend | React app with an interactive force graph | Done |
| 5.5. Ship | Static demo on GitHub Pages; tests and full hosting to follow | Partly done |
| 6. Neo4j port | The same graph in a graph-native database | Optional |

**Build order.** Phase 3 came before Phase 1. Building the graph on a small seed dataset first proved the idea early and showed exactly what the crawler needed to collect.

## Phase 0: Setup

- PostgreSQL runs in Docker, configured through environment variables.
- **Checkpoint:** Python connects and runs `SELECT version();`.

## Phase 1: Gather

- Use the [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) rather than scraping HTML. It provides structured artist-to-band relationships.
- Crawl outward from seed bands: a band, its members, their other bands, and so on.
- Keep to 1 request per second, cache every response on disk, and hold the queue in PostgreSQL so a crawl can stop and resume.
- Write with `INSERT ... ON CONFLICT DO NOTHING`, so overlapping crawls are safe to repeat.

## Phase 2: Store and clean

- Three domain tables: `musicians`, `bands` and a `memberships` join table.
- `instrument` belongs to the membership, not the musician, because the same person can play different instruments in different bands.
- Identity is the MusicBrainz ID, never the name. The first schema used unique names, which merged different people who shared one. The fix is documented in [PROJECT_STATE.md](PROJECT_STATE.md).
- A genre allowlist sets the crawl boundary.

## Phase 3: Graph

- Load memberships with a single SQL join and connect every pair of members in each band.
- `nx.shortest_path` returns the chain, and its length is the degree of separation.
- **Checkpoint:** Kurt Cobain → Dave Grohl → John Paul Jones → Jimmy Page, in three degrees.

## Phase 4: API

- FastAPI exposes the graph as JSON and doesn't depend on any particular UI.
- Endpoints list musicians and bands, find a path, and return neighbors.
- The backend can be tested on its own at `/docs` before any frontend work.

## Phase 5: Frontend

- A React and Vite single-page app that calls the API.
- `react-force-graph` draws the network, with hover, click-to-explore and themes.

## Phase 5.5: Ship

- [x] Public repository with documentation and CI
- [x] [Static demo](https://alan-connor.github.io/six-degrees-demo/) on GitHub Pages
- [ ] Automated tests and a tighter CORS policy
- [ ] Hosted deployment of the full application

## Phase 6: Neo4j port (optional)

Load the same data into a graph-native database and compare the two approaches. The shortest path becomes one Cypher query:

```cypher
MATCH p = shortestPath(
  (a:Musician {name: 'Kurt Cobain'})-[*]-(b:Musician {name: 'Jimmy Page'})
)
RETURN p
```

## Where runtime AI fits

Most of the pipeline should stay deterministic: rules, lookups and stable IDs. AI is for interpreting and phrasing data that came from a real source. **It is never the source of facts**, because it can invent band members who don't exist.

Possible uses, safest first:

1. **Extract members from prose** when MusicBrainz has no structured data, by reading a real article.
2. **Answer plain-English questions** by resolving names, letting the graph find the path, and narrating the result.
3. **Suggest genre and era tags** where the source has none.
4. **Help settle ambiguous identities** that stable IDs can't resolve.
5. **Flag suspicious rows** for review.

## Seed data and connected components

`data/rock_memberships_seed.csv` holds 170 memberships across 46 bands and 103 musicians. BFS can only find a path within one connected component, so the seed includes real collaborations that join otherwise separate scenes:

- **The Dirty Mac** (1968): the Beatles, Clapton and the Rolling Stones
- **Kenney Jones**: Faces to The Who
- **Mark Lanegan**: Screaming Trees to Queens of the Stone Age
- **Mirror Ball** (1995): Neil Young with Pearl Jam
- **XYZ** (1981): Jimmy Page with Chris Squire
- **Emerson, Lake & Powell** and **GTR**: metal and Genesis to prog

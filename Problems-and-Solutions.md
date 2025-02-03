# Project Report

## 1. Usage of dotNetRDF
**Problem:**
- Documentation was outdated and incomplete.
- Limited resources available, no YouTube tutorials.

**Solution:**
- We had to figure out the implementation ourselves.
- We documented our findings and created internal resources for future reference.

## 2. Hosting Issues
**Problem:**
- Efficiently hosted backend, but faced challenges with frontend.
- Used secure domains but the backend accessed via HTTP.
- Tried both GitHub Pages and Azure Web App, but faced deployment issues.

**Solution:**
- Decided to use Azure due to its integration options like a proxy for redirecting non-secure data.
- Overcame deployment challenges by learning and executing the process from scratch.

## 3. Data Sources and Ontology Creation
### Initial Steps
**Problem:**
- Requirement to use multiple data types and sources, including: 
  - [DBpedia](https://www.dbpedia.org/resources/)
  - [Wikidata](https://query.wikidata.org/)
  - [Europeana Data Model](https://sparql.europeana.eu/)
  - [The Gazette SPARQL](https://www.thegazette.co.uk/sparql)
  - [The Gazette DevDocs](https://github.com/TheGazette/DevDocs)

- Took time to understand and use these endpoints due to the large datasets and complex query structures.
- Unable to use Europeana, ended up using Wikidata and The Gazette.
- Found ideas from DBpedia for statistics.

### Ontology Creation
**Problem:**
- Dealing with duplicate data was challenging; group by and distinct operations caused timeouts.
- Needed an efficient way to handle scientific and news articles differently.
- Created ontology using Python scripts for better data manipulation.

**Solution:**
- Developed queries with a minimum mandatory data set for displaying fields (image, full work, author).
- Used NLP libraries for language detection and categorization.
- Implemented validation to avoid saving duplicate articles.
- Created IDs that include the article's language for easier identification.
- Used classes and prefixes to format the ontology in TLL, integrating schema.org, Dublin Core, and IPTC.
- Scraped additional data from The Gazette to match our ontology, despite the lack of images.
- Python scripts facilitated the querying and processing of large data sets from endpoints.

### Challenges and Adjustments
- Continuously validated the exported data to prevent duplicates.
- Adjusted queries and scripts iteratively to ensure optimal performance.
- Despite not finding articles with audio or video, compensated by displaying full article content.


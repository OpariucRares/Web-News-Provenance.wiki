# Welcome to the Web-News-Provenance wiki! 
This is a Web application/platform able to model and manage – including operations like query, visualize, recommend,... – the knowledge about [the provenance](https://www.w3.org/TR/prov-primer/) of each online newspaper article, which content could be textual or multimedia (pictures, illustrations, presentations, podcasts – audio files available for streaming, videos,...), possibly available in different languages and structured by using meta-data/classification models like [DCMI](https://www.dublincore.org/specifications/dublin-core/), [ITPC Standards](https://iptc.org/standards/) and [Social Semantic Web Thesaurus](http://vocabulary.semantic-web.at/semweb.html). 

Additional (meta)data could be provided by DBpedia and/or Wikidata. A SPARQL endpoint – exposing RDFa and JSON-LD including [Creative Work](http://schema.org/CreativeWork) concept from schema.org – is also necessary to give access to interesting knowledge (e.g., list fresh editorials concerning a specific topic, show the articles under 4000 words written in English or Spanish about the international IT contests, offer the title + description of the investigations and/or documentaries posted on Web by the Romanian journalists). 

For inspiration, study [Europeana Stories](https://www.europeana.eu/en/stories) and [The London Gazette](https://www.thegazette.co.uk/data).

# Bonuses 
- adopting [SHACL](https://profs.info.uaic.ro/sabin.buraga/teach/courses/wade/web-film.html#week7) to validate RDF data
- using various deep/machine learning and/or blockchain-based techniques
- discussing and adopting methods and/or paradigms regarding the user interaction/experience,
- specifying a set of proper [statecharts](https://statecharts.github.io/) – [details of interest](https://instadeq.com/blog/posts/paper-didnt-read-statecharts-a-visual-formalism-for-complex-systems/),
- considering significant aspects with respect to the interoperability, performance, and/or security of the implemented solution.


# Deliverables 
Here are the main Deliverables of the Project:
1. A public wiki associated to the WADe project repository should record the solution's progress. The content must be available in English language and minimally tagged with project, infoiasi, wade, and web. All project's deliverables must be referred by this wiki.

    - Important links: [Readme Template](https://github.com/Louis3797/awesome-readme-template#readme)
    - Relevant pages from the wiki: [Weekly Progress Updates](https://github.com/OpariucRares/Web-News-Provenance/wiki/Weekly-Progress-Updates)

2. A general (service-oriented) architecture of the Web application + the overall design from the point of view of a software engineer (for example: main modules, software architecture diagrams, input/output data formats, data/task flows, etc.) and concerning the end users.

    - Important links: [Falsehood](https://github.com/kdeldycke/awesome-falsehood) [UI Faces](https://uifaces.co/) [C4 Model](https://c4model.com/) [Design Docs](https://blog.pragmaticengineer.com/rfcs-and-design-docs/)
    - Relevant pages from the wiki: [Project Architecture and Design](https://github.com/OpariucRares/Web-News-Provenance/wiki/Project-Architecture-and-Design), [Knowledge Model and Data Structures](https://github.com/OpariucRares/Web-News-Provenance/wiki/Knowledge-Model-and-Data-Structures), [User Guide](https://github.com/OpariucRares/Web-News-Provenance/wiki/User-Guide) and [Testing and Quality Assurance (if we have time)](https://github.com/OpariucRares/Web-News-Provenance/wiki/Testing-and-Quality-Assurance-(if-we-have-time))

3. An [OpenAPI](https://github.com/OAI/OpenAPI-Specification#readme) specification regarding the REST API – or, alternatively, a schema for the GraphQL API – provided by the project, including various usage examples and pragmatic case studies.
    - Relevant pages from the wiki: [API Documentation](https://github.com/OpariucRares/Web-News-Provenance/wiki/API-Documentation)

4. A [Scholarly HTML](https://w3c.github.io/scholarly-html/) technical report. Its digital content will be equivalent to a minimum 10 printed A4 pages) describing the most significant details about:
    - Internal data structures/models to be used and managed by the Web application.
    - Technical aspects concerning the implemented API(s) – by adopting REST and/or GraphQL – according to the proposed Web system architecture.
    - Considerations regarding the designed/reused RDF-based knowledge model(s) – for example, the expressiveness and real usage of the proposed and/or reused vocabulary, taxonomy or ontology in the context of the developed system.
    - Pragmatic use of external data/knowledge sources – e.g., using various knowledge bases like [Wikidata](https://www.wikidata.org/) and [DBpedia](https://wiki.dbpedia.org/about), plus several non-trivial SPARQL queries of interest. Also, explain how the solution conforms to the [linked data principles](https://profs.info.uaic.ro/sabin.buraga/teach/courses/wade/web-film.html#week9).
    - A user guide of the developed solution – also available as a [Scholarly HTML](https://w3c.github.io/scholarly-html/) document including screen-captures and explaining at least 3 case-studies –, plus a (U)HD-quality video demonstration (duration: 5—7 minutes).
    - Important links: [Technical Writing](https://mcmassociates.io/textbook/) [free-for.dev](https://free-for.dev/) [Mockaroo](https://www.mockaroo.com/)

5. A fully implemented and deployed – e.g. in the cloud – solution of the software project.
    - Relevant pages from the wiki: [Deployment](https://github.com/OpariucRares/Web-News-Provenance/wiki/Deployment)
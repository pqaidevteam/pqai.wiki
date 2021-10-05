This page lists some technical challenges specific to AI-based prior-art searching:

Query understanding

* How to measure the ‘quality’ of a query? How to identify well-formed queries from ill-formed queries?
* How to model and separate the ‘topic’ and ‘details’ in a prior-art search query?
* How to segment a prior-art search query into self-contained feature sub-queries that can be searched independently?
* How to model the logical structure of a prior-art search query (e.g. technical entities and processes described therein and their relationships)?
* How to transform a patent claim into an effective search query?

Search quality and performance

* How to segment a patent corpus so as to minimise the number of segments needed searching for a typical query?
* Which representations for patent documents maximize search accuracy and performance?
* How can patent metadata (e.g. citations and classifications) be leveraged to improve prior-art search performance?
* How to gather, represent, and use ontological knowledge in prior-art searching?

Intuitive and steerable search

* How to formulate the task of relevance feedback for prior-art searching? What type of datasets can be used for training an ML model for it?
* How to impart interpretability to search results (explain/justify why a result came up)?

Ease of assessing results

* How to extract informative passages from the patent’s specification which are relevant for a prior-art search query?
* How to condense (typically large) passages matching a search query?
* How to identify context-independent passages from a patent’s specification?
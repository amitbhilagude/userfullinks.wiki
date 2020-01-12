	1. Azure Search Integration 
		a. .Net SDK
		b. Rest APIs
		c. Existing connector
	2. Lucene Query Synatax for search
	3. Azure Search
		a. Create index
		b. Load data
		c. Search using rest API using API-Key
		d. Monitoring through Azure portal 
	4. Congnative Search
		a. Apply AI to unstructured data to enhance search.e.g Show search text which is within image etc.
		Microsoft demo website jfk
		b. Predefined Skills algorithms to enrich pipeline 
		c. VFU scenarios, Cognative Text: Extract Keywords and enhance search with keyword search, extract data from image
	5. Scale and cost
		a. Start with standard
		b. Price is based on Search unit
			i. Search unit: replica * Partition 
			Replica: improve performance 
			Partition: improve indexing
	6. Security 
		a. Https and TLS 1.2
		b. Data in transit is encrypted with Microsoft managed key. Customer managed key in preview
		c. Create Key only for search( upto 5 keys)
	7. Attach Cognitive search
		a. Price for Keyword extractions
		0-500000-  €1.687 per 1,000 text records
	8. Annotations
		a. Enriched Document
		b. Enrichment Context
	9. Create custom Skills
		a. e.g. call Bing API internally
Enable Incremental Indexing 
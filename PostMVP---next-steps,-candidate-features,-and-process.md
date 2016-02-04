# Data Service postMVP (1-Feb-2016) Next steps, Candidate Features, and process forward



# Next steps: 
1. Prioritization of candidate features (Erich)
done: {4:Hash; 3:Provenance; 6:API Key Provisioning; 1:Tagging; 5:Event Stream, 2:Properties} 

2. Simple use case narratives for top 1 or 2 features (Jon, Matt, Erich, Donald, Darrin, Darin, Casey)
3. Estimates on time, scope, complexity to implement (RAD & Casey)
4. Model out API (Matt)
5. Backfill with development


# PostMVP - Candidate Features

### 1.	Tagging
		-simple text tags
		- initially just files (not all objects, folders/project)
		- search capability
			-research full-text search - choose best tool
		-define from user cases - how will feature be used?

### 2.	Properties
		-focus on Files
		-name/value pairs
		-property templates @ project level
		-search (boolean based)

### 3.	Provenance tracking
		how do we generate a simple research activity, and what resources did it involve?
		-simple W3C specification
			-activity and files
			-“generated” and “uses”
		-graphing/rendering or provenance chain?
			-initial limit to only one project
			-R&D best solution. Neo4J? Other graph library?

### 4.	Hash
		- implement this as a micro service of its own? 
		-offline computation of full file hash
			-MD5, SHA-1
		-compute resources
		-task scheduler (Iron.io ? or duke shared resource)
		-SECURITY considerations/implications of where this runs. Pulling data outside Duke?
		

### 5.	Activity Stream / Event Stream
		-what has happened in my project? Audit trail.
		-event publishing
		-event streaming
		-what events? (plug into a listener)
		-limited to project (for security and PHI-leakage considerations) for now, eventually ROLE-based level
 

### 6.	API key provisioning
		- simple API key
		-Agent based API ey
		-OAuth (server) API key




# Process:

For each of these "work packages" I see the following iterative process to build out and deploy:

1. Draft straw-man "use case(s)" - we will use the slack "use-cases" channel to document/collaborate on these - this will drive the expected outcome of downstream API/UX development.
2. Draft API blueprint based on use case(s).
3. Develop features (API)
    - Ruby test driven development (rspec)
    - Dredd hooks to support API QA process.
4. Mock/develop feature (UX)
5. UX QA/testing (human driven - hopefully minimal if we keep deployments focused)
6. Deploy


A few of the "work packages" have "spikes" which are extensions to the above process:

1. For "tagging" and "properties", we need to investigate integration of full-text search (i.e. Elasticsearch or Solr); if this becomes a considerable hurdle in terms of timeline - we could use the Ruby ActiveRecord supported (SQL-based) search features - trade-off is that this will not serve us well long-term as we incorporate/capture more meta-data.
2. For "provenance" visualization, we need to investigate possible solutions for querying provenance chain and rendering the chain visually;  if we consider something like neo4j, that will require some type of replication of postgres meta-data, this could be a considerable piece of architecture to build out and test, but the trade-off my be worth it.
If we can find a postgres extension that supports "graph" query capabilities, that may be a better approach to get us to an initial provenance offering out of the gate.  I think we need to leverage Dave Burdick to get his thoughts on this one - he has lived through the pain...
3. For "hash" compute infrastructure, I think the consensus for now is this needs to happen on Duke infrastructure inside the firewall.  We need to meet with ORI engineering folks (Chris, Luc, etc.) and come up with plan to provision (or leverage exiting) compute/storage to make this happen.  Alternatively we could leverage OIT infrastructure, but in the end we need something that will be PHI compliant from DHTS perspective.

# The Food Value Network Ontology

An ontology for representing Food Value Networks (FVN) at territorial scale, and for assigning scores that evaluate how agroecological the exchanges between actors and their functional roles are. Published at [agroecologypartnership.github.io/food-value-network-ontology](https://agroecologypartnership.github.io/food-value-network-ontology)

### Purpose and scope of the ontology

This ontology describes the structural architecture of Food Value Networks (FVN) and supports an scored-based evaluation framework to assess them at territorial scales. It focuses on the relationships of agri-food systems, such as local agroecological-based agri-food systems, where value is co-created through Exchanges such as ecological processes, economic relationships, and social interactions among multiple Actors (Fig. 1). The defined vocabularies covers concepts related to territoriality defined by socio-geographical space and relational density rather than single commodities or administrative lines, as well as entities (or clusters) operating across at least part of the food system from production to distribution and/or consumption that intentionally organize around recognizable, shared sustainability, social, or territorial values beyond purely economic interests or bilateral buyer-seller transactions.

The ontology is currently on development in parallel to the advances in the Working Group 3 of T5.3 of the [AGROECOLOGY Partnership](https://www.agroecologypartnership.eu/en).

![Simplified diagram of the Agroecology Value Network Ontology](value-network-simplified.png)

*Figure 1. Simplified diagram of the Food Value Network Ontology. Actors have Functional Roles and Exchanges among them. Both have Scores assigned measuring the level of agroecological adoption. Roles and Exchanges have typologies not shown in this image for simplicity. Created with OntoGraph v2.0.3 in Protégé v5.6.9*.



### TODO

#### Scoring
- [ ] **Scores per agroecological principle.** Today each role/exchange has one overall score (`hasScore` is functional, i.e. at most one value). Scoring against the 13 principles will need an intermediate "assessment" node linking the item assessed, a `Principle` (13 individuals) and a `Score`. `hasScore` will have to be relaxed or replaced then.
- [ ] **Link to the surveys.** How survey questions, responses, dates and respondents feed the scores (provenance) is undefined. Consider modelling the surveys once defined (e.g. as of [The Survey Ontology](https://w3id.org/survey-ontology))

#### Querying and validation
- [ ] **SHACL validation.** OWL works under the open-world assumption: missing data (e.g. an exchange with no receiver or no score) is not flagged as an error. SHACL shapes will be needed to check completeness of the knowledge graphs. Likewise, `rdfs:domain`/`rdfs:range` are inference rules, not checks.

#### Model scope
- [ ] **Exchange types are not disjoint.** One exchange can currently be, e.g., both a `MoneyExchange` and a `ServiceExchange`. Decide whether to make them disjoint; if so, a sale involving goods and payment would be recorded as two exchanges (one product, one money).
- [ ] **Direction convention.** Agree who is "provider" and "receiver" for each exchange type (draft convention: for money, the provider is the payer).
- [ ] **Actor typology.** Not yet defined (Farm, Living Lab, NGO, company...).



### Notes

**Shortcut properties need a reasoner.** `providesExchangeTo` and `receivesExchangeFrom` are defined by property chains. Their triples only exist if a reasoner runs; a plain triple store will return nothing for them. In SPARQL use the explicit paths instead:

- `?a avn:isProviderOf/avn:hasReceiver ?b`  (A provides an exchange to B)
- `?b avn:isReceiverOf/avn:hasProvider ?a`  (B receives an exchange from A)



### License

This work is licensed under a [Creative Commons Attribution 4.0 International License](http://creativecommons.org/licenses/by/4.0/).

[![CC BY 4.0](https://i.creativecommons.org/l/by/4.0/88x31.png)](http://creativecommons.org/licenses/by/4.0/)
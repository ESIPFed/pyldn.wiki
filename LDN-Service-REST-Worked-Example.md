# Introduction
The following commands demonstrate how one would navigate the ESIP LDN REST API

## Discover the inbox
```
lmcgibbn@LMC-056430 ~/Downloads/pyldn(cor) $ curl -I -X GET http://cor.esipfed.org/ldn/
HTTP/1.0 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 3247
X-Powered-By: https://github.com/esipfed/pyldn
Link: <http://cor.esipfed.org/ldn/inbox/>; rel="http://www.w3.org/ns/ldp#inbox", <http://www.w3.org/ns/ldp#Resource>; rel="type", <http://www.w3.org/ns/ldp#RDFSource>; rel="type"
Server: Werkzeug/0.11.11 Python/3.6.5
Date: Sat, 02 Feb 2019 04:31:33 GMT
```

## Request the inbox graph
```
lmcgibbn@LMC-056430 ~/Downloads/pyldn(cor) $ curl -X GET -H'Accept: text/turtle' http://cor.esipfed.org/ldn/inbox/
@prefix : <http://cor.esipfed.org/ont/ldn/inbox/> .
@prefix ldp: <http://www.w3.org/ns/ldp#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xml: <http://www.w3.org/XML/1998/namespace> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<http://cor.esipfed.org/ont/ldn/inbox> a owl:NamedIndividual,
        owl:Ontology,
        ldp:BasicContainer,
        ldp:Container,
        ldp:RDFSource,
        ldp:Resource ;
    rdfs:label "ESIP Linked Data Notifications Inbox Graph"^^rdfs:Literal ;
    rdfs:comment """The ESIP Linked Data Notifications (LDN) Inbox graph represents a registry of LDN submitted to and received through the ESIP LDN service at http://cor.esipfed.org/ldn/inbox/.
The ESIP LDN service uses COR as a storage backend to persist and serve LDN for the ESIP community."""^^rdfs:Literal ;
    rdfs:seeAlso "https://github.com/esipfed/pyldn"^^rdfs:Literal,
        "https://linkedresearch.org/ldn/"^^rdfs:Literal .

ldp:BasicContainer a owl:Class .

ldp:Container a owl:Class .

ldp:RDFSource a owl:Class .

ldp:Resource a owl:Class .
```

## Post a new notification to this inbox
```
lmcgibbn@LMC-056430 ~/Downloads/pyldn(cor) $ curl -i -X POST -d '{ "@context": { "name": "http://schema.org/name", "description": "http://schema.org/description", "image": { "@id": "http://schema.org/image", "@type": "@id" }, "geo": "http://schema.org/geo", "latitude": { "@id": "http://schema.org/latitude", "@type": "xsd:float" }, "longitude": { "@id": "http://schema.org/longitude", "@type": "xsd:float" }, "xsd": "http://www.w3.org/2001/XMLSchema#" }, "name": "The Empire State Building", "description": "The Empire State Building is a 102-story landmark in New York City.", "image": "http://www.civil.usherbrooke.ca/cours/gci215a/empire-state-building.jpg", "geo": { "latitude": "40.75", "longitude": "73.98" } }' -H'Content-Type: application/ld+json' http://cor.esipfed.org/ldn/inbox/
HTTP/1.0 201 CREATED
Content-Type: text/html; charset=utf-8
Location: http://cor.esipfed.org/ldn/inbox/f4a24af13e754884938c8f1ddae0468a
Content-Length: 0
Server: Werkzeug/0.11.11 Python/3.6.5
Date: Sat, 02 Feb 2019 04:31:47 GMT
```

## Retrieve the updated inbox graph showing registered notification
```
lmcgibbn@LMC-056430 ~/Downloads/pyldn(cor) $ curl -X GET -H'Accept: text/turtle' http://cor.esipfed.org/ldn/inbox/
@prefix j.0: <http://www.w3.org/ns/ldp#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xml: <http://www.w3.org/XML/1998/namespace> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

<http://cor.esipfed.org/ldn/inbox/> a j.0:BasicContainer,
        j.0:Container,
        j.0:RDFSource,
        j.0:Resource ;
    j.0:contains <http://cor.esipfed.org/ldn/inbox/f4a24af13e754884938c8f1ddae0468a> .

<http://cor.esipfed.org/ont/ldn/inbox> a owl:NamedIndividual,
        owl:Ontology,
        j.0:BasicContainer,
        j.0:Container,
        j.0:RDFSource,
        j.0:Resource ;
    rdfs:label "ESIP Linked Data Notifications Inbox Graph"^^rdfs:Literal ;
    rdfs:comment """The ESIP Linked Data Notifications (LDN) Inbox graph represents a registry of LDN submitted to and received through the ESIP LDN service at http://cor.esipfed.org/ldn/inbox/.
The ESIP LDN service uses COR as a storage backend to persist and serve LDN for the ESIP community."""^^rdfs:Literal ;
    rdfs:seeAlso "https://github.com/esipfed/pyldn"^^rdfs:Literal,
        "https://linkedresearch.org/ldn/"^^rdfs:Literal .

j.0:BasicContainer a owl:Class .

j.0:Container a owl:Class .

j.0:RDFSource a owl:Class .

j.0:Resource a owl:Class .
```

## Get the content of the brand new notification
```
lmcgibbn@LMC-056430 ~/Downloads/pyldn(cor) $ curl -i -X GET -H'Accept: application/ld+json' http://cor.esipfed.org/ldn/inbox/f4a24af13e754884938c8f1ddae0468a
HTTP/1.0 200 OK
Content-Type: application/ld+json
Content-Length: 837
X-Powered-By: https://github.com/esipfed/pyldn
Allow: GET
Server: Werkzeug/0.11.11 Python/3.6.5
Date: Sat, 02 Feb 2019 04:32:36 GMT

[
  {
    "@id": "_:ub4bL7C1",
    "http://schema.org/description": [
      {
        "@value": "The Empire State Building is a 102-story landmark in New York City."
      }
    ],
    "http://schema.org/geo": [
      {
        "@id": "_:ub4bL8C20"
      }
    ],
    "http://schema.org/image": [
      {
        "@id": "http://www.civil.usherbrooke.ca/cours/gci215a/empire-state-building.jpg"
      }
    ],
    "http://schema.org/name": [
      {
        "@value": "The Empire State Building"
      }
    ]
  },
  {
    "@id": "_:ub4bL8C20",
    "http://schema.org/latitude": [
      {
        "@type": "http://www.w3.org/2001/XMLSchema#float",
        "@value": "40.75"
      }
    ],
    "http://schema.org/longitude": [
      {
        "@type": "http://www.w3.org/2001/XMLSchema#float",
        "@value": "73.98"
      }
    ]
  }
]
```
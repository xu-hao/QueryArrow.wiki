Setting up QueryArrow on Ubuntu 14.04

# Building QueryArrow
1. Install stack

2.

    stack install --only-dependencies

3.

    make gen

4. Install dev packages for sqlite and postgres

5.

    stack build

# Installing databases

CockroachDB beta-20160602:
https://www.cockroachlabs.com/docs/install-cockroachdb.html

Java 8:
http://askubuntu.com/questions/521145/how-to-install-oracle-java-on-ubuntu-14-04

ElasticSearch 2.3.3:
https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-repositories.html

Neo4j 3.0.2:
http://debian.neo4j.org/

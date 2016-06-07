Setting up QueryArrow on Ubuntu 14.04

# Building QueryArrow
1. Install stack

2. Install dependencies

`stack install --only-dependencies`

3. Generate code

`make gen`

4. Install dev packages for sqlite and postgres

5. Build

`stack build`

# Installing databases

## CockroachDB beta-20160602
1. install
https://www.cockroachlabs.com/docs/install-cockroachdb.html
2. start
`cockroachdb start`
3. create db

`cockroachdb sql`

`create database CR`

`set database = CR`

`create table R_META_ACCESS ( meta_id bigint not null, object_id bigint not null, user_id bigint not null, access_type_id bigint not null, create_ts varchar(32), modify_ts varchar(32));`


## Java 8
http://askubuntu.com/questions/521145/how-to-install-oracle-java-on-ubuntu-14-04

## ElasticSearch 2.3.3
https://www.elastic.co/guide/en/elasticsearch/reference/current/setup-repositories.html

## Neo4j 3.0.2
http://debian.neo4j.org/

# Running
## cli
`stack exec QueryArrow test/tdb3-1.json "DATA_NAME_2(x,y)" "x y"`
## zeromq
`stack exec QueryArrow test/tdb3-1.json zmq <address>`

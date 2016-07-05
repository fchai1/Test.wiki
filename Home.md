Client side: 

How to run

1. Download npm from https://nodejs.org/en/download/

2. run in the root of the workspace
npm install; npm start

3. Access the webpage

http://localhost:8000/view1/view1.html



Server side:

Start server

cd server/complete; mvn clean install; java -jar gs-rest-service-0.1.0.jar

Access server through REST API

http://localhost:8080/greeting


5. Install Cassandra

https://www.digitalocean.com/community/tutorials/how-to-install-cassandra-and-run-a-single-node-cluster-on-ubuntu-14-04






CREATE KEYSPACE test WITH replication = {'class': 'SimpleStrategy', 'replication_factor': '1'}  AND durable_writes = true;



How to use cassandra: 

cqlsh


CREATE KEYSPACE "test" WITH replication = {'class': 'SimpleStrategy', 'replication_factor':1};


USE test

CREATE TABLE emp(
        ...    emp_id int PRIMARY KEY,
        ...    emp_name text,
        ...    emp_city text,
        ...    emp_sal varint,
        ...    emp_phone varint
        ...    );


INSERT INTO emp (emp_id, emp_name, emp_city, emp_phone, emp_sal)
        ...    VALUES(1,'ram', 'Hyderabad', 9848022338, 50000);

SELECT * from emp ;

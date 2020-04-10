## Overview

Implement the sequences feature which works as global counters and can be used as auto-increment keys for tables.

The sequences feature works similarly as the one in PostgreSQL.

* Support functionalities:
  * `nextval` function
  * `currval` function
  * `SERIAL` attribute type
* Example usage:
  * `CREATE SEQUENCE my_sequence`;
  * `CREATE TABLE my_table_1 (id INTEGER NOT NULL DEFAULT nextval(‘my_sequence’))`;
  * `CREATE TABLE my_table_2 (id SERIAL)`;

## Scope
Currently, we have established the pipeline of the `CREATE SEQUENCE` and `DROP SEQUENCE` statements.

The implementation has made changes in modules including parser, binder, optimizer, planner, execution, catalog, traffic_cop, network.

We have updated these files:
* Parser:
  * `src/include/parser/parsenodes.h`
  * `src/include/parser/create_statement.h`
  * `src/include/parser/drop_statement.h`
  * `src/include/parser/postgresparser.h`
  * `src/parser/postgresparser.cpp`
  * `test/parser/parser_test.cpp`
* Binder:
  * `src/binder/bind_node_visitor.cpp`
  * `test/binder/binder_test.cpp`
* Optimizer:
  * `src/include/optimizer/optimizer_defs.h`
  * `src/optimizer/query_to_operator_transformer.cpp`
  * `src/include/optimizer/logical_operators.h`
  * `src/optimizer/logical_operators.cpp`
  * `src/include/optimizer/physical_operators.h`
  * `src/optimizer/physical_operators.cpp`
  * `src/include/optimizer/operator_visitor.h`
  * `src/include/optimizer/child_property_deriver.h`
  * `src/optimizer/child_property_deriver.cpp`
  * `src/include/optimizer/rule.h`
  * `src/optimizer/rule.cpp`
  * `src/include/optimizer/rules/implementation_rules.h`
  * `src/optimizer/rules/implementation_rules.cpp`
  * `src/include/optimizer/plan_generator.h`
  * `src/optimizer/plan_generator.cpp`
  * `test/optimizer/logical_operator_test.cpp`
  * `test/optimizer/physical_operator_test.cpp`
  * `test/optimizer/operator_transformer_test.cpp`
* Planner:
  * `src/include/planner/plannodes/plan_node_defs.h`
  * `src/include/planner/plannodes/create_sequence_plan_node.h`
  * `src/planner/plannodes/create_sequence_plan_node.cpp`
  * `src/include/planner/plannodes/drop_sequence_plan_node.h`
  * `src/planner/plannodes/drop_sequence_plan_node.cpp`
  * `src/include/planner/plannodes/plan_visitor.h`
* Execution:
  * `src/include/execution/sql/ddl_executors.h`
  * `src/execution/sql/ddl_executors.cpp`
  * `test/execution/ddl_executors_test.cpp`
* TrafficCop:
  * `src/traffic_cop/traffic_cop_util.cpp`
  * `src/traffic_cop/traffic_cop.cpp`
* Catalog:
  * `src/include/catalog/catalog_defs.h`
  * `src/include/catalog/catalog_accessor.h`
  * `src/catalog/catalog_accessor.cpp`
  * `src/include/catalog/database_catalog.h`
  * `src/catalog/database_catalog.cpp`
  * `test/catalog/catalog_test.cpp`
* Network
  * `src/include/network/network_defs.h`
  * `src/include/network/postgres/postgres_packet_writer.h`

## Architectural Design
The pipeline starts with parsing `CREATE SEQUENCE` query into statement. After binding it, we send the parsed results into optimizer, which will create logical operators and physical operators of the sequence statement, and generate a plan node. The sequence plan node is then executed by DDL executor, which will insert new entries into database catalog.

The `DROP SEQUENCE` pipeline will go through the same process, and delete the corresponding entries from database catalog.

## Design Rationale
The goal of this design is to keep the create and drop pipeline similar to other classes, such as table and index. A sequence’s OID and name are stored in the `pg_class` catalog, just as table and index. Hence we can reuse some code in our implementation. The design of sequence unit tests also takes those of index as a reference.

## Testing Plan
We have added unit tests for each part of the pipeline, which currently include `parser_test`, `binder_test`, `logical_operator_test`, `physical_operator_test`, `operator_transformer_test`, `ddl_executors_test`, `catalog_test`.

We also plan to add more general tests such as integration tests with JUnit. After the functionality is fully setup, we will write benchmarks to test performance against PostgreSQL.

## Trade-offs and Potential Problems
Our implementation currently is able to create and drop sequence names in the `pg_class` catalog. However, the pointers to sequence object and sequence schema remain undefined, as we haven’t considered the metadata of a sequence or a sequence class that holds the current value. To pass the unit tests, we need to temporarily comment out lines 1541 and 1542 in [database_catalog.cpp](https://github.com/adrianchang/terrier/blob/15a9d6f9aa402a95a7876648df80847cf606d843/src/catalog/database_catalog.cpp#L1541), which assert the two pointers are not null.

## Future Work
1. Create `pg_sequence` in database catalog to store sequence metadata. The structure will be similar to PostgreSQL's [`pg_sequence`](https://www.postgresql.org/docs/12/catalog-pg-sequence.html).
2. Implement basic `nextval` and `currval` function with the newly added builtin function feature in this [pull request](https://github.com/cmu-db/terrier/pull/803).
3. Implement the expected behavior for nextval and currval as in the PostgreSQL [documentation](https://www.postgresql.org/docs/12/functions-sequence.html).
4. Implement other features like `minvalue`, `maxvalue`, `increment` to achieve the same behavior as in the PostgreSQL [documentation](https://www.postgresql.org/docs/12/sql-createsequence.html).
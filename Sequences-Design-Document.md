## Overview

Implement the sequences feature which works as global counters that can generate unique sequence numbers.

The sequences feature works similarly as the one in PostgreSQL.

* Support functionalities:
  * Create and drop sequences
  * `nextval` function
  * `currval` function
  * Parameters (`INCREMENT`, `START`, `MINVALUE`, `MAXVALUE`, `CYCLE`)
* Example usage:
```
CREATE SEQUENCE seq INCREMENT BY 2 MINVALUE 3 MAXVALUE 10 START WITH 4 CYCLE;
SELECT nextval('seq') FROM pg_sequence;  -- The FROM clause is required by the current DBMS, where pg_sequence can be replaced with any dummy table
SELECT currval('seq') FROM pg_sequence;
DROP SEQUENCE seq;
```

## Scope
The implementation has made changes in modules including parser, binder, optimizer, planner, execution, catalog, traffic_cop, network, recovery, junit.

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
* Catalog:
  * `src/include/catalog/postgres/pg_sequence.h`
  * `src/include/catalog/catalog_defs.h`
  * `src/include/catalog/catalog_accessor.h`
  * `src/catalog/catalog_accessor.cpp`
  * `src/include/catalog/postgres/builder.h`
  * `src/catalog/postgres/builder.cpp`
  * `src/include/catalog/database_catalog.h`
  * `src/catalog/database_catalog.cpp`
  * `test/catalog/catalog_test.cpp`
  * `src/include/catalog/postgres/pg_proc.h`
* Execution:
  * `src/include/execution/ast/builtins.h`
  * `src/execution/sema/sema_builtin.cpp`
  * `src/include/execution/sql/functions/string_functions.h`
  * `src/execution/sql/functions/string_functions.cpp`
  * `src/include/execution/vm/bytecodes.h`
  * `src/include/execution/vm/bytecode_handlers.h`
  * `src/execution/vm/bytecode_generator.cpp`
  * `src/execution/vm/vm.cpp`
  * `src/include/execution/exec/execution_context.h`
  * `src/include/execution/sql/ddl_executors.h`
  * `src/execution/sql/ddl_executors.cpp`
  * `test/execution/ddl_executors_test.cpp`
* TrafficCop:
  * `src/include/traffic_cop/traffic_cop_defs.h`
  * `src/traffic_cop/traffic_cop_util.cpp`
  * `src/traffic_cop/traffic_cop.cpp`
* Network
  * `src/include/network/network_defs.h`
  * `src/include/network/postgres/postgres_packet_writer.h`
  * `src/include/network/connection_context.h`
  * `src/network/postgres/postgres_protocol_interpreter.cpp`
* Recovery
  * `src/include/storage/recovery/recovery_manager.h`
  * `src/storage/recovery/recovery_manager.cpp`
* JUnit
  * `script/testing/junit/src/SequenceTest.java`

## Architectural Design
The pipeline starts with parsing `CREATE SEQUENCE` query into statement. After binding it, we send the parsed results into optimizer, which will create logical operators and physical operators of the sequence statement, and generate a plan node. The sequence plan node is then executed by DDL executor, which will insert new entries into database catalog.

The `DROP SEQUENCE` pipeline will go through the same process, and delete the corresponding entries from database catalog.

For nextval and currval, we store the "value" in pg_sequence and lastest nextval value of the session in the temp table under temp namspace. The temp namespace will be created and deleted automatically for every session. And for each sequence that session have touched, we store its sequence id and nextval value into a row in the temp table.
To implement the nextval and currval functionality, we follow the builtin function pipeline. And in order to make nextval and currval work as mini transaction, we create a mini transaction whenever a execute a query and pass that mini transaction to nextval and currval by storing in the execution context. 

The mechanism for nextval is first we get the nextval from pg_sequence with sequence oid as index, update the value and stores it in temp table for that session's currval function to use in the future. And for currval, it will scan the temp table to find the sequence nextval we want. Then, we can just return that value.
 
## Design Rationale
The goal of this design is to keep the create and drop pipeline similar to other classes, such as table and index. A sequence’s OID and name are stored in the `pg_class` catalog, just as table and index. Hence we can reuse some code in our implementation. The design of sequence unit tests also takes those of index as a reference.

And for nextval and currval function, we treat it as a mini transaction by create a mini transaction ourself which will immediately commit when the computation is over. And to store the session local value(the latest nextval for a session), we use temp table that's built under temp namespace.

## Testing Plan
We have added unit tests for each part of the pipeline, which currently include `parser_test`, `binder_test`, `logical_operator_test`, `physical_operator_test`, `operator_transformer_test`, `ddl_executors_test`, `catalog_test`.

We also plan to add more general tests such as integration tests with JUnit. After the functionality is fully setup, we will write benchmarks to test performance against PostgreSQL.

## Trade-offs and Potential Problems
Our implementation currently is able to create and drop sequence names in the `pg_class` catalog. However, the pointers to sequence object and sequence schema remain undefined, as we haven’t considered the metadata of a sequence or a sequence class that holds the current value. To pass the unit tests, we need to temporarily comment out lines 1541 and 1542 in [database_catalog.cpp](https://github.com/adrianchang/terrier/blob/15a9d6f9aa402a95a7876648df80847cf606d843/src/catalog/database_catalog.cpp#L1541), which assert the two pointers are not null.

In currval function we need to scan through the temp table to get the desire nextval for a sequence. We might want to build an index for temp table so speed up the searching process.

## Future Work
1. Implement other sequence parameters like `cache` to achieve the same behavior as in the PostgreSQL [documentation](https://www.postgresql.org/docs/12/sql-createsequence.html).
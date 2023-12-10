This page lists the next features that will be developed and included in the driver.

# 4.12.0
- [x] Remove deprecated parameter `version` and other deprecated methods not part of JDBC API (see [here](https://javadoc.io/static/com.ing.data/cassandra-jdbc-wrapper/4.11.0/deprecated-list.html))
- [ ] Use appropriate types in the results sets returned by the functions in `CassandraDatabaseMetadata` in accordance with the JDBC specifications
- [ ] Add support for custom auth providers (see [here](https://docs.datastax.com/en/developer/java-driver/4.2/manual/core/authentication/), [example with Kerberos](https://github.com/instaclustr/cassandra-java-driver-kerberos))
- [ ] Add detailed documentation about JDBC implementation

# 4.13.0
- [ ] Add support for multiple profiles when a configuration file is used (see [here](https://docs.datastax.com/en/developer/java-driver/4.17/manual/core/configuration/))
- [ ] Add simplified support for connections to AWS keyspaces? (also to AstraDB? merging with [Astra JDBC Connector](https://github.com/DataStax-Examples/astra-jdbc-connector) to re-discuss)
- [ ] Support Cassandra 5.1 (planned summer 2024)

# 💡 Ideas
The features listed here could be developed later but without guarantee.
- [ ] Upgrade to JDK 17?
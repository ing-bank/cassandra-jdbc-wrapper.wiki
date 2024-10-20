This page lists the next features that will be developed and included in the driver.

# 4.14.0
- [x] Improve `CassandraDataSource` to support all the properties available via the JDBC URL and limit the constructors parameters to a minimum
- [x] Support for IPv6 (see [#62](https://github.com/ing-bank/cassandra-jdbc-wrapper/pull/62))
- [x] Add support for serial consistency
- [ ] Add simplified support for connections to AWS keyspaces

# Next versions
- [ ] Add simplified support for connections to AstraDB? (merging with [Astra JDBC Connector](https://github.com/DataStax-Examples/astra-jdbc-connector) to re-discuss)
- [ ] Support Cassandra 5.1
- [ ] Add support for `cqlsh` commands `SOURCE`, `COPY FROM/TO`

# 📖 Documentation
- [ ] Add detailed documentation about JDBC implementation

# 💡 Ideas
The features listed here could be developed later but without guarantee.
- [ ] Upgrade to JDK 21?
The wrapper uses Java Driver for Apache Cassandra®. This driver is designed for Apache Cassandra® 2.1+ and DataStax Enterprise (5.0+). So, it will throw "unsupported feature" exceptions if used against an older version of Cassandra cluster.

The following table specifies the compatibility of this JDBC wrapper with different Cassandra clusters:
<table>
<thead>
<tr>
<th>Cassandra JDBC driver version</th>
<th>built on Java Driver</th>
<th>Apache Cassandra®</th>
<th>DataStax Enterprise</th>
<th>DataStax Astra</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="2">≥ 4.13.0</td>
<td rowspan="2">4.18.1</td>
<td>2.1 - 4.x ✅</td>
<td>5.0 - 6.x ✅ </td>
<td rowspan="2">✅</td>
</tr>
<tr>
<td>≥ 5.0 🟨</td>
<td>≥ 7.0 🟨</td>
</tr>
<tr>
<td rowspan="2">4.11.0 - 4.12.0</td>
<td rowspan="4">4.17.0</td>
<td>2.1 - 4.x ✅</td>
<td>5.0 - 6.x ✅ </td>
<td rowspan="4">✅</td>
</tr>
<tr>
<td>≥ 5.0 🟡</td>
<td>≥ 7.0 🟡</td>
</tr>
<tr>
<td rowspan="2">4.10.x</td>
<td>2.1 - 4.x ✅</td>
<td>5.0 - 6.x ✅ </td>
</tr>
<tr>
<td>≥ 5.0 🔶</td>
<td>≥ 7.0 🔶</td>
</tr>
<tr>
<td>4.9.x </td>
<td>4.15.0</td>
<td rowspan="2">2.1 - 4.x ✅</td>
<td rowspan="2">5.0 - 6.x ✅ </td>
<td rowspan="2">✅</td>
</tr>
<tr>
<td>≤ 4.8.0 </td>
<td>≤ 4.15.0</td>
</tr>
</tbody>
</table>

✅ Fully compatible

🟨 Compatibility tested with Cassandra 5.0.0-rc1 and DataStax Entreprise 7.0.0-a.

🟡 Compatibility tested with Cassandra 5.0.0-beta1 and DataStax Entreprise 7.0.0-a.

🔶 Partially compatible: only for support of CQL type `vector` ([CEP-30](https://cwiki.apache.org/confluence/x/OQ40Dw)).


For more information, please check the
[compatibility matrix](https://docs.datastax.com/en/driver-matrix/docs/java-drivers.html) and read the
[driver documentation](https://docs.datastax.com/en/developer/java-driver/latest/).
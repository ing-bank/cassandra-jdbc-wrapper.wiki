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
<th>DataStax HCD (Hyper-Converged Database)</hd>
<th>Amazon Keyspaces</th>
<th>Minimal Java version</th>
</tr>
</thead>
<tbody>
<tr>
<td>5.0.5 → 5.0.6</td>
<td>4.19.4</td>
<td rowspan="9">2.1 - 5.0.x ✅</td>
<td rowspan="12">5.0 - 6.x ✅</td>
<td rowspan="14" style="text-align:center">✅</td>
<td rowspan="3">1.x - 2.x ✅<sup>(e)</sup></td>
<td rowspan="9" style="text-align:center">✅</td>
<td rowspan="3">17</td>
</tr>
<tr>
<td>5.0.1 → 5.0.4</td>
<td>4.19.3</td>
</tr>
<tr>
<td>5.0.0</td>
<td>4.19.2</td>
</tr>
<tr>
<td>4.16.7 → 4.16.8</td>
<td>4.19.4</td>
<td rowspan="11">N/A</td>
<td rowspan="11">8</td>
</tr>
<tr>
<td>4.16.4 → 4.16.6</td>
<td>4.19.3</td>
</tr>
<tr>
<td>4.16.2 → 4.16.3</td>
<td>4.19.2</td>
</tr>
<tr>
<td>4.16.1</td>
<td>4.19.1</td>
</tr>
<tr>
<td>4.15.0 → 4.16.0</td>
<td>4.19.0</td>
</tr>
<tr>
<td>4.14.0</td>
<td rowspan="2">4.18.1</td>
</tr>
<tr>
<td>4.13.x</td>
<td>2.1 - 4.x ✅<br>
≥ 5.0 <sup>(a)</sup> ✅</td>
<td rowspan="5" style="text-align:center">🟨</td>
</tr>
<tr>
<td>4.11.0 → 4.12.0</td>
<td rowspan="2">4.17.0</td>
<td>2.1 - 4.x ✅<br>
≥ 5.0 <sup>(b)</sup> ✅</td>
</tr>
<tr>
<td>4.10.x</td>
<td>2.1 - 4.x ✅<br>
≥ 5.0 <sup>(c)</sup> 🟨</td>
</tr>
<tr>
<td>4.9.x </td>
<td>4.15.0</td>
<td rowspan="2">2.1 - 4.x ✅</td>
<td rowspan="2">5.0 - 6.8.x ✅<br>
≥ 6.9.x <sup>(d)</sup> 🟨</td>
</tr>
<tr>
<td>≤ 4.8.0 </td>
<td>≤ 4.15.0</td>
</tr>
</tbody>
</table>

✅ Fully compatible

🟨 Partially compatible

<sup>(a)</sup> Compatibility tested with Cassandra 5.0.0-rc1.

<sup>(b)</sup> Compatibility tested with Cassandra 5.0.0-beta1.

<sup>(c)</sup> Partially compatible: only for support of CQL type `vector` ([CEP-30](https://cwiki.apache.org/confluence/x/OQ40Dw)).

<sup>(d)</sup> No support of CQL type `vector` ([CEP-30](https://cwiki.apache.org/confluence/x/OQ40Dw)).

<sup>(e)</sup> Compatibility not tested by the maintainers of Cassandra JDBC wrapper.

For more information, please check the
[compatibility matrix](https://docs.datastax.com/en/driver-matrix/docs/java-drivers.html) and read the
[driver documentation](https://docs.datastax.com/en/developer/java-driver/latest/).
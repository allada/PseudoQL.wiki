# Variables
Variables are represented with `@` (at sign) followed by numbers and/or characters (must start with character). Then the developer may assign values to the variables and the library will auto-escape and adjust to the data type of the variables. This is a very safe way to inject unsafe to query the database.

#Examples
<table>
  <tr>
    <th>JS</th>
    <th>Result</th>
  </tr>
  <tr>
    <td><pre>
PQL.getSQL({
  query: 'id:@order_id',
  table: 'order',
  variables: {
    order_id: 5,
  },
});</pre></td>
    <td><pre>
SELECT
	*
FROM "orders"
WHERE
	"orders"."id" = 5
GROUP BY
	"orders"."id"
</pre></td>
  </tr>
  <tr>
    <td><pre>
PQL.getSQL({
  query: 'id:@unknown_var',
  table: 'order',
  variables: {
    order_id: 5,
  },
});</pre></td>
    <td><pre>
SELECT
	*
FROM "orders"
WHERE
	"orders"."id" IS NULL
GROUP BY
	"orders"."id"
</pre></td>
  </tr>
  <tr>
    <td><pre>
PQL.getSQL({
  query: 'id:@order_id',
  table: 'order',
  variables: {
    order_id: 'Uns\"afe\\"D\'At\0a\n',
  },
});</pre></td>
    <td><pre>
SELECT
	*
FROM "orders"
WHERE
	"orders"."id" = 'Uns"afe\\"D\'At\0a\n'
GROUP BY
	"orders"."id"
</pre></td>
  </tr>
</table>

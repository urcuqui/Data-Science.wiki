# Kusto (KQL)

Some operators are
*Search*
+ search -> will search all columns in a table for the value
 + search kind=case_sensitive
 + search in (table1, table2) "value"
 + within a table, you can search a specific column for an exact value}
Perf
| search CounterName=="Available MBytes"
+ Can also search for the value anywhere in the text in the specific column
Perf
| search CounterName:"MBytes"
This searched for a coilumn whose value exactly matched the word Memory
Perf
| search "Memory"

Can also search across all columns using wildcards
``
Perf
| search "*Bytes*"
``

Begins with Bytes then any text after it
``
Perf
| search * startswith "Bytes"
``

Ends with Bytes
``
Perf
| search * endswith "Bytes"
``

Begins with Free, ends with bytes, anything in between
``
Perf
| search "Free*bytes"
``

Searches can be combined logically
``
Perf
| search "Free*bytes" and ("C:" or "D:")
``
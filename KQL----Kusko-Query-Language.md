# Operators

## Search
+ search -> will search all columns in a table for the value
 + search kind=case_sensitive
 + search in (table1, table2) "value"

within a table, you can search a specific column for an exact value
```
Perf
| search CounterName=="Available MBytes"
```

Can also search for the value anywhere in the text in the specific column
```
Perf
| search CounterName:"MBytes"
```

This searched for a column whose value exactly matched the word Memory
```
Perf
| search "Memory"
```

Can also search across all columns using wildcards
```
Perf
| search "*Bytes*"
```

Begins with Bytes then any text after it
```
Perf
| search * startswith "Bytes"
```

Ends with Bytes
```
Perf
| search * endswith "Bytes"
```

Begins with Free, ends with bytes, anything in between
```
Perf
| search "Free*bytes"
```

Searches can be combined logically
```
Perf
| search "Free*bytes" and ("C:" or "D:")
```

## Where

This limits the result set. 
```
Perf
| where TimeGenerated >=ago(1h)
```

Ago says "start right now, then go back in time N quantity

// Can build up the where by adding to it logically

```
Perf
| where TimeGenerated >= ago(1h)
	and CounterName == "Bytes Received/sec"
```

// OR logic is allowed to!

```
Perf
| where TimeGenerated >= ago(1h)
	and (CounterName == "Bytes Received/sec"
	or
	CounterName == "% Processor Time"
	)
```

// Stackable where operators

```
Perf
| where TimeGenerated >= ago(1h)
| where (CounterName ==  "Bytes Received/sec"
	or
	CounterName ==  "% Processor Time"
	)
| where CounterValue > 0
```

// We can simulate search using where

```
Perf
| where * has "Bytes"
```

// we can search for positional matches

```
Perf
| where * hassuffix "Bytes" // At the end
```

```
Perf 
| where * contains "Bytes" // contains and has behave the same
```

// where supports regex as well

```
Perf
| where InstanceName matches regex "[A-Z]:"
```

## Take

It is used to grab a random number of rows from the input data

```
Perf
| take 10
```

// Take can be combined with other language operates

```
Perl
| where TimeGenerated >= ago(1h)
        and CounterName == "Bytes Received/sec"
        and CounterValue > 0 
| take 5
```

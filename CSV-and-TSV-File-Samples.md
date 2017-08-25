## Sample CSV File
```
__key__,Title,Sort,CreatedAt,UpdatedAt
string,string,int,datetime,datetime:noindex
1,"Brave New World",100,"1932-01-01",__current__
2,"The Old Man and the Sea",200,"1952-01-01T15:00:00Z09:00",__current__
```

## Sample TSV File
```
__key__	Title	Sort	CreatedAt	UpdatedAt
string	string	int	datetime	datetime:noindex
1	"Brave New World"	100	"1932-01-01"	__current__
2	"The Old Man and the Sea"	200	"1952-01-01T15:00:00Z09:00"	__current__
```

## Property Names
The first line is property names.

`__key__` is key value of entity.

## Property Types
The second line is property types.

If `:noindex` is attached after type name, the field will not be indexed.

Supported types: 
- `string`
- `int`
- `float`
- `bool`
- `datatime`
- `null`

Unsupported types: 
- `geo`
- `array`
- `key`
- `blob`
- `embed`

In CSV format, all types are not supported.
Please use YAML format for full support for types.

## Entity Values
The third line and blow lines are entities.

`__current__` is replaced by current datetime in execution time.

Supported datetime format:
- `2006-01-02`
- `2006-01-02T15:04:05Z07:00`

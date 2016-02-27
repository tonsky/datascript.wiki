Here an overview of the Datascript API exported for use from Javascript.

DataScript has a dedicated JS API. Here’s a lot of examples: [js tests](https://github.com/tonsky/datascript/blob/master/test/js/tests.js#L101)

### [js public API](https://github.com/tonsky/datascript/blob/master/src/datascript/js.cljs#L61)

Database

```js
db(conn)
init_db(datoms..., schema)
empty_db(schema)
db_with(db, entities)
entity_db(..)
```

Queries

```js
q(query, sources)
pull(db, pattern, eid)
pull_many(db, pattern, eids)

entity(db, eid)
filter(db, pred)
```

Misc

```js
touch(..)
is_filtered(..)
resolve_tempid(tempids, tempid)
index_range(db, attr, start end)
```

Connection

```js
create_conn(schema)
conn_from_db(db)
conn_from_datoms(datoms, schema)
reset_conn(conn, db, tx-meta)
```

Transaction

```js
transact(conn, entities..., tx-meta)
```

Listeners

```js
listen(conn, callback)
unlisten(conn, key)
```

Datoms

```
datoms(db, index, components)
seek_datoms(db, index, components)
```

Unique IDs

```js
squuid()
squuid_time_millis(uuid)
```


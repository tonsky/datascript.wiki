Here an overview of the Datascript API exported for use from Javascript.

DataScript has a dedicated JS api, it’s better to use it. Here’s a lot of examples: [js tests](https://github.com/tonsky/datascript/blob/master/test/js/tests.js#L101)

[js public API](https://github.com/tonsky/datascript/blob/master/src/datascript/js.cljs#L61)

```js
empty_db(schema)
init_db(datoms..., schema)
q(query, sources)
pull(db pattern eid)
pull_many(db, pattern, eids)
db_with(db, entities)
entity(db, eid)

touch // d/touch
entity_db //   d/entity-db
filter  // d/filter
is_filtered // d/is-filtered

create_conn(schema)
conn_from_db // d/conn-from-db
conn_from_datoms
db(conn)

transact(conn, entities..., tx-meta)
reset_conn(conn, db, tx-meta)
listen // d/listen!

unlisten // d/unlisten!

resolve_tempid(tempids, tempid)
datoms(db, index, components)
seek_datoms(db, index, components)

index_range(db, attr, start end)
squuid()
squuid_time_millis(uuid)
```

### datascript.core

You can also use public [core](https://github.com/tonsky/datascript/blob/master/src/datascript/core.cljc) API directly, however this is NOT recommended.

```js
q // dq/q
entity(db eid)
entity_db(entity)

datom(e, a, v, tx, added)

pull(db, selector, eid)
pull_many(db, selector, eids)
touch de/touch

empty_db(schema)
init_db(datoms, schema)

datom_QMARK_ // db/datom?
db_QMARK_ // db/db?
tx0 // db/tx0
filter(db pred)
with(db tx-data tx-meta)
db_with(db tx-data)
datoms(db index c1 c2 c3 c4])
seek_datoms(db index c1 c2 c3 c4)

index_range(db attr start end)
entid // db/entid

conn_QMARK_(conn)
conn_from_db(db)
  (atom db :meta { :listeners (atom {}) }))

conn_from_datoms(datoms schema)

create_conn(schema)

transact_BANG_(conn tx-data tx-meta)
reset_conn!(conn db tx-meta)
listen_BANG_(conn callback)
listen_BANG_(conn key callback)

unlisten_BANG_(conn key)
tempid(part x)
resolve_tempid(_db tempids tempid)

db(conn)

transact(conn tx-data tx-meta)

transact_async()
squuid(msec)
squuid_time_millis(uuid)
```
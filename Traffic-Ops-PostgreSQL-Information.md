As part of the Traffic Ops extension, there is some new information in the PostgreSQL database.  First, there is a new type, called `config_lines_diffs`, which is defined to contain the name of the config file, an array of lines in the database, but not in the local, and an array of lines in the local, but not in the database.

<pre>                   Composite type "public.config_lines_diffs"
    Column    |            Type             | Modifiers | Storage  | Description
--------------+-----------------------------+-----------+----------+-------------
 name         | text                        |           | extended |
 db_lines     | text[]                      |           | extended |
 local_lines  | text[]                      |           | extended |
 last_checked | timestamp without time zone |           | plain    |
</pre>

There is a new table to hold this information, which is indexed by server ID.  I don't know if this is the best option, however.  Each element in the array of `config_lines_diffs` is for each config file used.

<pre>                               Table "public.config_diffs"
    Column    |         Type         | Modifiers | Storage  | Stats target | Description
--------------+----------------------+-----------+----------+--------------+-------------
 server_id    | bigint               | not null  | plain    |              |
 config_diffs | config_lines_diffs[] |           | extended |              |
Indexes:
    "config_diffs_pkey" PRIMARY KEY, btree (server_id)
</pre>
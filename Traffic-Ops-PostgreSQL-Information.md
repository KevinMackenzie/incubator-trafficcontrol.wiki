As part of the Traffic Ops extension, there is some new information in the PostgreSQL database.  After looking up how these kinds of many-to-many relationships work in PostgreSQL, I figured out that a good table would be one of configuration differences entries, each referencing the `server_id` of which server it came from, and the `config_name` of the file name the report is from. 

<pre>                                                                 Table "public.config_diffs"
       Column       |            Type             |                            Modifiers                             | Storage  | Stats target | Description
--------------------+-----------------------------+------------------------------------------------------------------+----------+--------------+-------------
 config_id          | integer                     | not null default nextval('config_diffs_config_id_seq'::regclass) | plain    |              |
 server_id          | integer                     |                                                                  | plain    |              |
 config_name        | text                        | not null                                                         | extended |              |
 db_lines_missing   | text[]                      |                                                                  | extended |              |
 disk_lines_missing | text[]                      |                                                                  | extended |              |
 last_checked       | timestamp without time zone | not null                                                         | plain    |              |
Indexes:
    "config_diffs_pkey" PRIMARY KEY, btree (config_id)
Foreign-key constraints:
    "config_diffs_server_id_fkey" FOREIGN KEY (server_id) REFERENCES server(id) ON UPDATE CASCADE ON DELETE CASCADE
eign-key constraints:
    "config_diffs_server_id_fkey" FOREIGN KEY (server_id) REFERENCES server(id) ON UPDATE CASCADE ON DELETE CASCADE
 
</pre>

This was the resource I used to make this design:
https://stackoverflow.com/questions/9789736/how-to-implement-a-many-to-many-relationship-in-postgresql/9790225#9790225
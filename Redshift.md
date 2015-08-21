### ### # get running sql process id
select pid, trim(user_name), starttime, substring(query,1,40) 
from stv_recents
where status='Running';

cancel 2225;


# check primary key or foreign key in schema:
SELECT c.nspname,b.relname AS TABLE_NAME,
                        d.attname AS COLUMN_NAME
                        FROM pg_catalog.pg_constraint a
                        JOIN pg_catalog.pg_class b
                        ON(a.conrelid=b.oid)
                        JOIN pg_catalog.pg_namespace c
                        ON(a.connamespace=c.oid)
                        JOIN pg_catalog.pg_attribute d
                        ON(d.attnum = ANY(a.conkey) AND a.conrelid=d.attrelid)
                        WHERE a.contype='f' and nspname='xxlq'

# check if table needs vacuum by comparing the two numbers returned below:

select trim(name) tablename, sum(rows)
from stv_tbl_perm where name='mm_standard' group by name; 

select count(*) from xxlq.mm_standard; 

# check vacuum progress

select * from svv_vacuum_progress;

# check table size
select trim(pgdb.datname) as Database,
    trim(a.name) as Table,  ((b.mbytes/part.total::decimal)*100)::decimal(5,2) as pct_of_total, b.mbytes, b.unsorted_mbytes
    from stv_tbl_perm a
    join pg_database as pgdb on pgdb.oid = a.db_id
    join (select tbl, sum(decode(unsorted, 1, 1, 0)) as unsorted_mbytes, count(*) as mbytes
    from stv_blocklist group by tbl) b on a.id=b.tbl
    join ( select sum(capacity) as  total
      from stv_partitions where part_begin=0 ) as part on 1=1
    where a.slice=0
    order by 3 desc, db_id, name;


# Example for Controlling User and Group Access

This example creates user groups and user accounts and then grants them various privileges for an Amazon Redshift database that connects to a web application client. This example assumes three groups of users: regular users of a web application, power users of a web application, and web developers.

Create the groups where the user accounts will be assigned. The following set of commands creates three different user groups:

create group webappusers;

create group webpowerusers;

create group webdevusers;
Create several database user accounts with different privileges and add them to the groups.

Create two users and add them to the WEBAPPUSERS group:

create user webappuser1 password 'webAppuser1pass' in group webappusers;

create user webappuser2 password 'webAppuser2pass' in group webappusers;

Create an account for a web developer and adds it to the WEBDEVUSERS group:

create user webdevuser1 password 'webDevuser2pass'
in group webdevusers;
Create a superuser account. This user will have administrative rights to create other users:

create user webappadmin  password 'webAppadminpass1'
createuser;
Create a schema to be associated with the database tables used by the web application, and grant the various user groups access to this schema:

Create the WEBAPP schema:

create schema webapp;
Grant USAGE privileges to the WEBAPPUSERS group:

grant usage on schema webapp to group webappusers;
Grant USAGE privileges to the WEBPOWERUSERS group:

grant usage on schema webapp to group webpowerusers;
Grant ALL privileges to the WEBDEVUSERS group:

grant all on schema webapp to group webdevusers;
The basic users and groups are now set up. You can now make changes to alter the users and groups.

For example, the following command alters the search_path parameter for the WEBAPPUSER1.

alter user webappuser1 set search_path to webapp, public;

The SEARCH_PATH specifies the schema search order for database objects, such as tables and functions, when the object is referenced by a simple name with no schema specified.

You can also add users to a group after creating the group, such as adding WEBAPPUSER2 to the WEBPOWERUSERS group:

alter group webpowerusers add user webappuser2;
create group webdevusers;

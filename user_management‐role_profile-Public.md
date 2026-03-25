# previlege 1. system prevelege and object prevelege previlege

to view number of table inside user

'select owner, table_name from dba_tables where owner='WHALE';'

# create user sha3 and assign default tablespae sha

'create user sha3 identified by sha3 default tablespace sha;'

# assign quota to sha2

'alter user sha3 quota 1g on sha;'

# grant session previlege to sha

'grant create session to sha2;'


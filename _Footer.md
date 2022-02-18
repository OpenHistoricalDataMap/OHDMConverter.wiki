## Known Errors and their fix
### Windows
`The authentication type 10 is not supported. Check that you have configured the pg_hba.conf ... `

goto dircetory of PostGreSQL, for example: `'C:\Program Files\PostgreSQL\14\data'`<br>
* postgresql.conf change entry `password_encryption = scram-sha-256` to `password_encryption = md5`<br>
* pg_hba.conf change all entries in row 'METHOD' to md5

open a sql shell and change password: `ALTER USER postgres WITH PASSWORD 'postgres';`
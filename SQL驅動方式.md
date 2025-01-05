# Relational DBMS: PSQL, MySql
SQLALCHEMY_DATABASE_URI = '{}://{}:{}@{}:{}/{}'.format(
    DB_ENGINE,
    DB_USERNAME,
    DB_PASS,
    DB_HOST,
    DB_PORT,
    DB_NAME
) 

SQLALCHEMY_DATABASE_URI = 'mysql+pymysql://{}:{}@{}:{}/{}'.format(
    DB_USERNAME,
    DB_PASS,
    DB_HOST,
    DB_PORT,
    DB_NAME
)
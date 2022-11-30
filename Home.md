Welcome to the housekeeping-database wiki!

# Housekeeping-database

This is a python script that subscribes to HOPSKOTCH topics and then uses SQLalchemy to instantiate a database where HOPSKOTCH message metadata and the payloads are stored. It requires the ‘sqlalchemy’ and ‘hop.io’ packages.

## The database schema:

CREATE TABLE IF NOT EXISTS "Streamed_Messages" (
	uid INTEGER NOT NULL, 
	topic VARCHAR NOT NULL, 
	timestamp INTEGER, 
	payload VARCHAR, 
	PRIMARY KEY (uid)
);

## The config file (toml):

[log]

filename = name of logfile

level = python logger loglevel


[sql]

file = name of database file

rdms = database type e.g., PostgreSQL

dbapi = python to databse api

echo = sqlalchemy logging toggle

pool_pre_ping = sqlalchemy pool setting

future = sqlalchemy version update toggle


[hop]

username = service account username

hostname = hopskotch hostname

groupname = service account groupname

port = port to use with HOPSKOTCH

until_eos = hopscotch ‘eos’ toggle 

admin_topics = hopscotch topics to omit e.g., ‘hopbeat’





## The script logic:

-	Create sqlalchemy session
    def create_session(self):
    
        """Creates an sqlalchemy 'lazy connection' to the database and 
        implicitly begins a session.
        
        Agrs:
            url: The sqlalchemy connection url of the database to be opened.
            
        Returns:
            An sqlalchemy.orm session as a :class:'Session' instance.
            
        """

-	Open a HOPSKOTCK stream:

def create_current(self):
        
        """Creates an open connection to the Hopskotch event stream with 
        established defaults.
        
        Args:
            url: The HOPSKOTCH url to the stream to be opened.
            
        Returns:
            The hop.io connection to the client as a :class:'Consumer'
            instance.
        
        """

-	Read message and insert metadata, payload into database:

def insert_messages(session, current):
        
    """Consumes message, metadata from HOPSKOTCH and commits 
    metadata.topic, metadata.timestamp, and message to the database.
    
    Args:
        session: The sqlalchemy.orm session as a :class:'Session' instance.
        current: The opened hop.io stream as a :class:'Consumer' instance.
    """

-	Script continuously cycles through the logic to account for database and HOPSKOTCH connection issues



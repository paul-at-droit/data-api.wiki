# Overview

A data storage API for storing all Droit decision logic. It can:
- Store arbitrarily-formatted data, along with metadata describing that data (which again, can be of an arbitrary format). It is likely that both data and metadata will be of type Map(<String>,<Object>)
- Provide read and write access to the data, identifying atomic chunks of data via an ID
- Provide a versioning mechanism via simple checkIn/checkOut semantics
- Provide a full history of all versions, and allow access to every version of a data unit via a commit ID
- Allow tagging of specific commits by human-readable tags

# Description

Objects are identified by an `ObjectID`, and commits by a `CommitID`. The internal form of each is defined by the implementation, and both can have external String representations.

    public interface ObjectID {
    
        public String toString();
    }
    
    public interface CommitID extends ObjectID {
    
        String getIdString();
    }

Data are stored in atomic units represented by a `DescribedObject`:

    public interface DescribedObject {
    
        /**
         * The ID of this DescribedObject.
         * 
         * @return the ID
         */
        ObjectID getID();

        /**
         * The stored data.
         * @return the object
         */
        public Object getData();
    
        /**
         * The metadata associated with the data.
         * @return the object
         */
        public Object getMetaData();
    
        /**
         * The version ID of the data.
         * @return the version
         */
        CommitID getVersion();
    }

The store itself is represented by a DataStore interface.


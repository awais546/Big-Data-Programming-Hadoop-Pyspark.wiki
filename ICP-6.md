# Apache Lucene and Solr

In Data Science especially Big Data the most important thing is data collection, data cleaning and data query. Apart from Hadoop Lucene and Solr mainly focus on query of data, finding specific data, cleaning large data and indexing of of the data.

In the Lab our main task was to get to know the working of Lucene and Solr by making an example project and running the commands on it to see the hands on example of how this works.

There is a web interface of Solr which helps in querying the data more easily as the user interface allows us to write the query directly on the data set.
The screenshot below shows the interface of website of Solr.

![](https://user-images.githubusercontent.com/44099157/65827265-04f8f480-e256-11e9-999f-0909818eb37c.JPG)

Below are the commands which are used to make a config file which is further automatically imported in the Solr.
* **solrctlinstancedir--generate  $HOME/logs_config**
* **solrctlcollection --create logNew2 -c logs_config**

![](https://user-images.githubusercontent.com/44099157/65827293-55705200-e256-11e9-96c0-7837ebbcc3ed.JPG)

## Tasks

The tasks in the class are as follows.
1. Import the data set in the Solr
       * Books Data Set 
         **https://github.com/apache/lucene-solr/blob/master/solr/example/exampledocs/books.csv**

       * Films Data Set
         **https://github.com/apache/lucene-solr/blob/master/solr/example/films/films.csv**
2. Apply queries on the dataset (5 Each)

## BOOKS
The queries applied on the Books Dataset are as follows.
* **Select All**

![](https://user-images.githubusercontent.com/44099157/65827145-dcbcc600-e254-11e9-91cb-bf8269eddb0b.JPG)

* **Start and End Row**

![](https://user-images.githubusercontent.com/44099157/65827146-dcbcc600-e254-11e9-87fa-603353e3b07e.JPG)

* **Find by Name**

![](https://user-images.githubusercontent.com/44099157/65827143-dc242f80-e254-11e9-83ef-30931dce0bc6.JPG)

* **Proximity Search**

![](https://user-images.githubusercontent.com/44099157/65827144-dc242f80-e254-11e9-99ed-a15e52ee5826.JPG)

* **Boosted Query**

![](https://user-images.githubusercontent.com/44099157/65827142-dc242f80-e254-11e9-98b4-1dfe2f88885e.JPG)

## FILMS
The Queries applied on the Films Data Set are as follows.

* **Filter Specific Fields**

![](https://user-images.githubusercontent.com/44099157/65827148-dcbcc600-e254-11e9-868c-45ed69c5f460.JPG)

* **Filter By Boolean Search**

![](https://user-images.githubusercontent.com/44099157/65827149-dcbcc600-e254-11e9-82db-c7aaab99d420.JPG)

* **CSV Format**

![](https://user-images.githubusercontent.com/44099157/65827150-dcbcc600-e254-11e9-873d-8f81c423a83d.JPG)

* **XML Format**

![](https://user-images.githubusercontent.com/44099157/65827151-dcbcc600-e254-11e9-9720-9e424b57c88d.JPG)


# Lab Review


* The purpose of this lab is to use different ActiveRecord associations and learning what these associations give your objects access to.

* Focus on has\_many relationship means your table needs a foreign_key

- Artist knows about its Genres and Songs
- Songs know about its Genres and Artist
- Genre knows about artists and songs


### Migrations:
* Files stored in the db/migrations directory
* Naming Convention - If file name is 
	```01_create_songs.rb```
	then the class defined in the file MUST be
	```CreateSongs```
* To run your migrations ```rake db:migrate```




### Associations
* 3 types : ```has_many```, ```has_many through```, ```belongs_to```

#####belongs_to
* If your model ```BELONGS_TO```  something than it MUST have the foreign key of what it belongs to.

#####has\_many 
*  If 'artist' ```has_many``` of 'songs' then 'songs' ```belongs_to``` 'artist'

#####has_many through
* In the case of a many to many relationship, you must create a JOIN table. 
 	A Join table maps two or more tables together by referencing the primary keys of each data table. In this lab an ```Artist has\_many genres through Songs```




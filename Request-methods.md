All of this methods return data from Allociné in a AlloData object or an array (if AlloData class does not exist), or false and throw an ErrorException when there is an error.
HTTP requests are do with php_curl (default) or file_get_contents (if php_curl isn't installed with php).

Methods:
========

`AlloHelper::search( string $q [, int $page [, int $count [, bool $sortMovies [, array $filter [, &$url ]]]]] )`
----------------------------------------------------------------------------------------------------------------
Search some data on Allociné with keywords.

+ `string $q` : keywords (need more than one character) ;
+ `int $page = 1` : result page ;
+ `int $count = 10` : maximum number of results per page ;
+ `bool $sortMovies = false` : Reorganize or not the films according to the similarity between the title and the search string `$q` (Results are in _'movieSorted'_) ;
+ `array $filter = array()` : Filter results to gain speed. May be filled with "movietheater", "movie", "theater", "person", "news", "tvseries", "location", "character", "video" or "photo" ;
+ `&$url = null` : A reference to the URL used.

`AlloHelper::reviewlist( int $code [, string $filter [, string $type [, int $count [, int $page [, &$url ]]]]] )`
----------------------------------------------------------------------------------------------------------------
Get the reviews of spectators or of press about a movie or a TV series.

+ `int $code` : Code of the movie or the TV serie ;
+ `string $filter = 'press'` : Get rewiews from press or from spectators -> "public" ;
+ `string $type = 'movie'` : The data type ("movie" or "tvseries") which corresponds to the code `$code` ;
+ `int $count = 10` : maximum number of results per page ;
+ `int $page = 1` : result page ;
+ `&$url = null` : A reference to the URL used.


# Information Architecture

IA is based on the data available from the TMDB APIs.

## Media Types
We have 3 media type that makes the main navigation level on all pages.
* Movies
* TV Shows
* People

## Media categories
Each media has the following categories:
* Movies
  * Tranding
  * Upcoming
  * Top Rated
  * Popular
  * Now Playing
  * Latest (just a single medium)
* TV Shows
  * Tranding
  * Popular
  * Top Rated
  * On The Air
  * Airing Today
  * Latest (just a single medium)
* People
  * Popular
  * Latest

## Dicover
* Movie Discover: Discover movies by different types of data like average rating, number of votes, genres and certifications.
  https://developers.themoviedb.org/3/discover/movie-discover

* TV Discover: Discover TV shows by different types of data like average rating, number of votes, genres, the network they aired on and air dates.
  https://developers.themoviedb.org/3/discover/tv-discover


## Search
It's possibile to search separately for Movies, TV Shows, or People, or perform a multi-search on all media types in a signle request.


## Media details

* Movies
  * Credits
    * Cast
    * Crew
  * Images
  * Videos
  * Reviews
  * Rating
  * Alternative titles
  * Keywords
  * Similar Movies
  * Recommendations

* TV Shows
  * Credits
    * Cast
    * Crew
  * Last episode to air
  * Next episode to air
  * Seasons (example: https://www.themoviedb.org/tv/1399-game-of-thrones/seasons )
    * Episodes
  * Images
  * Videos
  * Reviews
  * Alternative titles
  * Keywords
  * Similar TV Shows
  * Recommendations
  * Episode Groups
  * Content Rating
  * Screened Theatrically

* TV Seasons (example: https://www.themoviedb.org/tv/1399-game-of-thrones/seasons )
  * Episodes
    * Episode Crew
    * Episode Guest Stars
    * Videos
    * Images

* People
  * Movie credits
  * TV credits
  * Movies & TV credits (combined)
  * Images
  * Tagged Images
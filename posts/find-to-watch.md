# Find to Watch

Spotify Blend for movies

On my sports high school campus we had a lot of movie nights, and picking the movie was always hard: *“No I've already seen that one”*, *“I can't watch too scary movies”*, *“Trust me, City of God is the best”*, *“No foreign languages please”*. What we often did: everyone recommended 3 movies, then we voted. Find to Watch would run that vote for friends or a couple, and add movies that match everyone's taste.

Today people ask ChatGPT, which misses what the group feels like, gives generic suggestions and recommends movies on streaming services they don't have. When a pick turns out bad, whoever pushed for it hardest gets the blame.

## How it works

1. **Session:** one person creates it and invites friends by link or code.
2. **Taste profile:** each person picks movies they like and feel like watching tonight, or connects their IMDB ratings instead.
3. **Nominations:** each person puts a few movies straight into the vote pool.
4. **Recommendations:** the system adds movies that match the group's combined taste profiles to the pool.
5. **Vote:** everyone votes anonymously. The result is a ranked list that shows which streaming services have each movie.

## Feasibility

The data for group recommendations already exists on IMDB. A recommendation engine could use collaborative filtering on IMDB ratings: *“People who rate this movie highly (relative to their other ratings) also tend to rate these movies highly.”* Streaming availability could come from an API like JustWatch.

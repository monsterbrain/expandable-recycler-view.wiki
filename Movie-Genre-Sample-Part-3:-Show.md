Using the previously created RecyclerView Adapter, we assign it to the recyclerview

```kotlin
        val movieListAdapter = MovieListAdapter(getMovieList())
        recyclerView.adapter = movieListAdapter
        recyclerView.layoutManager = LinearLayoutManager(this)
```

## Sample Data Functions

```kotlin
    private fun getMovieList(): List<ExpandableGroup<Movie>> {
        return listOf(
            makeActionMovieGenre(),
            makeComedyMovieGenre(),
            makeAnimationMovieGenre()
        )
    }

    private fun makeActionMovieGenre(): ExpandableGroup<Movie> {
        return Genre("Action Movies",
            getActionMovies(),
            R.drawable.ic_action_black_24dp) as ExpandableGroup<Movie>
    }

    private fun makeComedyMovieGenre(): ExpandableGroup<Movie> {
        return Genre("Comedy Movies",
            getComedyMovies(),
            R.drawable.ic_comedy_black_24dp) as ExpandableGroup<Movie>
    }

    private fun makeAnimationMovieGenre(): ExpandableGroup<Movie> {
        return Genre("Animation Movies",
            getAnimationMovies(),
            R.drawable.ic_animation_black_24dp) as ExpandableGroup<Movie>
    }

    private fun getActionMovies() = listOf(Movie("Die Hard"), Movie("Indiana Jones"), Movie("Wanted"))
    private fun getComedyMovies() = listOf(Movie("Charlie Chaplin"), Movie("Bugs Bunny"), Movie("Dumb and Dumber"))
    private fun getAnimationMovies() = listOf(Movie("Wall E"), Movie("Finding Nemo"), Movie("Shrek"))
```
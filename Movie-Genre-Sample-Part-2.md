## Done so far
- Movie & Genre Model classes
- Movies & Genre ViewHolder

## Now the ListAdapter
List Adapter actually creates the GroupViewHolder and ChildVIewHolder. So there are Two onCreate and onBind methods. One for each group & Child item.

1. Extend the ExpandableRecyclerViewAdapter
```kotlin
class MovieListAdapter(list: List<ExpandableGroup<Movie>>):
    ExpandableRecyclerViewAdapter<GenreGroupViewHolder, MovieViewHolder>(list) {
    // onCreate and onBind Codes
}
```

2. Inside, groupViewHolder methods looks like this. Just inflation and binding.
```kotlin
    override fun onCreateGroupViewHolder(parent: ViewGroup, viewType: Int): GenreGroupViewHolder {
        val view = LayoutInflater.from(parent.context)
            .inflate(R.layout.list_item_genre, parent, false)
        return GenreGroupViewHolder(view)
    }

    override fun onBindGroupViewHolder(
        holder: GenreGroupViewHolder, flatPosition: Int,
        group: ExpandableGroup<*>
    ) {
        holder.setGenreTitle(group)
    }
```
3. ChildViewHolder methods looks like this.
```kotlin
    override fun onCreateChildViewHolder(parent: ViewGroup, viewType: Int): MovieViewHolder {
        val view: View = LayoutInflater.from(parent.context)
            .inflate(R.layout.list_item_movie, parent, false)
        return MovieViewHolder(view)
    }

    override fun onBindChildViewHolder(
        holder: MovieViewHolder, flatPosition: Int,
        group: ExpandableGroup<*>, childIndex: Int
    ) {
        val movie: Movie? = (group as Genre).items[childIndex]
        movie?.title?.let { holder.setTitle(it) }
    }
```

## [Next : Finishing Up](https://github.com/monsterbrain/expandable-recycler-view/wiki/Movie-Genre-Sample-Part-3:-Show)
Now It's just a matter of providing data to the Adapter and assigning to recyclerview.

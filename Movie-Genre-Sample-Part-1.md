Make sure you have gone through the Setup.

## Starter Project with library included : [DOWNLOAD HERE](https://drive.google.com/file/d/15dVrIHDhND04rOovwtCJJ0AD6oYuokjT/view?usp=sharing)

## What we need
- Movie Genre Listing
- Movies inside each genre on expansion

## Here we Go
1. Create **Movie Model** Class
```kotlin
class Movie(private val title: String?) : Parcelable {
   // auto generated code
}
```
2. Create **Movie Genre** Expandable group Class. It holds the list of movies under this genre
```kotlin
class Genre(
    val name: String?,
    val movieList: List<Movie?>?,
    val iconId: Int
) : ExpandableGroup<Movie?>(name, movieList)
```
3. Create **Group ViewHolder** and **Child ViewHolder**

a. GenreGroupViewHolder
_View Layout_

<img src='https://raw.githubusercontent.com/monsterbrain/expandable-recycler-view/monsterbrain-wiki-files/studio64_gn2GMCjOY7.png' width=400)/>

```kotlin
class GenreGroupViewHolder(itemView: View) : GroupViewHolder(itemView) {

    private val genreName: TextView = itemView.findViewById(R.id.nameTxt)
    private val arrow: ImageView = itemView.findViewById(R.id.arrowImg)
    private val icon: ImageView = itemView.findViewById(R.id.genreIconImg)

    fun setGenreTitle(genre: ExpandableGroup<*>) {
        if (genre is Genre) {
            genreName.text = genre.getTitle()
            icon.setBackgroundResource(genre.iconId)
        }
    }
}
```
b. MovieViewHolder (ie childHolder)

_view layout xml_

<img src='https://github.com/monsterbrain/expandable-recycler-view/blob/monsterbrain-wiki-files/studio64_oYBj34Hi7H.png?raw=true' width=400/>

```kotlin
class MovieViewHolder(itemView: View) : ChildViewHolder(itemView) {
    private val textView = itemView.findViewById<TextView>(R.id.movieTitleText)

    fun setTitle(name: String) {
        textView.text = name
    }
}
```

## [Part 2: List Adapter](https://github.com/monsterbrain/expandable-recycler-view/wiki/Movie-Genre-Sample-Part-2)

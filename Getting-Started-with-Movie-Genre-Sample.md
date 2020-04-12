Make sure you have gone through the Setup.

## What we need
- Movie Genre Listing
- Movies inside each genre on expansion

1. Create **Movie Model** Class
```kotlin
class Movie(private val title: String?) : Parcelable {
   // auto generated code
}
```
2. Create **Movie Genre** Expandable group Class
```kotlin
class Genre(
    val name: String?,
    val movieList: List<Movie?>?
) : ExpandableGroup<Movie?>(name, movieList)
```

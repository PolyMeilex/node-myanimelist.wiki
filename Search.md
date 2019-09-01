#### For more info visit [https://jikan.docs.apiary.io/#reference/0/search](https://jikan.docs.apiary.io/#reference/0/search)

To search you need to create search object, like that:
```ts
Mal.search();
```
And then you can choose type of search
```ts
Mal.search().anime({ q: "Fate", page: 2 });
Mal.search().manga({ q: "Fate" });
Mal.search().person({ q: "Fate" });
Mal.search().character({ q: "Fate" });
```
Each of those functions returns promise

## Posible Search Parameters
```ts
SearchParameters {
	q?:  string;
	page?:  number;
	type?:  AnimeType  |  MangaType;
	status?:  AnimeStatus  |  MangaStatus;
	rated?:  Rating;
	genre?:  AnimeGenre  |  MangaGenre;
	score?:  number;
	start_date?:  string;
	end_date?:  string;
	genre_exclude?:  0  |  1;
	limit?:  number;
	order_by?:  AnimeOrderBy  |  MangaOrderBy;
	sort?:  Sort;
	producer?:  number;
	magazine?:  number;
	letter?:  string;
}
```
[AnimeGenres](https://github.com/PolyMeilex/node-myanimelist/wiki/Genre#anime-genres)  
[MangaGenres](https://github.com/PolyMeilex/node-myanimelist/wiki/Genre#manga-genres)

## Example 
```js
let type = Mal.types.AnimeType.tv;
let status = Mal.types.AnimeStatus.completed;
let rated = Mal.types.Rating.pg13;
let genre = Mal.types.AnimeGenre.action;
let order_by = Mal.types.AnimeOrderBy.score;
let sort = Mal.types.Sort.descending;
Mal.search().anime({ 
	q: "Fate",
	type,
	status,
	rated,
	genre,
	order_by,
	sort
})
.then(res => res.data)
.then(searchJson => searchJson.results[0])
```


NOTE: MyAnimeList only processes queries with a minimum of 3 letters.
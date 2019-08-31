#### For more info visit [https://jikan.docs.apiary.io/#reference/0/anime](https://jikan.docs.apiary.io/#reference/0/anime)

To get anime you need to create anime object, like so:
```ts
let anime = Mal.anime(id);
```
And then you can use anime object multiple times to get desired information.
```ts
anime.info();
anime.charactersStaff();
anime.episodes(page?);
anime.news();
anime.pictures();
anime.videos();
anime.stats();
anime.forum();
anime.moreInfo();
anime.reviews(page?);
anime.recommendations();
anime.userUpdates(page?);
```
Each of those functions returns promise
## Example 
```ts
anime.info()
	.then(res => res.data)
	.then(animeJson => animeJson.title);
```
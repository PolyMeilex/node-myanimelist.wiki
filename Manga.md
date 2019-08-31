####  For more info visit [https://jikan.docs.apiary.io/#reference/0/manga](https://jikan.docs.apiary.io/#reference/0/manga)

To get manga you need to create manga object, like so:
```ts
let manga = Mal.manga(id);
```
Now you can use manga object multiple times to get desired information.
```ts
manga.info();
manga.characters();
manga.news();
manga.pictures();
manga.stats();
manga.forum();
manga.moreInfo();
manga.reviews(page?);
manga.recommendations();
manga.userUpdates(page?);
```
Each of those functions returns promise
## Example 
```ts
manga.info()
	.then(res => res.data)
	.then(mangaJson => mangaJson.title);
```
#### For more info visit [https://jikan.docs.apiary.io/#reference/0/top](https://jikan.docs.apiary.io/#reference/0/top)

To get top info you need to create top object and select type of entry, like so:
```ts
let top = Mal.top().anime();
//                 .manga()
//                 .people()
//                 .characters()
```
And then you can use top object multiple times to get desired information.

### Functions That You Can Use With All Types
```ts
top.all(page?);
```
### Anime Specific Functions You Can Use
```ts
top.airing(page?);
top.upcoming(page?);
top.tv(page?);
top.movie(page?);
top.ova(page?);
top.special(page?);
```
### Manga Specific Functions You Can Use
```ts
top.manga(page?);
top.novels(page?);
top.oneshots(page?);
top.doujin(page?);
top.manhwa(page?);
top.manhua(page?);
```
### Manga & Anime Specific Functions You Can Use
```ts
top.byPopularity(page?);
top.favorite(page?);
```


Each of those functions returns promise
## Examples 
```ts
Mal.top().anime().all()
	.then(res => res.data)
	.then(topJson => {});

Mal.top().anime().movie()
	.then(res => res.data)
	.then(topJson => {});
```
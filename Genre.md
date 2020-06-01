#### For more info visit [https://jikan.docs.apiary.io/#reference/0/genre](https://jikan.docs.apiary.io/#reference/0/genre)

Anime/Manga items of the genre.  
To get genre info you need to create genre object and select type of items, like so:
```ts
Mal.genre().anime(Mal.types.AnimeGenreId.Action, page?);
//         .manga(Mal.types.MangaGenreId.Action, page?)
```
Each of those functions returns promise

## Anime Genres
```ts
enum AnimeGenreId {
  action = 1,
  adventure = 2,
  cars = 3,
  comedy = 4,
  dementia = 5,
  demons = 6,
  mystery = 7,
  drama = 8,
  ecchi = 9,
  fantasy = 10,
  game = 11,
  hentai = 12,
  historical = 13,
  horror = 14,
  kids = 15,
  magic = 16,
  martialArts = 17,
  mecha = 18,
  music = 19,
  parody = 20,
  samurai = 21,
  romance = 22,
  school = 23,
  sciFi = 24,
  shoujo = 25,
  shoujoAi = 26,
  shounen = 27,
  shounenAi = 28,
  space = 29,
  sports = 30,
  superPower = 31,
  vampire = 32,
  yaoi = 33,
  yuri = 34,
  harem = 35,
  sliceOfLife = 36,
  supernatural = 37,
  military = 38,
  police = 39,
  psychological = 40,
  thriller = 41,
  seinen = 42,
  josei = 43
}
```
## Manga Genres
```ts
enum MangaGenreId {
  action = 1,
  adventure = 2,
  cars = 3,
  comedy = 4,
  dementia = 5,
  demons = 6,
  mystery = 7,
  drama = 8,
  ecchi = 9,
  fantasy = 10,
  game = 11,
  hentai = 12,
  historical = 13,
  horror = 14,
  kids = 15,
  magic = 16,
  martialArts = 17,
  mecha = 18,
  music = 19,
  parody = 20,
  samurai = 21,
  romance = 22,
  school = 23,
  sciFi = 24,
  shoujo = 25,
  shoujoAi = 26,
  shounen = 27,
  shounenAi = 28,
  space = 29,
  sports = 30,
  superPower = 31,
  vampire = 32,
  yaoi = 33,
  yuri = 34,
  harem = 35,
  sliceOfLife = 36,
  supernatural = 37,
  military = 38,
  police = 39,
  psychological = 40,
  seinen = 41,
  josei = 42,
  doujinshi = 43,
  genderBender = 44,
  thriller = 45
}
```


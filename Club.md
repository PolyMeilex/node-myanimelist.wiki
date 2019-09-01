#### For more info visit [https://jikan.docs.apiary.io/#reference/0/club](https://jikan.docs.apiary.io/#reference/0/club)

To get club you need to create club object, like so:
```ts
let club = Mal.club(id);
```
And then you can use club object multiple times to get desired information.
```ts
club.info();
club.members(page?);
```
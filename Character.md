####  For more info visit [https://jikan.docs.apiary.io/#reference/0/character](https://jikan.docs.apiary.io/#reference/0/character)

To get character you need to create character object, like that:
```ts
let character = Mal.character(id);
```
Now you can use character object multiple times to get desired information.
```ts
character.info();
character.pictures();
```
Each of those functions returns promise
## Example 
```ts
character.info()
	.then(res => res.data)
	.then(characterJson => characterJson.name);
```
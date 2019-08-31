To get person you need to create person object, like that:
```ts
let person = Mal.person(id);
```
Now you can use person object multiple times to get desired information.
```ts
person.info();
person.pictures();
```
Each of those functions returns promise
## Example 
```ts
person.info()
	.then(res => res.data)
	.then(personJson => personJson.name);
```
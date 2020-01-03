#### For more info visit [https://jikan.docs.apiary.io/#reference/0/user](https://jikan.docs.apiary.io/#reference/0/user)

### Create User Object
```ts
let user = Mal.user("username");
```

### Get User Profile
```ts
user.profile();
```

### Get User History
```ts
user.history().all();
//            .anime()
//            .manga()
```
### Get User Friends
```ts
user.friends(page?);
```
### Get User List
All posible params [here](https://jikan.docs.apiary.io/#reference/0/user)
```ts
let params = {
  search: "q",
  sort: "order_by"
};

let animelist = user.animelist(page?);
animelist.all(params);
animelist.watching(params);
animelist.onhold(params);
animelist.dropped(params);
animelist.plantowatch(params);

let mangalist = user.mangalist(page?);
mangalist.all(params);
mangalist.reading(params);
mangalist.onhold(params);
mangalist.dropped(params);
mangalist.plantoread(params);
```
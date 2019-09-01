#### For more info visit [https://jikan.docs.apiary.io/#reference/0/schedule](https://jikan.docs.apiary.io/#reference/0/schedule)

To get schedule you need to create schedule object, like so:
```ts
let schedule = Mal.schedule();
```
And then you can use schedule object multiple times to get desired information.
```ts
schedule.all();
schedule.monday();
schedule.tuesday();
schedule.wednesday();
schedule.thursday();
schedule.friday();
schedule.saturday();
schedule.sunday();
schedule.other();
schedule.unknown();
```
Each of those functions returns promise
## Example 
```ts
Mal.schedule().all()
	.then(res => res.data)
	.then(scheduleJson => {});
```
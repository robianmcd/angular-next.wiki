In Angular 2 you will inject services with type annotations. However since Angular 1 services don't necessarily have types you can use this `@InjectNgOne` annotation to inject a service by its name.

### Example

```JavaScript
class MyService {
    constructor(@InjectNgOne('$location') $location) {
        $location.path('https://github.com/robianmcd/angular-next');
    }
}
```
## Simple Request

Below the code foa a simple request
### Create the request

```typescript
class Request implements IRequest<string> {
    name: string;
}
```

### Define the Request handler

Create the request handler with the previous request class

``` typescript
@RequestHandler(Request)
class HandlerTest implements IRequestHandler<Request, string> {
    handle(value: Request): Promise<string> {
        return Promise.resolve(`Value passed ${value.name}`);
    }
}
```

### Send the request

On your code instantiate the `Mediator` class, and send the command

``` typescript
const mediator = new Mediator();

// Create the request
const r = new Request();
r.name = "Foo";

// Send the command
const result = await mediator.send<string>(r);

// result = "Value passed Foo"
```

## Advanced scenario with `@inversify`

Below the code to use the _inversy_ in the `RequestHandler`
### Configure the request

``` typescript
// The request object
class Request implements IRequest<number> {
    public thenumber: number;

    constructor(thenumber: number) {
        this.thenumber = thenumber;
    }
}
```

### Create the request handler with `@injectable` attribute

``` typescript
// Decorate the handler request with RequestHandler and injectable attribute, notice the warrior property
@RequestHandler(Request)
@injectable()
class HandlerRequest implements IRequestHandler<Request, string> {
    @inject(TYPES.IWarrior)
    public warrior: IWarrior; // Instantiated by the inversify

    public handle(value: Request): Promise<string> {
        return Promise.resolve(`We has ${value.thenumber} ${this.warrior.fight()}`);
    }
}
```

### Send the request

``` typescript
const mediator = new Mediator();
const result = await mediator.send<string>(new Request(99));

// result => "We has 99 ninja fight"
```

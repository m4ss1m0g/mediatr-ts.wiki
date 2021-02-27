# Internal resolver

## Create the request

```typescript
class Request implements IRequest<string> {
    name: string;
}
```

## Define the Request handler

Create the request handler with the previous request class

``` typescript
@Handler(Request)
class HandlerTest implements IRequestHandler<Request, string> {
    handle(value: Request): Promise<string> {
        return Promise.resolve(`Value passed ${value.name}`);
    }
}
```

## Pass the request to the mediator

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
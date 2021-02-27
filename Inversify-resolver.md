# Inversify resolver

At the very beginning of your app you **MUST** setup the resolver with inversify, or at least **BEFORE** using the `@Handler` attribute and/or the `Mediator` class.

## Configure the resolver

```typescript
import container from "whatever";

// inversify.resolver.ts -> Implement the resolver
class InversifyResolver implements IResolver {
    resolve<Input, Output>(name: string): IRequestHandler<IRequest<Input>, Output> {
        const fx: IRequestHandler<IRequest<Input>, Output> = container.get(name);
        return fx;
    }
    add(name: string, instance: Function): void {
        container.bind(name).to(instance as any);
    }
    remove(name: string): void {
        // not necessary- can be blank, never called by the lib, for debugging / testing only
        container.unbind(name);
    }
    clear(): void {
        // not necessary- can be blank, never called by the lib, for debugging / testing only
        container.unbindAll();
    }
}
```

## Configure the settings resolver 

``` typescript
// app.ts -> this can be defined at the beginning of the app
import settings from "@/models/settings";
import container from "whatever";

// Magic happens here
settings.resolver = new InversifyResolver();

```
## Configure Inversify

``` typescript
interface IWarrior {
    fight(): string;
}

const TYPES = {
    IWarrior: Symbol.for("IWarrior"),
};

@injectable()
class Ninja implements IWarrior {
    fight(): string {
        return "ninja fight";
    }
}

container.bind<IWarrior>(TYPES.IWarrior).to(Ninja);
```

## Configure the request

``` typescript
// The request object
class Request implements IRequest<number> {
    public thenumber: number;

    constructor(thenumber: number) {
        this.thenumber = thenumber;
    }
}
```

## Create the request handler with `@injectable` attribute

``` typescript
// Decorate the handler request with Handler and injectable attribute, notice the warrior property
@Handler(Request)
@injectable()
class HandlerRequest implements IRequestHandler<Request, string> {
    @inject(TYPES.IWarrior)
    public warrior: IWarrior; // Instantiated by the inversify

    public handle(value: Request): Promise<string> {
        return Promise.resolve(`We has ${value.thenumber} ${this.warrior.fight()}`);
    }
}
```

## Send the request

``` typescript
const mediator = new Mediator();
const result = await mediator.send<string>(new Request(99));

// result => "We has 99 ninja fight"
```
At the very beginning of your app you **MUST** setup the resolver with inversify, or at least **BEFORE** using the `@RequestHandler` or `@NotificationHandler` attributes and/or the `Mediator` class.

## Configure the resolver

```typescript
import container from "whatever";

// inversify.resolver.ts -> Implement the resolver
class InversifyResolver implements IResolver {
    resolve<T>(name: string): T {
        return container.get(name);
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

This operation MUST BE DONE at very beginning of the app.

``` typescript
// app.ts -> this can be defined at the beginning of the app
import settings from "@/models/settings";
import InversifyResolver from "whatever";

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

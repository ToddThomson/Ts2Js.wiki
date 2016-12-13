#Transform Plugins

Ts2Js supports Typescript source file transform plugins. Transform plugins supply a source file transform routine which is called before the compiler's emit routine. A transform may have an optional post emit function which gets called after the compiler's emit routine.

## API
```
import * as ts from "typescript";
import { TransformContext } from "./TransformContext";
import { TransformPlugin } from "./TransformPlugin";

export class IdentityTransform implements TransformPlugin {

    public transform( context: TransformContext ) {

        function transformImpl( sourceFile: ts.SourceFile) {
            return sourceFile;
        }

        return transformImpl;
    }
}
```
## A Simple Identity Transform
```
import * as ts from "typescript";
import { TransformContext } from "./TransformContext";
import { TransformPlugin } from "./TransformPlugin";

export class IdentityTransform implements TransformPlugin {

    public transform( context: TransformContext ) {

        function transformImpl( sourceFile: ts.SourceFile) {
            return sourceFile;
        }

        return transformImpl;
    }
}
```
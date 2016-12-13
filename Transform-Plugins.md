#Transform Plugins

Ts2Js supports Typescript source file transform plugins. Transform plugins supply a source file transform routine which is called before the compiler's emit routine. A transform may have an optional post emit function which gets called after the compiler's emit routine.

## API
```
interface TransformContext {
        getHost(): ts.CompilerHost;
        getProgram(): ts.Program;

        onPostEmit?: ( emitResult: CompilerOutput ) => void;
    }

    type Transform = ( context: TransformContext ) => ( node: ts.SourceFile ) => ts.SourceFile;

    interface TransformPlugin {
        transform: Transform;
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
## Compile a Module 
```
import * as tsc from "ts2js";

var projectSettings = tsc.ProjectHelper.getProjectConfig( "./src/tsconfig.json" );
var sourceText: string = 'import * as ts from "typescript"; import { TsMinifier } from "./src/tsminifier"; var projectSettings = TsMinifier.ProjectHelper.getProjectConfig( "./src/tsconfig.json" );';

var compileResult = tsc.compileMethod( sourceText, "module.ts",projectSettings.compilerOptions );

console.log( "Compilation completed.");
```
## Compile a Project

```
import { TsCompiler } from "./src/TsCompiler";

var compileResult = TsCompiler.compileProject( "./src" );

console.log( "Compilation completed.");
```
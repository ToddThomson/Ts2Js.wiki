ts2js exposes a Compiler class and compile helper functions.
 
```
declare namespace TsCompiler {

    interface ProjectConfig {
        success: boolean;
        compilerOptions?: ts.CompilerOptions;
        fileNames?: string[];
        diagnostics?: ts.Diagnostic[];
    }

    interface CompilerFile {
        fileName: string;
        data: string;
        writeByteOrderMark: boolean
    }

    interface CompilerOutput {
        fileName: string;
        emitSkipped: boolean;
        codeFile?: CompilerFile;
        mapFile?: CompilerFile;
        dtsFile?: CompilerFile;
        diagnostics: ts.Diagnostic[];
    }

    interface CompilerResult {
        emitSkipped: boolean;
        emitOutput?: CompilerOutput[];
        diagnostics: ts.Diagnostic[];
    }

    interface TransformContext {
        getHost(): ts.CompilerHost;
        getProgram(): ts.Program;

        onPostEmit?: ( emitResult: CompilerOutput ) => void;
    }

    type Transform = ( context: TransformContext ) => ( node: ts.SourceFile ) => ts.SourceFile;

    interface TransformPlugin {
        transform: Transform;
    }

    class Compiler {
        constructor(options: ts.CompilerOptions, transform?: TransformPlugin, host?: ts.CompilerHost);

        getHost(): ts.CompilerHost;
        getProgram(): ts.Program;

        compile(fileNames: string[]): CompilerResult;
        compileProgram(program: ts.Program): CompilerResult;
        compileModule(input: string, moduleFileName: string): CompilerResult;
    }

    function compile( fileNames: string[], compilerOptions: ts.CompilerOptions, transform?: TransformPlugin ): CompilerResult;
    function compileModule( input: string, moduleFileName: string, compilerOptions: ts.CompilerOptions, transform?: TransformPlugin ): CompilerResult;
    function compileProgram( program: ts.Program, transform?: TransformPlugin ): CompilerResult;
    function compileProject( configFilePath: string, transform?: TransformPlugin ): CompilerResult;
    
    namespace ProjectHelper {
        function getProjectConfig( configFilePath: string ): ProjectConfig;
    }
}    
```
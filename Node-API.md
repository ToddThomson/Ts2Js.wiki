ts2js exposes a Compiler class and several direct compile functions.
 
```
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

    class Compiler {
	constructor( options: ts.CompilerOptions, host?: ts.CompilerHost );
    
	// Public Methods
	compile( fileNames: string[] ): CompilerResult;
	compileProgram( program: ts.Program ): CompilerResult;
	compileModule(input: string, moduleFileName: string): CompilerResult;
		
	// Public Properties
	getHost(): ts.CompilerHost;
	getProgram(): ts.Program;
    }
 
    function compile( fileNames: string[], compilerOptions: ts.CompilerOptions ): CompilerResult;

    function compileModule( input: string, compilerOptions: ts.CompilerOptions ): CompilerResult;

    function compileProgram( program: ts.Program ): CompilerResult;

    function compileProject( configFilePath: string ): CompilerResult;

    function ProjectHelper.getProjectConfig( configFilePath: string ): ts.ProjectConfig;

```
Sublime can run bemy through build system.  
Autotask:
```json
{
	"cmd": [ "bemy" , "-f", "${file}" ],
	"path": "/usr/local/bin/"
}
```
Task of creation for css file only:
```json
{
	"cmd": [ "bemy" , "-f", "css", "${file}" ],
	"path": "/usr/local/bin/"
}
```

Unfortunately, sublime doesn't support user input in the build system, so you will have to create build system for every needed situation.
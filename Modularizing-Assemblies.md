In a complex app a single assembly file can become complicated or unwieldy. They can be modularized where we group components together in some logical fashion. 

This can be done as follows: 

```swift

class ApplicationAssembly: PilgrimAssembly, ControllerProvider {
    
var config: ApplicationConfig { ConfigProvider.shared }

    let daemons = AssemblyHolder.shared(DaemonAssembly.self)
    let services = AssemblyHolder.shared(ServiceAssembly.self)
    let repos = AssemblyHolder.shared(RepositoryAssembly.self)

}
```


Now the top-level application assembly can pull in components from the lower level assemblies. In general it is recommended to layer as follows: 

![](https://camo.githubusercontent.com/6759c018bf049b35ababd7a1254b5f2e5f3bc4fe18d0528b6781cfc75cf3ee51/687474703a2f2f61707073717569636b6c792e6769746875622e696f2f747970686f6f6e2f6d6f64756c6573332e737667)

A good rule of thumb is for abstraction to layered, with higher levels having visibility of the layers below, however you can define circular dependencies (lower layer can refer to higher level components). It might be necessary to mark one side as lazy, like this: 

```swift
class ServiceAssembly: PilgrimAssembly {
    var config: ApplicationConfig { ConfigProvider.shared }

    lazy var assembly = AssemblyHolder.shared(ApplicationAssembly.self)

}
```
### Como usar o Chromecast?
#### 1. Setup

##### 1.1 GoogleCast.framework
    Adicionar a dependência "GoogleCast.framework" ao projeto como descrito no README.md deste repositório.

##### 1.2 Acesso as informações do wifi
    Permitir que a aplicação acesse as informações do wifi habilitando a capability correspondente em Target->Capabilities. Segue um exemplo na imagem abaixo:

 ![Wifi Acess](https://lh3.googleusercontent.com/blM45irGH5FNVSZ94dL8xq3WEAvJMRliImpFs1_KPLCKQnPIAOUWKJ0CRGcwAkmJ005AhalKp4CxEtwoxAmD=w1848-h852-rw)

##### 1.3 Iniciar SambaCast no AppDelegate

A classe SambaCast, através da sua instância compartilhada, é responsável por gerenciar todas as funcionalidades do Chromecast na aplicação.

Basta chamar o método "config()" dentro do método "didFinishLaunchingWithOptions" para permitir que a aplicação inicialize o SDK do Chromecast.

###### Swift
```swift
import UIKit
import SambaPlayer

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

	...

	func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
		loadExternalIp()

        SambaCast.sharedInstance.config()

		return true
	}

      ...
	
}
```


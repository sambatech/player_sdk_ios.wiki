### Como usar o Chromecast?
#### 1. Setup

##### 1.1 GoogleCast.framework
    Adicionar a dependência "GoogleCast.framework" ao projeto como descrito no README.md deste repositório.
[README](https://github.com/sambatech/player_sdk_ios/blob/master/README.md)

##### 1.2 Acesso as informações do wifi
    Permitir que a aplicação acesse as informações do wifi habilitando a capability correspondente em Target->Capabilities. Segue um exemplo na imagem abaixo:



##### 1.3 Iniciar SambaCast no AppDelegate

A classe SambaCast, através da sua instância compartilhada, é responsável por gerenciar todas as funcionalidades do Chromecast na aplicação. Em todo Arquivo em que se for utilizar a mesma é necessário importar o módulo "SambaPlayer".

Para inicializar as configurações necessárias na aplicação, basta chamar o método "config()" dentro do método "didFinishLaunchingWithOptions" para permitir que a aplicação inicialize corretamente o Chromecast.

###### Swift
```swift
import UIKit
import SambaPlayer
​
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
​
	...
​
	func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
​
        SambaCast.sharedInstance.config()
​
		return true
	}
​
      ...
	
}
```

#### 2. SambaCastButton

O SambaCastButton é um UIButton que tem como finalidade permitir ao usuário se conectar a algum dispositivo Chromecast que esteja na rede wifi. Quando o usuário clica no mesmo é aberta uma tela que lista os disposivos disponíveis ou que estão conectados. Abaixo um exemplo de uma tela que contém o SambaCastButton em preto na barra de navegação e outra tela que é exibida ao se clicar no botão exibindo os dispositivos disponíveis na rede:

![SambaCastButton](https://lh6.googleusercontent.com/H9aMFK5nQysBIZE-JD6l2HqUo_ncrbRN40SvHqSzxt8rn6IqSVoEmZxesvf0jmKChJWNP6W8ivk2DqOvTpBy=w1848-h852-rw)

Tela de listagem de dispositivos:

![Cast Devices Screen](https://lh3.googleusercontent.com/0NKcXv8tR_AYw0-8Vk3f5vPTGKpRkw84WUxIHQyp39aTUncLiGqK1U3fhJn3Y3AjkT4VpYQ_UAHa-vZvE1nr=w1848-h852-rw)

##### 2.1 Adicionando um SambaCastButton

Para utilizar o SambaCastButton basta instanciá-lo normalmente como um UIButton e adicionar ao layout da aplicação. Abaixo um exemplo de uso na barra de navegação de um UIViewController:

 ###### Swift
```swift

override func viewDidLoad() {
		super.viewDidLoad()
	
        ...	
         
        let castButton = SambaCastButton(frame: CGRect(x: CGFloat(0), y: CGFloat(0),
                                                        width: CGFloat(24), height: CGFloat(24)))
        castButton.tintColor = UIColor.black
        self.navigationItem.rightBarButtonItem = UIBarButtonItem(customView: castButton)
        
       ...
	}

```


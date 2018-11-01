# Como usar o Chromecast?
## 1. Setup

### 1.1 GoogleCast.framework
    Adicionar a dependência "GoogleCast.framework" ao projeto como descrito no README.md deste repositório.
[README](https://github.com/sambatech/player_sdk_ios/blob/master/README.md)

### 1.2 Acesso as informações do wifi
    Permitir que a aplicação acesse as informações do wifi habilitando a capability correspondente em Target->Capabilities. Segue um exemplo na imagem abaixo:

![Acess wifi](https://i.imgur.com/PpopXsL.png)

### 1.3 Iniciar SambaCast no AppDelegate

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

## 2. SambaCastButton

O SambaCastButton é um UIButton que tem como finalidade permitir ao usuário se conectar a algum dispositivo Chromecast que esteja na rede wifi. Quando o usuário clica no mesmo é aberta uma tela que lista os disposivos disponíveis ou que estão conectados. Abaixo um exemplo de uma tela que contém o SambaCastButton em preto na barra de navegação e outra tela que é exibida ao se clicar no botão exibindo os dispositivos disponíveis na rede:

![Button](https://i.imgur.com/RH1g3Qr.png)

Tela de listagem de dispositivos:

![Screen Devices](https://i.imgur.com/jeQ9Pge.png)

Quando o Chromecast estiver reproduzindo uma media, ao se clicar no SambaCastButton a tela abaixo é exibida, permitindo a desconexão com o dispositivo remoto e também a manipulação de alguns controles, como volume e play/pause: 

![Controls](https://i.imgur.com/acsKYtT.png)

### 2.1 Adicionando um SambaCastButton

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

### 2.2 Verificando se Tela de dispositivos está sendo exibida

Caso necessário, através do boleano "isCastDialogShowing" na instância de SambaCast é possível verificar se a tela de dispositivos disponíveis, ou media sendo reproduzida, está sendo exibida ou não:

 ###### Swift
```swift

SambaCast.sharedInstance.isCastDialogShowing

```

## 3. Chromecast no SambaPlayer

Os controles principais do Chromecast, como play/pause e seek,  assim como o envio de uma media para o dispositivo remoto, são realizados pelo próprio SambaPlayer, sendo assim obrigatória a habilitação da feature na instância do player em questão.

### 3.1  Habilitando o Chromecast no SambaPlayer

Para habilitar o chromecast na instancia do SambaPlayer basta atribuir true ao boleano "isChromecastEnable":

 ###### Swift
```swift

    override func viewDidLoad() {
      super.viewDidLoad()
        
      ...
      
      //Intanciar Player no método viewDidLoad do UIViewController
      let player = SambaPlayer(parentViewController: self, andParentView: playerContainer)
      player.isChromecastEnable = true //Habilita o Chromecast
      player.delegate = self
		
      ...  
    }

```

### 3.2 Verificando se o Chromecast está conectado

Caso seja necessário verificar se o Chromecast está conectado basta verificar o retorno do método "isCasting()" na instância de SambaCast. Abaixo um exemplo, altamente recomendado, de uso dentro de um método que é invocado após a aplicação entrar em background:

 ###### Swift
```swift

private dynamic func applicationDidEnterBackground() {
    if !self.sambaPlayer.media.isAudio && !SambaCast.sharedInstance.isCasting() {
      self.sambaPlayer.pause()
    }
}

```

### 3.3 Imagem de background no SambaPlayer durante a transmissão

É possível adicionar uma imagem pra ser exibida em background no SambaPlayer durante uma transmissão do Chromecast  atribuindo a URL da mesma ao campo "externalThumbURL" da media antes de atribuir a mesma ao player: 

 ###### Swift
```swift

SambaApi().requestMedia(SambaMediaRequest(projectHash: "...", mediaId: "...")) { (media: SambaMedia?) in
	guard let media = media else { return }
​
        // Thumb utilizado em background durante a transmissão o Chromecast ou reprodução de aúdios.
        media.externalThumbURL = "https://... url da imagem"
        
	sambaPlayer.media = media
	sambaPlayer.play()
}

```


> Caso não seja atribuída nenhuma URL o background do player ficará na cor Preta durante a transmissão. 


Abaixo um exemplo do player com uma imagem ao fundo:

![Image Background](https://i.imgur.com/frC98uY.png)

## 4. SambaCastDelegate

O SambaCastDelegate é um protocolo com métodos opcionais que permite escutar eventos disparados pelo Chromecast e utilizá-los para situações em que forem necessários:

 ###### Swift
```swift

extension MyViewController: SambaCastDelegate {
​
    // Chamado após o Chromecast ser conectado com sucesso
    func onCastConnected() {}
    
    // Chamado quando a aplicação é encerrada e aberta novamente e a conexão do Chromecast é resumida.
    func onCastResumed() {}
    
    // Chamada após o Chromecast ser disconectado
    func onCastDisconnected() {}
    
    // Chamado quando o Chromecast recebe o comando de play
    func onCastPlay() {}
    
    // Chamado quando o Chromecast recebe o comando de pause
    func onCastPause() {}
    
    // Reporta o progresso e duração da media que está em execução no Chromecast
    func onCastProgress(position: CLong, duration: CLong) {}
    
    //Chamado ao final da execução da media no Chromecast
    func onCastFinish() {}
    
}

```

### 4.1 Inscrever SambaCastDelegate

Para inscrever um SambaCastDelegate para ser notificado pelo Chromecast, basta invocar o método "subscribe(delegate: SambaCastDelegate)"  na instância compartilhada de SambaCast:

 ###### Swift
```swift

SambaCast.sharedInstance.subscribe(delegate: mySambaCastDelegate)

```

### 4.2 Desinscrever SambaCastDelegate

Para desinscrever um SambaCastDelegate inscrito, basta invocar o método "unSubscribe(delegate: SambaCastDelegate)"  na instância compartilhada de SambaCast:

 ###### Swift
```swift

SambaCast.sharedInstance.unSubscribe(delegate: mySambaCastDelegate)

```

> É altamente recomendado desinscrever um delegate toda vez em que o mesmo não for utilizado no presente contexto da aplicação. 


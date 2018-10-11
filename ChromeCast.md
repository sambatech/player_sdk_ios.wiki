### Como usar o Chromecast?
#### 1. Setup

##### 1.1 GoogleCast.framework
    Adicionar a dependência "GoogleCast.framework" ao projeto como descrito no README.md deste repositório.

##### 1.2 Acesso as informações do wifi
    Permitir que a aplicação acesse as informações do wifi habilitando a capability correspondente em Target->Capabilities. Segue um exemplo na imagem abaixo:

 ![Wifi Acess](https://lh3.googleusercontent.com/blM45irGH5FNVSZ94dL8xq3WEAvJMRliImpFs1_KPLCKQnPIAOUWKJ0CRGcwAkmJ005AhalKp4CxEtwoxAmD=w1848-h852-rw)

##### 1.3 Iniciar SambaCast no AppDelegate da aplicação dentro do método "didFinishLaunchingWithOptions"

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
#### 2. Implemente o `SambaPlayerDelegate`
```objective-c
@interface ViewController : UIViewController<SambaPlayerDelegate>

...

@implementation ViewController
...
- (void)onLoad {}
- (void)onProgress {}
- (void)onDestroy {}
- (void)onFinish {}
- (void)onResume {}
- (void)onPause {}
- (void)onStart {}
@end
```
###### Swift
```swift
class ViewController: UIViewController, SambaPlayerDelegate {
...
	func onLoad() {}
	func onStart() {}
	func onResume() {}
	func onPause() {}
	func onProgress() {}
	func onFinish() {}
	func onDestroy() {}
}
```
#### 3. Efetue a requisição da mídia, aguarde a resposta da API e instancie o player
Certifique-se que a instanciação ocorrerá após a chamada de `viewDidLoad`.
###### Objective-C
```objective-c
SambaApi *sambaApi = [[SambaApi alloc] init];
SambaMediaRequest *request = [[SambaMediaRequest alloc] initWithProjectHash:@"..."
								    mediaId:@"..."];
[sambaApi requestMedia:request
	      callback:^(SambaMedia *media) {
	SambaPlayer *sambaPlayer = [[SambaPlayer alloc] initWithParentViewController:self];
	sambaPlayer.media = media;
	sambaPlayer.delegate = self;
	[sambaPlayer play];
}];
```
###### Swift
```swift
SambaApi().requestMedia(SambaMediaRequest(projectHash: "...", mediaId: "...")) { (media: SambaMedia?) in
	guard let media = media else { return }

	let sambaPlayer = SambaPlayer(parentViewController:self)
	sambaPlayer.delegate = self
	sambaPlayer.media = media
	sambaPlayer.play()
}
```
(Opcional) Caso deseje, é possível especificar qual _view_ será usada:
###### Objective-C
```objective-c
SambaPlayer *sambaPlayer = [[SambaPlayer alloc] initWithParentViewController:self
							       andParentView:self.view];
```
###### Swift
```swift
let sambaPlayer = SambaPlayer(parentViewController:self, andParentView:self.view)
```
(Opcional) Também é possível incluir o player manualmente:
###### Objective-C
```objective-c
SambaPlayer *sambaPlayer = [[SambaPlayer alloc] init];
...
[self addChildViewController:sambaPlayer];
[sambaPlayer didMoveToParentViewController:self];
```
###### Swift
```swift
let sambaPlayer = SambaPlayer()
...
self.addChildViewController(sambaPlayer)
sambaPlayer.didMoveToParentViewController(self)
```
### Exemplo de uso (Samba Videos API)
###### Objective-C
```objective-c
@import SambaPlayer;

@interface ViewController : UIViewController<SambaPlayerDelegate>
@end

...

@implementation ViewController

- (void)viewDidLoad {
	[super viewDidLoad];

	SambaApi *sambaApi = [[SambaApi alloc] init];
	SambaMediaRequest *request = [[SambaMediaRequest alloc] initWithProjectHash:@"..."
									    mediaId:@"..."];
	[sambaApi requestMedia:request
		      callback:^(SambaMedia *media) {
		SambaPlayer *sambaPlayer = [[SambaPlayer alloc] initWithParentViewController:self];
		sambaPlayer.media = media;
		sambaPlayer.delegate = self;
		[sambaPlayer play];
	}];
}

- (void)onLoad {}
- (void)onProgress {}
- (void)onDestroy {}
- (void)onFinish {}
- (void)onResume {}
- (void)onPause {}
- (void)onStart {}
@end
```
###### Swift
```swift
import SambaPlayer

class ViewController: UIViewController, SambaPlayerDelegate {

	override func viewDidLoad() {
		super.viewDidLoad()

		SambaApi().requestMedia(SambaMediaRequest(projectHash: "...", mediaId: "...")) { (media: SambaMedia?) in
			guard let media = media else { return }

			let sambaPlayer = SambaPlayer(parentViewController:self)
			sambaPlayer.delegate = self
			sambaPlayer.media = media
			sambaPlayer.play()
		}
	}

	func onLoad() {}
	func onStart() {}
	func onResume() {}
	func onPause() {}
	func onProgress() {}
	func onFinish() {}
	func onDestroy() {}
}
```
### Exemplo de uso (mídia externa)
###### Objective-C
```objective-c
// em um view-controller...
@import SambaPlayer;
...
- (void)viewDidLoad {
	SambaPlayer *sambaPlayer = [[SambaPlayer alloc] initWithParentViewController:self];
	SambaMedia *media = [[SambaMedia alloc] init:@"url_da_mídia"];

	// opcionais
	media.title = "Título da mídia";
	media.theme = 0xFF996633;

	sambaPlayer.media = media;
	[sambaPlayer play];
}
```
###### Swift
```swift
// em um view-controller...
import SambaPlayer
...
override func viewDidLoad() {
	let sambaPlayer = SambaPlayer(parentViewController:self)
	let media = SambaMedia("url_da_mídia")

	// opcionais
	media.title = "Título da mídia"
	media.theme = 0xFF996633

	sambaPlayer.media = media
	sambaPlayer.play()
}
```
Para habilitar a versão "Ao Vivo", "Áudio" ou ambas, basta configurar as propriedades `isLive` e `isAudio` de `SambaMedia`.

### Adicionando publicidade (`SambaMedia`):
###### Objective-C
```objective-c
media.adUrl = @"url_da_publicidade";
```
###### Swift
```swift
media.adUrl = "url_da_publicidade"
```

### Legendas
Por padrão o SambaPlayer SDK recupera as legendas da API e exibe um menu para escolha do usuário. Entretanto, é possível carregá-las no começo do vídeo e mudar suas configurações através do objeto `SambaMediaCaptionsConfig`:
###### Swift
```swift
// em um view-controller...
import SambaPlayer
...
override func viewDidLoad() {
	let sambaPlayer = SambaPlayer(parentViewController:self)

	media.captionsConfig = SambaMediaCaptionsConfig(color: 0xFFCC00, size: 24, language: "pt-br")
	
	sambaPlayer.media = media
	sambaPlayer.play()
}
```
###### Objective-C
```objective-c
// em um view-controller...
@import SambaPlayer;
...
- (void)viewDidLoad {
	SambaPlayer *sambaPlayer = [[SambaPlayer alloc] initWithParentViewController:self];
	media.captionsConfig = [[SambaMediaCaptionsConfig alloc] initWithColor:0xFFCC00 size:24 language:@"pt-br"];        

	sambaPlayer.media = media;
	[sambaPlayer play];
}
```

### Live
Para implementar uma transmissão ao vivo, basta informar o ID do canal de live conforme o exemplo abaixo:
###### Swift
```swift
let request = SambaMediaRequest(projectHash: "...",
			      liveChannelId: "...")
```
###### Objective-C
```objective-c
SambaMediaRequest *request = [[SambaMediaRequest alloc] initWithProjectHash:@"..."
							      liveChannelId:@"..."];
```

Existe também a possibilidade de transmitir uma live externa (sem ID) e/ou ainda adicionar URLs de fallback caso alguma não esteja funcionando:
###### Swift
```swift
let request = SambaMediaRequest(projectHash: "...",
				  streamUrl: "url_live_principal",
				 backupUrls: "url_live_fallback_1", "url_live_fallback_2")
```
###### Objective-C
```objective-c
SambaMediaRequest *request = [[SambaMediaRequest alloc] initWithProjectHash:@""
								  streamUrl:@"url_live_principal"
								 backupUrls:@[@"url_live_fallback_1", @"url_live_fallback_2"]];
```

### Permissão de mudar o protocolo ( Versão 0.4.1+ )
```swift
let request = SambaMediaRequest(projectHash: "...", mediaId: "...")
request.apiProtocol = SambaProtocol.http
```

### Velocidade de reprodução (playback)
O SDK para iOS possui o recurso de alterar a velocidade de reprodução (playback), porém somente por **código** no momento (sem controles visuais para o usuário):

1. Navegue até a [Referência de Classes](http://dev.sambatech.com/documentation/iossdk/index.html)
1. Procure pela **classe** `SambaPlayer`
1. Basta alterar a **propriedade** `rate`

### Thumb nos Áudios
É possível colocar uma imagem de background ao reproduzir Áudios:
###### Objective-C
```objective-c
SambaApi *sambaApi = [[SambaApi alloc] init];
SambaMediaRequest *request = [[SambaMediaRequest alloc] initWithProjectHash:@"..."
								    mediaId:@"..."];
[sambaApi requestMedia:request
	      callback:^(SambaMedia *media) {
	SambaPlayer *sambaPlayer = [[SambaPlayer alloc] initWithParentViewController:self];

        if (media.isAudio) {
            media.thumbAudioURL = "http://..."
        }
	sambaPlayer.media = media;
	sambaPlayer.delegate = self;
	[sambaPlayer play];
}];
```
###### Swift
```swift
SambaApi().requestMedia(SambaMediaRequest(projectHash: "...", mediaId: "...")) { (media: SambaMedia?) in
	guard let media = media else { return }

	let sambaPlayer = SambaPlayer(parentViewController:self)
	sambaPlayer.delegate = self

        if media.isAudio {
            media.thumbAudioURL = "http://..."
        }
	sambaPlayer.media = media
	sambaPlayer.play()
}
```


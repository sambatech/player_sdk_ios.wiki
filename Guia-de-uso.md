### Como usar o SambaPlayer?
#### 1. Importe o módulo `SambaPlayer` em um view-controller
###### Objective-C
```objective-c
@import SambaPlayer;
```
###### Swift
```swift
import SambaPlayer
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
Certifique-se que o instanciamento ocorrerá após a chamada de `viewDidAppear`.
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
### Adicionando publicidade (`SambaMedia`):
###### Objective-C
```objective-c
media.adUrl = @"url_da_publicidade";
```
###### Swift
```swift
media.adUrl = "url_da_publicidade"
```
### Exemplo de uso (Samba Videos API)
###### Objective-C
```objective-c
@import SambaPlayer;

@interface ViewController : UIViewController<SambaPlayerDelegate>
@end

...

@implementation ViewController

- (void)viewDidAppear:(BOOL)animated {
	[super viewDidAppear:animated];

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

	override func viewDidAppear(animated: Bool) {
		super.viewDidAppear(animated)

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
### Exemplo de uso (básico)
###### Objective-C
```objective-c
// em um view-controller...
@import SambaPlayer;
...
- (void)viewDidAppear:(BOOL)animated {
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
override func viewDidAppear(animated: Bool) {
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

### Exemplo de configuração de Legendas
Por default nosso SDK recupera as legendas da API e exibe um menu para escolha do usuário. É possível carregá-las no começo do vídeo e mudar suas configurações através do objeto SambaMediaCaptionsConfig:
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
	media.captionsConfig = [[SambaMediaCaptionsConfig alloc] initWithColor:0xFFCC00 
									  size:24 
								      language:@"pt-br"];        

	sambaPlayer.media = media;
	[sambaPlayer play];
}
```

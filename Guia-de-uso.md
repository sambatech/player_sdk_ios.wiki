# Como usar o SambaPlayer?

### 1) Importe o módulo `SambaPlayer` em um view-controller:
###### Objective-C
```objective-c
@import SambaPlayer;
```
###### Swift
```swift
import SambaPlayer
```
### 2) Instancie o `SambaPlayer`:
Informe o _view-controller_ onde o player deverá ser incluído (a _view_ do _view-controller_ será usada)
###### Objective-C
```objective-c
SambaPlayer *sambaPlayer = [[SambaPlayer alloc] initWithParentViewController:self];
```
###### Swift
```swift
let sambaPlayer = SambaPlayer(parentViewController:self)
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
### 3) Instancie o `SambaMedia` para configurar e informe-o ao player:
###### Objective-C
```objective-c
SambaMedia *media = [[SambaMedia alloc] init:@"url_da_mídia"];

// opcionais
media.title = "Título da mídia";
media.theme = 0xFF996633;

sambaPlayer.media = media;
```
###### Swift
```swift
let media = SambaMedia("url_da_mídia")

// opcionais
media.title = "Título da mídia"
media.theme = 0xFF996633

sambaPlayer.media = media
```
### 4) Reproduza o vídeo:
###### Objective-C
```objective-c
[sambaPlayer play];
```
###### Swift
```swift
sambaPlayer.play()
```
### 5) (Opcional) Adicionando publicidade (`SambaMedia`):
###### Objective-C
```objective-c
media.adUrl = @"url_da_publicidade";
```
###### Swift
```swift
media.adUrl = "url_da_publicidade"
```
### 6) (Opcional) Habilitando a versão "Ao Vivo" (`SambaMedia`):
###### Objective-C
```objective-c
media.isLive = YES;
```
###### Swift
```swift
media.isLive = true
```
### 7) (Opcional) Versão para áudio (`SambaMedia`):
###### Objective-C
```objective-c
media.isAudio = YES;
```
###### Swift
```swift
media.isAudio = true
```
### Exemplo de uso (resumo)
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
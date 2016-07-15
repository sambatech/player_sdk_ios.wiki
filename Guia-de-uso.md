### Como usar o SambaPlayer?

1) Importe o módulo `SambaPlayer` em um view-controller:
###### Objective-C
```objective-c
@import SambaPlayer;
```
###### Swift
```swift
import SambaPlayer
```

2) Instancie o view-controller `SambaPlayer`:
###### Objective-C
```objective-c
SambaPlayer *sambaPlayer = [[SambaPlayer alloc] init:self];
SambaMedia *media = [[SambaMedia alloc] init:@"url_da_mídia"];
media.title = "Título da mídia";
media.theme = 0xFF996633;
sambaPlayer.media = media;
[sambaPlayer play];
```
###### Swift
```swift
let sambaPlayer = SambaPlayer(self)
let media = SambaMedia("url_da_mídia")
media.title = "Título da mídia"
media.theme = 0xFF996633
sambaPlayer.media = media
sambaPlayer.play()
```
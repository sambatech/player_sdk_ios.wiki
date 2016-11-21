## DRM
Configuração para mídias com segurança por DRM.

_Obs: Atenção ao tipo da entidade retornada, `SambaMediaConfig` que permite acesso a configurações detalhadas da mídia e não `SambaMedia` que disponibiliza somente as básicas._
###### Swift
```swift
SambaApi().requestMedia(SambaMediaRequest(...)) { (media: SambaMediaConfig?) in
	guard let media = media else { return }
	
	// DRM media
	if let drm = media.drmRequest {
		// send session ID
		drm.addLicenseParam(key: "SessionId", value: "...")
		// send unique identifier of session
		drm.addLicenseParam(key: "Ticket", value: "...")
		// load player with media
	}
	// regular media
	else {
		// load player with media
	}
}
```
###### Objective-C
```objective-c
SambaApi *sambaApi = [[SambaApi alloc] init];
SambaMediaRequest *request = [[SambaMediaRequest alloc] initWithProjectHash:@"..."
                                                                    mediaId:@"..."];
[sambaApi requestMedia:request
              callback:^(SambaMediaConfig *media) {
	if (media == nil) return;

	DrmRequest* drm = media.drmRequest;

	// DRM media
	if (drm != nil) {
		// send session ID
		[drm addLicenseParamWithKey:@"SessionId" value:@"..."];
		// send unique identifier of session
		[drm addLicenseParamWithKey:@"Ticket" value:@"..."];
		// load player with media
	}
	// regular media
	else {
		// load player with media
	}
}];
```
## Verificação de Jailbreak
Permite bloquear a reprodução de uma mídia em dispositivos com _jailbreak/rooted_.
###### Swift
```swift
media.blockIfRooted = true
```
###### Objective-C
```objective-c
media.blockIfRooted = YES;
```
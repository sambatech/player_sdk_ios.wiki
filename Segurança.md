_Obs: Para configurações mais detalhadas de uma mídia, é necessário utilizar a entidade `SambaMediaConfig` e não `SambaMedia` que possui apenas configurações básicas._

## DRM
Configuração para mídias com segurança por DRM.
###### Swift
```swift
SambaApi().requestMedia(SambaMediaRequest(...)) { (media: SambaMedia?) in
	guard let media = media as? SambaMediaConfig else { return }
	
	// DRM media
	if let drm = media.drmRequest {
		// send session ID
		drm.addLicenseParam(key: "SessionId", value: "...")
		// send unique identifier of session
		drm.addLicenseParam(key: "Ticket", value: "...")
		// load player with media
                
                drm.token = "Token DRM..." // Set token when new Samba DRM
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
              callback:^(SambaMedia *media) {
        SambaMediaConfig* mediaConfig = (SambaMediaConfig*)media;
	if (mediaConfig == nil) return;

	DrmRequest* drm = mediaConfig.drmRequest;

	// DRM media
	if (drm != nil) {
		// send session ID
		[drm addLicenseParamWithKey:@"SessionId" value:@"..."];
		// send unique identifier of session
		[drm addLicenseParamWithKey:@"Ticket" value:@"..."];
		// load player with media
               
                drm.token = "Token DRM..." // Set token when new Samba DRM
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
var media: SambaMediaConfig = ...
media.blockIfRooted = true
```
###### Objective-C
```objective-c
SambaMediaConfig* media = ...;
media.blockIfRooted = YES;
```
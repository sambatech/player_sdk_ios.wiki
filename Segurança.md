## DRM
###### Swift
```swift
SambaApi().requestMedia(SambaMediaRequest(...)) { (media: SambaMedia?) in
	guard let media = media else { return }
	
	// DRM media
	if let drm = media.drmRequest {
		drm.licenseUrlParams["SessionId"] = ...
		drm.licenseUrlParams["Ticket"] = ...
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

	// DRM media
	if (media.drmRequest != nil) {
		[media.drmRequest setObject:... forKey:@"SessionId"];
		[media.drmRequest setObject:... forKey:@"Ticket"];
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
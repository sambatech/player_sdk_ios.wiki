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
		// load player
	}
}
```
###### Objective-C
```objective-c

...
```
## Jailbreak Check
Permite bloquear a reprodução de uma mídia em dispositivos com _jailbreak/rooted_.
###### Swift
```swift
media.blockIfRooted = true
```
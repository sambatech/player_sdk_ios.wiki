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

## DRM Offline

Configuração de SambaDownloadRequest durante fluxo de realização de download de media com segurança por DRM.

```swift

let sambaDownloadRequest = SambaDownloadRequest(mediaId: "Samba Media Id...", projectHash: "Project Hash...")
sambaDownloadRequest.drmToken = "DRM token..." 

```

Ver mais em: 
[Criando uma SambaDownloadRequest](https://github.com/sambatech/player_sdk_ios/wiki/Offline#211-criando-uma-sambadownloadrequest)

Configuração de uma media offline protegida por DRM durante fluxo de reprodução.

```swift

// Verificando se a media já foi baixada e obtendo a instancia da mesma
        if let offlineMedia = SambaDownloadManager.sharedInstance.getDownloadedMedia(for: "Media Id...") {
            
            let mediaConfig = offlineMedia as! SambaMediaConfig
             
            // É sempre nescessário passar um token válido para medias protegidas por DRM, mesmo para as offlines
            if mediaConfig.drmRequest != nil {
                mediaConfig.drmRequest?.token = mediaInfo.drmToken
            }
            
            // Preparação de uma media para reprodução offline em uma instância de SambaApi
            SambaApi().prepareOfflineMedia(media: mediaConfig, onComplete: { [weak self] (sambaMedia) in
                
                guard let strongSelf = self else {return}
                strongSelf.sambaPlayer?.destroy()
                strongSelf.sambaPlayer?.media = sambaMedia!
                strongSelf.sambaPlayer?.play()
                
            }) { [weak self] (error, response) in
                guard let strongSelf = self else {return}
                strongSelf.showErrorDialog("Erro ao carregar a media.")
            }
            
        } 

```

Ver mais em: 
[Reproduzindo uma media offline](https://github.com/sambatech/player_sdk_ios/wiki/Offline#33-reproduzindo-uma-media-offline)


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
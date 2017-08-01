### Dependências
- IMA SDK: **3.6.0**

Como ainda não utilizamos o CocoaPods para gestão das dependências devido a limitações do mesmo (interoperabilidade entre Swift/ObjC em bibliotecas dinâmicas), e pelo fato do IMA SDK ter se tornado uma biblioteca dinâmica, é necessário realizar _**embed**_ e _**link**_ explicitamente do IMA SDK e somente _**link**_ do WebKit.framework conforme a [documentação do Google](https://developers.google.com/interactive-media-ads/docs/sdks/ios/quickstart), na seção "Manually, using the SDK download".

### Configurações possíveis através dos dados da mídia
- **Timeout** de carregamento do VAST
- Número máximo de **redirects** de VAST
- Habilitar/Desabilitar modo **debug**
- Todas [configurações de **exibição**](https://developers.google.com/interactive-media-ads/docs/sdks/ios/reference/Classes/IMAAdsRenderingSettings) dos anúncios

### Exemplos
Após a resposta de uma requisição de mídia ou de posse da instância de `SambaMedia`, é possível efetuar diversas configurações para restringir ou otimizar a entrega de anúncios. Por exemplo:
###### Swift
```swift
media.adsSettings.mimeTypes = ["video/mp4", "application/x-mpegURL"]
media.adsSettings.maxRedirects = 1
media.adsSettings.playAdsAfterTime = 5
media.adsSettings.vastLoadTimeout = 8
```
###### Objective-C
```objective-c
media.adsSettings.mimeTypes = @[@"video/mp4", @"application/x-mpegURL"];
media.adsSettings.maxRedirects = 1;
media.adsSettings.playAdsAfterTime = 5;
media.adsSettings.vastLoadTimeout = 8;
```
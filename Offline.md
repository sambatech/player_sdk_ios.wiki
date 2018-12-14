## Offline Playback

O Offline Playback do Samba Player tem como objetivo oferecer a capacidade do usuário realizar downloads de medias  e reproduzi-las quando o mesmo não tiver uma conexão com a internet disponível. O escopo abaixo é abrangido pela feature:

- Download de medias dos tipos:
   - HLS (SEM AES-128)
   - Progressive (mp3, mp4, srt, etc.)

- Funcionalidades Básicas:
   - Fornecimento das resoluções existentes para download e o seu respectivo tamanho em MB 
   - Realizar Download
   - Fornecimento do status atual do download
   - Cancelar Download
   - Cancelar Todos Downloads em Andamento
   - Pausar e Reiniciar um Download específico
   - Pausar ou Reiniciar Todos Downloads em Andamento
   - Apagar uma media baixada
   - Apagar todas as medias baixadas
   - Verificação se uma media está sendo baixada ou já foi baixada
   - Listagem de todas as medias baixadas
   - Playback offline de medias

 - Funcionalidades Avançadas:
    - Pausa e Reinício automático dos Downloads quando existe falha de conexão 
    - Download de legendas, podendo o usuário selecionar qual ele quer baixar

 - Funcionalidades DRM:
    - Download de Licenças para playback offline
    - Gerenciamento de expiração de licenças durante grandes períodos de inatividade
    - Playback offline de medias protegidas
    - Ocultamento de imagem do video durante screenshots e/ou espelhamento de tela para medias protegidas (online ou offline)



Abaixo segue os passos necessários para utilizar o Offline Playback:

### 1. Setup 

#### 1.1 Atualizar SDK SambaPlayer

Para utilizar o playback offline é necessário utilizar uma versão igual ou superior a "2.0.0" do player:

```txt

github "sambatech/player_sdk_ios" ~> 2.0.0

```

#### 1.2 Inicializar SambaDownloadManager na Classe Application do projeto

No SDK do Samba Player, todos os fluxos e verificações relacionadas com downloads são realizadas através da instância única("**SambaDownloadManager.sharedInstance**") de SambaDownloadManager. Para que o SDK trabalhe de forma correta é necessário inicializar o gerenciador de downloads no método "**application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?)**" da classe UIApplicationDelegate da aplicação como no exemplo abaixo:

```swift
@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

	
	...

	func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
	
           ...
        
           SambaDownloadManager.sharedInstance.config()
        
	   return true
	}

        ...
}

```

> **É possível passar um tempo máximo de expiração de licenças offline para conteúdos protegidos por DRM passando um valor em minutos no parâmetro "maximumDurationTimeForLicensesOfProtectedContentInMinutes" no método "config()". Após o tempo de expiração usuário precisará está conectado a internet para renovar a licença. Caso não seja passado nenhum valor as licenças valerão por 20 dias.**

```swift

 SambaDownloadManager.sharedInstance.config(maximumDurationTimeForLicensesOfProtectedContentInMinutes: 28800)

```

### 2. Download de Medias

#### 2.1 Realizando downloads de Medias

Para efetuar downloads através de SambaDownloadManager é necessário antes solicitar as informações disponíveis da determinada media, como resoluções disponíveis para download e seus tamanhos em MB,  podendo, quando disponibilizadas essas informações, ser construída uma interface gráfica para o usuário selecionar o que deseja baixar. Após o usuário selecionar o que deseja o download pode ser realizado.

##### 2.1.1 Criando uma SambaDownloadRequest

SambaDownloadRequest é uma classe que contém todos os dados necessários para a efetuação de um download no SDK, sendo a mesmo preenchido durante o fluxo de solicitação de download por parte do usuário. O primeiro passo para se solicitar um download é criar uma instância de SambaDownloadRequest passando o Project Hash e ID de uma media:

```swift
  let sambaDownloadRequest = SambaDownloadRequest(mediaId: "Samba Media Id...", projectHash: "Project Hash...")
```

Caso se trate de uma solicitação de download de media protegida por DRM é necessário colocar o DRM token em SambaDownloadRequest:

```swift
 sambaDownloadRequest.drmToken = "DRM token..."          
```

##### 2.1.2 Preparando um download

Após criar uma SambaDownloadRequest é necessário preparar o download, que é o processo onde se obtém os dados da média ao qual se quer baixar, como resoluções e seus tamanhos em MB, legendas(quando houver), etc. A solicitação das informações é feita através do método "SambaDownloadManager.sharedIntance.prepareDownload()" passando a "SambaDownloadRequest" criada no passo anterior como primeiro parâmetro, um callback de sucesso , e um callback de error:

```swift

 SambaDownloadManager.sharedInstance.prepareDownload(with: sambaDownloadRequest, successCallback: { [weak self](sambaDownloadRequest) in
            guard let strongSelf = self else {return}
            
            strongSelf.enableProgress(false)
            strongSelf.buildResolutionsDialog(with: request, onClick: { (sambaTrack) in
                
               ...
            })
            
        }, errorCallback: { [weak self] (error, msg) in
            guard let strongSelf = self else {return}
            strongSelf.enableProgress(false)
            strongSelf.showErrorDialog("Error ao preparar o Download.")
        })

```

O "prepareDownload" possui dois callbacks que são invocados dependendo do resultado da preparação de um download:

```swift
successCallback: { in
 ...
}
```
É chamado quando a preparação do download obteve sucesso e uma SambaDownloadRequest é retornada via parâmetro contendo dados da media em questão:

```java
errorCallback: { in
 ...
}
```
É chamado quando a preparação do download falhou.

##### 2.1.3 Manipulando uma SambaDownloadRequest

Após a preparação de um download, a SambaDownloadRequest retornada pelo callback "successCallback:" já possui as informações necessárias para o usuário iniciar um download. Abaixo os atributos da classe com as respectivas descrições:

```swift

public class SambaDownloadRequest {
    
    public var mediaId: String // ID da media para download
    public var projectHash: String // Project Hash da media para download
    public var drmToken: String? // DRM token para medias protegidas
    
    public var sambaMedia: SambaMedia? // Instância de SambaMedia para o ID passado em "mediaId"

    
    public var sambaVideoTracks: [SambaTrack]? // Lista de resoluções de video disponíveis para download 
    public var sambaAudioTracks: [SambaTrack]? // Lista de faixas de audio disponíveis para download 
    public var sambaSubtitles: [SambaSubtitle]? // Lista de legendas disponíveis para download representadas por SambaSubtitle
    
    
    public var sambaTrackForDownload: SambaTrack?  Resolução de video ou faixa de áudio para se efetuar o download
    public var sambaSubtitleForDownload: SambaSubtitle? Legenda para se efetuar o download
    
}

```

###### 2.1.3.1 SambaTrack

A struct SambaTrack representa uma resolução ou uma faixa de áudio que está disponível para download. Abaixo a descrição dos atributos:

```swift

public struct SambaTrack {
    public var title: String //Título padrão para a track. Ex: "1920p"
    public var sizeInMb: Double  // Tamanho da track em MB
    public var width: Int // tamanho da largura da resolução da track, quando video. Ex: 1920
    public var height: Int // tamanho da altura da resolução da track, quando video. Ex: 1080
    public var isProgressive: Bool // Informa se uma track é progressiva(Ex: mp3, mp4, etc.).
}

```

Através de SambaTrack é possível construir uma interface para o usuário selecionar qual resolução o mesmo deseja baixar mostrando o tamanho que a mesma ocupará na memória. Abaixo um exemplo de layout:

![Resolutions Alert](https://i.imgur.com/4G1EKxq.png)

###### 2.1.3.2 SambaSubtitle

A struct SambaSubtitle representa uma legenda que está disponível para download. Abaixo a descrição dos atributos:

```swift
public struct SambaSubtitle {
    public var title: String // Título da legenda. Ex: Português
}
```

##### 2.1.4 Iniciando o download

Para iniciar um download basta invocar para o método "SambaDownloadManager.sharedInstance.performDownload(with: sambaDownloadrequest)" passando a SambaDownloadRequest preparada com o campo "sambaTrackForDownload" preenchido. Abaixo um exemplo quando um click de uma Dialog que exibe as resoluções existentes é invocado:

```swift

          strongSelf.buildResolutionsDialog(with: sambaDownloadrequest, onClick: { (sambaTrack) in
                
                sambaDownloadrequest.sambaTrackForDownload = sambaTrack
                
                if let subtitles = sambaDownloadrequest.sambaSubtitles, !subtitles.isEmpty {
                     sambaDownloadrequest.sambaSubtitleForDownload = subtitles[0]
                }
                
                SambaDownloadManager.sharedInstance.performDownload(with: sambaDownloadrequest)
            })

```

O atributo "sambaSubtitleForDownload" de SambaDownloadRequest pode ser utilizado para baixar uma legenda da media em questão caso exista.

Após invocar "performDownload(with:)" com uma SambaDownloadRequest válida o  Download será iniciado.

Caso o download tenha uma legenda associada, a mesma serão baixada ao final do download da media.

#### 2.2 Escutando status de downloads

No SDK do Samba Player é possível obter status de downloads durante os seus progressos, para isso basta adicionar observers em "NotificationCenter.default" para notificações com nome igual a "SambaDownloadStateChanged". Abaixo um exemplo de adição de observer: 

```swift

 var media: MediaInfo? {
        didSet {
            mediaTitleLabel.text = media?.title
            
            // Adição de observer para SambaDownloadStateChanged
            NotificationCenter.default.addObserver(self,
                                           selector: #selector(handlerDownloadState(_:)),
                                           name: .SambaDownloadStateChanged, object: nil)
            
            updateViews()
           
        }
    }

```

o método/selector "handlerDownloadState()" é invocado toda vez que um status de download muda na aplicação para downloads que estão sendo executados.

```swift

@objc func handlerDownloadState(_ notification: Notification) {
        guard let downloadState = DownloadState.from(notification: notification), downloadState.downloadData.mediaId == media?.mediaId else {
            return
        }
        
        updateViews()
        
        updateProgress(downloadState)
        
    }

```


O  método "handlerDownloadState()" recebe uma Notification que pode ser transformada em um DownloadState através de "DownloadState.from(notification:)"

##### 2.2.1 Obtendo o estado de um download através de DownloadState

DownloadState é uma struct responsável pro fornecer dados de downloads que estão em andamento e pode ser obtida através de DownloadState.from(notification:), como exemplificado acima. Abaixo da descrição dos atributos e da enumeração State que faz parte do contexto:

```swift

public struct DownloadState {
    public var downloadPercentage: Float // Fornece a porcentagem atual do download, podendo ser de 0.0 a 100.0
    public var downloadData: DownloadData // Objeto que fornece dados complementares sobre o download, incluindo o id da Samba Media ao qual está relacionado. (Descrição no tópico 2.2.1.1)
    public var state: State // Fornece o estado atual do download em questão
    
    public enum State: String {
        case WAITING // O download está aguardando para ser iniciado
        case COMPLETED // O download foi completado
        case CANCELED // O download foi cancelado
        case IN_PROGRESS // O download está em progresso
        case FAILED // O download falhou
        case DELETED // O download foi deletado
        case PAUSED // O download foi pausado
        case RESUMED // O download foi resumido após pausado
    } 
}

```

###### 2.2.1.1 A struct DownloadData

A struct DownloadData é responsável por fornecer dados essenciais e complementares de downloads que estão em andamento. Abaixo a descrição dos atributos:

```swift

public struct DownloadData {
    public var mediaId: String // ID da Samba Media ao qual o download está relacionado
    public var mediaTitle: String // Título da Samba Media que está em download
    public var totalDownloadSizeInMB: Double // Tamanho total do download in MB
    public var sambaMedia: SambaMediaConfig? // Instância de SambaMedia ao qual o download está relacionado
    public var sambaSubtitle: SambaSubtitle? // Instância de SambaSubtitle relacionado ao download. Se esse atributo dor diferente de null, o download em questão se trata de um download de legenda.
}
```


#### 2.3 Gerenciando downloads

Através de SambaDownloadManager é possível efetuar diversas operações relacionadas a downloads, como cancelar, cancelar todos, pausar, pausar todos, resumir, resumir todos, deletar, deletar todos, etc.

##### 2.3.1 Cancelando todos os downloads em andamento ou em fila

Para cancelar todos os downloads em andamento basta invocar o método "cancelAllDownloads()" em SambaDownloadManager:

```swift

SambaDownloadManager.sharedInstance.cancelAllDownloads()

```

##### 2.3.2 Cancelando um download em andamento ou em fila

Para cancelar um download em andamento basta invocar o método "cancelDownload(for:)" em SambaDownloadManager passando o id da media:

```swift

 if (SambaDownloadManager.sharedInstance.isDownloading(mediaID)) {

    SambaDownloadManager.sharedInstance.cancelDownload(for: mediaID)
  
 }

```

> **O método "isDownloading(mediaID)" pode ser utilizado para verificar se uma media está sendo baixada**

##### 2.3.3 Deletando todos os downloads

Para deletar todos os downloads basta invocar o método "deleteAllMedias()" em SambaDownloadManager:

```swift

SambaDownloadManager.sharedInstance.deleteAllMedias()

```

##### 2.3.4 Deletando um download

Para deletar um download em andamento basta invocar o método "deleteMedia(for:)" em SambaDownloadManager passando o id da media:

```java

if (SambaDownloadManager.sharedInstance.isDownloaded(mediaID)) {

   SambaDownloadManager.sharedInstance.deleteMedia(for: mediaID)
    
}

```

> **O método "isDownloaded(mediaID)" pode ser utilizado para verificar se uma media já foi baixada**

##### 2.3.5 Pausando todos os downloads

Para pausar todos os downloads basta invocar o método "pauseAllDownloads()"

```swift

SambaDownloadManager.sharedInstance.pauseAllDownloads()

```

##### 2.3.6 Resumindo todos os downloads

Para resumir todos os downloads basta invocar o método "resumeAllDownloads()"

```swift

SambaDownloadManager.sharedInstance.resumeAllDownloads()

```

##### 2.3.7 Pausar um download

Para pausar um download basta invocar o método "pauseDownload(for:)" passando o id da media

```swift

 if (SambaDownloadManager.sharedInstance.isDownloading(mediaID)) {

    SambaDownloadManager.sharedInstance.pauseDownload(for:mediaID)
  
 }

```

##### 2.3.8 Resumindo um download

Para resumir um download pausado basta invocar o método "resumeDownload(for:)" passando o id da media

```swift

 if (SambaDownloadManager.sharedInstance.isPaused(mediaID)) {

    SambaDownloadManager.sharedInstance.resumeDownload(for:mediaID)
  
 }

```

> **O método "isPaused(mediaID)" pode ser utilizado para verificar se uma download de uma media está pausado**

### 3. Medias Offline

#### 3.1 Obtendo todas as medias que estão baixadas

Para obter todas as medias que estão baixadas basta chamar o método "getAllDownloadedMedia() " em SambaDownloadManager:

```swift

   let medias = SambaDownloadManager.sharedInstance.getAllDownloadedMedia() ;

```

#### 3.2 Obtendo uma media que está baixada

Para obter uma as media que está baixada basta chamar o método "getDownloadedMedia(for:)" em SambaDownloadManager passando o id da media como parametro:

```swift

   let media = SambaDownloadManager.sharedInstance.getDownloadedMedia(for: mediaID);

```

> **O método "getDownloadedMedia(for:)" retorna nil caso a media não tenha sido baixada**

#### 3.3 Reproduzindo uma media offline

Para reproduzir uma media é necessário primeiro verificar se mesma está baixada através dos métodos "isDownloaded(mediaID)" ou "getDownloadedMedia(for:)" de SambaDownloadManager, e caso sim, chamar a o método "prepareOfflineMedia()" em uma instância de SambaApi passando uma SambaMedia offline como primeiro parâmetro e callbacks de sucesso e error. O código abaixo mostra como deve ser a reprodução de uma media offline:

```swift

 func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        tableView.deselectRow(at: indexPath, animated: false)
        
        let mediaInfo = mediaList[indexPath.row]
        
        // Verificando se a media já foi baixada e obtendo a instancia da mesma
        if let offlineMedia = SambaDownloadManager.sharedInstance.getDownloadedMedia(for: mediaInfo.mediaId!) {
            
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
            
        } else { // Execução normal de medias não baixadas
            SambaApi().requestMedia(SambaMediaRequest(projectHash: mediaInfo.projectHash!, mediaId: mediaInfo.mediaId!), onComplete: { [weak self] (sambaMedia) in
                
                guard let strongSelf = self else {return}
                
                if let sambaConfig = sambaMedia as? SambaMediaConfig, let drmRequest = sambaConfig.drmRequest {
                    drmRequest.token = mediaInfo.drmToken
                }
                
                strongSelf.sambaPlayer?.destroy()
                strongSelf.sambaPlayer?.media = sambaMedia!
                strongSelf.sambaPlayer?.play()
                
            }) { [weak self] (error, response) in
                guard let strongSelf = self else {return}
                strongSelf.showErrorDialog("Erro ao carregar a media.")
            }
        }
        
    }

```


> **Caso o tempo da licença DRM expire e o usuário não tenha acesso a internet, a media protegida ficará bloqueada, necessitando uma renovação online da licença.**

### 4. Sample App

O Sample App do SDK iOS do Samba Player possui um exemplo detalhado da utilização do Offline Playback. A maioria os recursos abordados acima podem ser vistos na OfflineViewController presente no projeto:
[OfflineViewController](https://github.com/sambatech/player_sdk_android/blob/master/sample/src/main/java/com/sambatech/sample/activities/OfflineActivity.java)
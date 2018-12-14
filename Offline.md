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



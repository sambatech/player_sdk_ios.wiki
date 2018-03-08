# Premissas para publicar na App Store

O SambaPlayer SDK utiliza o Carthage como gerenciador de dependências. Este produz um artefato que abrange as mais diversas arquiteturas, no intuito de suportar tanto simuladores quanto dispositivos reais.

Entretanto, a App Store exige que os aplicativos suportem apenas dispositivos físicos, necessitando assim, a remoção da compatibilidade com as arquiteturas diversas no binário gerado.

Para isto, basta seguir os passos abaixo.

### 1) Extrair as arquiteturas exigidas pela App Store em binários separados

`lipo -extract "arm64" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer`

`lipo -extract "armv7" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer2`

### 2) Gerar um novo binário a partir das arquiteturas extraídas

`lipo -create SambaPlayer SambaPlayer2 -o SambaPlayerNew`

### 3) Verificar se o novo binário suporta somente as arquiteturas extraídas

`lipo -info SambaPlayerNew`

#### Exemplo de saída

`Architectures in the fat file: SambaPlayerNew are: armv7 arm64`

### 4) Subistuir o binário original pelo novo

Após esse processo, deve-se substituir o arquivo `<pasta-do-projeto>/Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer` pelo `SambaPlayerNew` gerado (manter o nome original: `SambaPlayer`).

### 5) Em seguida, remova as arquiteturas incompatíveis (e.g. `x86_64`, `i386`) no seguinte diretório

`Carthage/Build/iOS/SambaPlayer.framework/Modules`

## Referências

http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/
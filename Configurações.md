# Deploy
### Extrair as arquiteturas desejadas (configuradas no projeto) do binário

`lipo -extract "arm64" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer_arm64`

`lipo -extract "armv7" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer_armv7`

### Concatenar as arquiteturas desejadas gerando o binário final

`lipo -create SambaPlayer_arm64 SambaPlayer_armv7 -o SambaPlayer`

### Verificar se as arquiteturas desejadas foram incluídas corretamente

`lipo -info SambaPlayer`

Exemplo de saída: `Architectures in the fat file: SambaPlayerNew are: armv7 arm64`

### Substituir o binário original pelo final

`mv SambaPlayer Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer`

Se necessário, faça uma cópia do binário original: `cp Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer_old`

### Em seguida, remover os arquivos correspondentes às arquiteturas removidas no seguinte diretório

`Carthage/Build/iOS/SambaPlayer.framework/Modules/SambaPlayer.swiftmodule/`

http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/

# Gerar docs
`jazzy --output "path"`

Deletar todos arquivos e pastas **visíveis** da raíz do branch `gh-pages` e direcionar a saída (path) do `jazzy` para esse local.

https://github.com/realm/jazzy
# Premissas para publicar app na Loja  com o SambaPlayer

## Extrair para as arquiteturas desejadas
`lipo -extract "arm64" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer`

`lipo -extract "armv7" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer2`

## Merge com as arquiteturas criadas
`lipo -create SambaPlayer SambaPlayer2 -o SambaPlayerNew`

##Listar as arquiteturas, se foram criadas corretamente

***Exemplo de saída: `Architectures in the fat file: SambaPlayerNew are: armv7 arm64`***

`lipo -info SambaPlayerNew`

***Após esse processo, deve substituir o arquivo em: `Carthage/Build/iOS/SambaPlayer.framework pelo SambaPlayerNew`***

***Depois apagar as arquiteturas indesejadas em: `Carthage/Build/iOS/SambaPlayer.framework/Modules`***

## Script para solucionar o problema de forma automatizada - **Não foi testado**
http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/
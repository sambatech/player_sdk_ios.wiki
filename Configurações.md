# Deploy
### Extrair as arquiteturas desejadas (ou configuradas no projeto) do binário

`lipo -extract "arm64" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer_arm64`

`lipo -extract "armv7" Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer -o SambaPlayer_armv7`

### Concatenar as arquiteturas desejadas substituindo o binário final

`lipo -create SambaPlayer_arm64 SambaPlayer_armv7 -o Carthage/Build/iOS/SambaPlayer.framework/SambaPlayer`

### Verificar se as arquiteturas foram criadas corretamente

`lipo -info SambaPlayerNew`

*Exemplo de saída: `Architectures in the fat file: SambaPlayerNew are: armv7 arm64`*

### Em seguida, apagar os arquivos correspondentes às arquiteturas indesejadas 

`Carthage/Build/iOS/SambaPlayer.framework/Modules`

http://ikennd.ac/blog/2015/02/stripping-unwanted-architectures-from-dynamic-libraries-in-xcode/
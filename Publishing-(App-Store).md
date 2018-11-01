# Premissas para publicar na App Store ou Exportar binário.

O SambaPlayer SDK utiliza o Carthage como gerenciador de dependências. Este produz um artefato que abrange as mais diversas arquiteturas, no intuito de suportar tanto simuladores quanto dispositivos reais.

Entretanto, a App Store exige que os aplicativos suportem apenas dispositivos físicos, necessitando assim, a remoção da compatibilidade com as arquiteturas diversas no binário gerado.

Para isto, basta seguir os passos abaixo:

## 1. Gerar xArquive do Target/Projeto

Gerar o xcarchive normalmente do Target/Projeto a ser publicado na App Store ou ser exportado e abrir o mesmo no finder:

![Pub 1](https://i.imgur.com/lng429g.png)

## 2. Abrir o diretório do xcarchive no Terminal

O diretório pode ser facilmente aberto arrastando o arquivo mostrado no finder diretamente para o terminal precedido de um comando "cd". As imagens abaixo exemplificam o processo:

![Pub 2](https://i.imgur.com/7WjFFaF.png)

![Pub 3](https://i.imgur.com/dCLOkpr.png)

![Pub 4](https://i.imgur.com/GIaTF3V.png)

## 3. Executar scripts no path do xcarquive

Após o passo anterior de abrir o path do xcarquive no terminal, executar os três scripts anexados abaixo (lipoGoogleCast.sh, lipoGoogleMedia.sh e lipoSambaPlayer.sh) no mesmo com o nome do target na frente.

> Para os scripts que limpam as arquiteturas dos binários xcarquive funcionarem corretamente o nome do Target do projeto não pode conter espaços em branco.

Abaixo exemplos de execução dos scripts em xcarquives gerados do Target "testepublicacao":

Script 1

![Pub 5](https://i.imgur.com/YyDlDnv.png)

Script 2

![Pub 6](https://i.imgur.com/GJ8dU12.png)

Script 3

![Pub 7](https://i.imgur.com/kfGX67m.png)

Após o processo acima o binário estará pronto para ser exportado ou publicado na App Store.

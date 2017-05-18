### Criticalidade
Criticalidade|Comportamento
-|-
Crítico|O player será destruído e exibida uma mensagem de erro
Recuperável|Será exibida uma mensagem de erro e o player tentará se recuperar
Info|Será exibida uma mensagem de erro
Mínimo|O player continuará a reprodução sem exibir erro algum

---

### Códigos de erros
Código|Descrição|Criticalidade
-|-|-
-1|Mínimo|Erro desconhecido
1|Crítico|O formato da URL é inválido
2|Crítico|Erro ao criar o player interno
3|Crítico|Reprodução de mídia segura em dispositivo desbloqueado (rooted)
4|Crítico|Player interno não carregado

---

#### Links externos

Para demais erros, por favor consulte a [lista de erros oficial](https://developer.apple.com/reference/foundation/foundation_constants#//apple_ref/doc/constant_group/URL_Loading_System_Error_Codes) fornecida pela Apple e no [StackOverflow](http://stackoverflow.com/a/9415479/3688598) para outros erros não documentados pela Apple.
# Finn — Atualizações para Android

Repositório oficial de distribuição de versões do **Finn Financeiro**, desenvolvido pela F. Labs.

Os APKs são publicados após validação técnica e disponibilizados ao próprio aplicativo por meio de um manifesto HTTPS com versão, URL, tamanho e SHA-256. O Finn verifica o arquivo antes de abrir o instalador do Android, que solicita a confirmação do usuário.

O código-fonte e os dados financeiros pessoais não são publicados neste repositório.

## Compatibilidade e segurança

- **Nome apresentado ao usuário:** Finn
- **Identificador técnico atual:** `com.flabs.finn.homolog` — permanece fixo para preservar atualizações da instalação existente
- **Canal técnico:** `updates/beta.json` — endereço mantido por compatibilidade, sem uso da palavra no nome público
- **Assinatura:** certificado de homologação fixo para as versões já instaladas; não deve ser utilizado para distribuição comercial
- **Instalação:** somente com consentimento pelo instalador Android; não há atualização silenciosa
- **Integridade:** verificação SHA-256, versão, identificador e certificado antes do instalador

## Estado de distribuição

Ainda não há release pública no canal. O aplicativo informa essa situação corretamente e permanece utilizável offline. A publicação depende de credencial de escrita restrita ao repositório de releases e aprovação dos testes, seguida de homologação física do upgrade e do backup/restauração.

Não desinstale a versão existente para atualizar. Exporte um backup previamente e confira saldos e assinaturas após a instalação.

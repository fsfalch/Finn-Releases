# Finn — Atualizações públicas Beta

Este repositório público é o canal de distribuição de APKs **de homologação** do Finn Financeiro, desenvolvidos no repositório privado de código da F. Labs.

O aplicativo consulta [o manifesto Beta](updates/beta.json) por HTTPS e só apresenta atualizações quando a versão publicada é superior à instalada.

Para cada release, o manifesto fornece versão, URL oficial e SHA-256. O Finn baixa o APK, verifica o arquivo e pede ao **instalador do Android** autorização para atualizar. Não existe instalação silenciosa.

- Identificador Beta: `com.flabs.finn.homolog`
- Certificado Beta: assinatura fixa exclusiva para testes e preservada entre as versões 0.4, 0.5 e 0.6
- Conteúdo deste repositório: APKs de distribuição e manifesto, sem dados financeiros
- O canal de produção utilizará assinatura própria e testes adicionais de segurança

**Situação do canal:** a consulta de versões foi implementada no Finn 0.6.0; a primeira publicação pública do APK depende da configuração da credencial `FINN_RELEASES_TOKEN` e da homologação do build Android. Enquanto não houver release, o manifesto indica `status: unpublished` e o aplicativo não anuncia atualizações inexistentes.

A instalação no Android preserva dados e aplicativos apenas quando o mesmo identificador de pacote e a mesma assinatura são mantidos. Faça backup antes de atualizar.

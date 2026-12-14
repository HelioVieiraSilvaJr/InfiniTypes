# Distribuição do InfiniTypes (macOS)

Os comandos rodam na pasta `apple/` e geram `apple/dist/InfiniTypes-macos-<versão>.dmg`. O app sai universal (Apple Silicon e Intel) e exige macOS 26 ou mais novo.

| Comando | Assinatura | No outro Mac |
|---|---|---|
| `make dmg` | A de `Config/Signing.xcconfig`: ad hoc, ou o seu time se houver `Signing.local.xcconfig` | Na primeira vez: Ajustes do Sistema → Privacidade e Segurança → **Abrir Mesmo Assim** |
| `make notarize` | Developer ID + notarização da Apple | Abre direto, sem aviso |

## Preparar a notarização (uma vez por Mac de desenvolvimento)

É preciso ter o Apple Developer Program pago e o time configurado em `apple/Config/Signing.local.xcconfig` (ver [`CONTRIBUTING.md`](../CONTRIBUTING.md#assinatura)).

### 1. Certificado "Developer ID Application"

Só o **Account Holder** do time pode criar esse certificado.

- **Pelo Xcode (mais simples):** Xcode → Settings → Accounts → adicione o seu Apple ID, se ainda não estiver lá → selecione o time → **Manage Certificates…** → **+** → **Developer ID Application**.
- **Pelo site:**
  1. No Acesso às Chaves, abra Assistente de Certificado → Solicitar um Certificado de uma Autoridade de Certificação → salve em disco.
  2. Em [developer.apple.com/account/resources/certificates](https://developer.apple.com/account/resources/certificates), clique em **+**, escolha **Developer ID Application** e envie o arquivo `.certSigningRequest`.
  3. Baixe o `.cer` e dê dois cliques para instalar.

Para conferir, este comando deve listar uma linha `Developer ID Application: … (<ID do seu time>)`:

```bash
security find-identity -v -p codesigning
```

### 2. Perfil de notarização no Keychain

Há duas formas. As duas guardam a credencial no Keychain, sem deixar nada em arquivo do projeto.

**Com chave da API do App Store Connect (recomendado):** em App Store Connect → Usuários e acesso → Integrações → API do App Store Connect, gere uma chave de equipe e baixe o `.p8`. O Issuer ID aparece no topo da mesma página.

```bash
xcrun notarytool store-credentials "InfiniTypes" --key ~/Downloads/AuthKey_<ID>.p8 --key-id <ID> --issuer <Issuer ID>
```

**Com Apple ID:** crie uma **senha específica de app** em [account.apple.com](https://account.apple.com), em Início de Sessão e Segurança → Senhas Específicas de Apps. O comando pede essa senha.

```bash
xcrun notarytool store-credentials "InfiniTypes" --apple-id <seu Apple ID> --team-id <ID do seu time>
```

Um erro 403 ("A required agreement is missing or has expired") quer dizer que há um contrato pendente em [developer.apple.com/account](https://developer.apple.com/account) ou em App Store Connect → Negócios.

### 3. Gerar

```bash
make notarize
```

O comando assina o app e o `.dmg` com Developer ID e envia o `.dmg` para a Apple. A espera costuma ser de 1 a 5 minutos. No fim, ele grampeia o ticket de aprovação no `.dmg` e confere o resultado com o Gatekeeper.

Se a Apple recusar o envio, o motivo aparece com o comando abaixo, usando o `id` que o `notarytool submit` mostrou:

```bash
xcrun notarytool log <id> --keychain-profile InfiniTypes
```

## Notarizar na CI, a cada versão

Opcional. Com a configuração abaixo, enviar uma tag `v<versão>` faz o workflow **macOS** gerar o `.dmg` notarizado e anexá-lo à Release, como rascunho se ela ainda não existir. A tag precisa ter a mesma versão de `MARKETING_VERSION`, em `apple/project.yml`. Sem a variável `APPLE_TEAM_ID`, essa parte é pulada e o `.dmg` sai pelo `make notarize`, no seu Mac.

Os segredos ficam cifrados no GitHub e só chegam ao job da tag. Quem tem permissão de escrita no repositório consegue usá-los, então não os configure num repositório com colaboradores em quem você não confia.

1. No Acesso às Chaves, em **Meus Certificados**, clique com o botão direito em **Developer ID Application**, escolha **Exportar** e salve como `.p12`, com uma senha forte.
2. Na raiz do projeto, envie os segredos. Os comandos sem arquivo pedem o valor:

   ```bash
   gh variable set APPLE_TEAM_ID --body "<ID do seu time>"
   base64 -i <caminho do .p12> | gh secret set DEVELOPER_ID_P12
   gh secret set DEVELOPER_ID_P12_PASSWORD
   gh secret set NOTARY_KEY < <caminho do AuthKey_….p8>
   gh secret set NOTARY_KEY_ID
   gh secret set NOTARY_ISSUER_ID
   ```

3. Apague o `.p12` exportado.

## Instalação pelo terminal (Homebrew e Scoop)

A receita do Homebrew fica em [HelioVieiraSilvaJr/homebrew-tap](https://github.com/HelioVieiraSilvaJr/homebrew-tap), e o manifesto do Scoop, para o Windows, em [HelioVieiraSilvaJr/scoop-bucket](https://github.com/HelioVieiraSilvaJr/scoop-bucket). Nos dois, um workflow confere a cada 6 horas a versão mais recente do InfiniTypes, inclusive as de pré-lançamento, e atualiza a versão e os hashes. Para atualizar na hora, rode o workflow **Atualizar o InfiniTypes** na aba **Actions** de cada repositório.

Para a atualização encontrar os arquivos, cada Release precisa da tag `v<versão>` e destes nomes: `InfiniTypes-macos-<versão>.dmg`, `InfiniTypes-windows-x64.zip` e `InfiniTypes-windows-arm64.zip`.

## Observações

- **Permissões:** Microfone e Acessibilidade ficam ligadas à assinatura. No mesmo Mac, o build com Developer ID conta como um app diferente do build de desenvolvimento e pede as permissões de novo.
- **O que não vai junto:** a chave da API (Keychain de cada Mac), o histórico, o glossário e o modelo de voz, que ficam em `~/Library/Application Support/InfiniTypes`. O modelo é baixado no primeiro uso, ~630 MB.
- **Versão antiga:** na primeira abertura, o app traz os dados da versão 0.1.0, que se chamava InfinidimTypes: a pasta de dados, as preferências e a chave da API.

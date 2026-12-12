# Publicar o CCB Piano na App Store (do Windows, sem Mac)

O caminho é o **Expo EAS**: o `eas build` compila o app iOS em Macs da Expo na
nuvem e o `eas submit` envia o arquivo para o App Store Connect. Tudo roda do
Windows. Para testar no iPhone, use o **TestFlight** (o simulador do iOS não
roda no Windows).

## O que já está pronto no projeto

| Item | Onde | Valor |
| --- | --- | --- |
| Bundle ID (permanente após a 1ª publicação) | `app.json` → `ios.bundleIdentifier` | `com.lucabertazzoli.ccbestudosmusicais` |
| Criptografia (dispensa o formulário de exportação) | `app.json` → `ios.config.usesNonExemptEncryption` | `false` |
| Texto da permissão do microfone | plugin `react-native-audio-api` no `app.json` | sai no Info.plist como `NSMicrophoneUsageDescription` |
| Manifesto de privacidade da Apple (APIs com "motivo obrigatório") | `app.json` → `ios.privacyManifests` | UserDefaults, FileTimestamp, SystemBootTime, DiskSpace |
| Imagem de build | `eas.json` → `build.production.ios.image` | `sdk-57` = macOS Tahoe 26.5 + **Xcode 26.6** (atende à regra da Apple de enviar com Xcode 26 / iOS 26 SDK) |
| Versão mínima do iOS | gerada pelo Expo SDK 57 | iOS 16.4 (acima do mínimo de iOS 13 exigido) |
| Número do build | `eas.json` → `appVersionSource: remote` + `autoIncrement` | o EAS aumenta sozinho a cada build de produção |
| Política de privacidade | `public/privacidade.html` | publicada junto com o site em `/privacidade.html` |

> **Não fixe `image: "latest"`**: hoje ela usa Xcode 27, e apps do SDK 57
> compilados nele só abrem no iOS 27 se ativarem o ciclo de vida por cenas.

## ⚠️ Bloqueio antes de enviar: o ícone

O ícone atual (`assets/expo.icon` e `assets/images/icon.png`) é o **logotipo
padrão do template do Expo**, não um ícone do CCB Piano. A Apple recusa apps com
ícone provisório ou com a marca de outra empresa. Antes do primeiro envio:

1. Crie o ícone do app em **1024 × 1024 px**, PNG, **sem transparência** (fundo
   totalmente opaco) e sem cantos arredondados (o iOS arredonda sozinho).
2. Substitua `assets/images/icon.png` por ele.
3. Para o iOS, o `app.json` usa `assets/expo.icon` (formato do Icon Composer
   do iOS 26). Ou você recria esse arquivo no Icon Composer (precisa de Mac),
   ou troca no `app.json` a linha `"icon": "./assets/expo.icon"` (dentro de
   `ios`) por `"icon": "./assets/images/icon.png"`.

A splash (`assets/images/splash-icon.png`) também é a do template (um quadrado
branco). Não é motivo de recusa, mas vale trocar pela marca do app.

## O que VOCÊ precisa fazer (contas, senhas e pagamento)

### 1. Apple Developer Program (99 USD/ano)

- Inscreva-se em <https://developer.apple.com/programs/enroll/> com o seu
  Apple ID (com autenticação de dois fatores ligada).
- **Pessoa física** é o mais rápido (geralmente aprovado em 1–2 dias). O nome
  que aparece na loja como "vendedor" será o seu nome.
- **MEI** entra como pessoa física (a Apple não aceita MEI como organização sem
  D-U-N-S).
- **Empresa** exige número D-U-N-S (gratuito, mas leva dias/semanas) e um site
  com domínio próprio; o nome da empresa aparece na loja.

### 2. Conta Expo e ligação do projeto

O eas-cli já está instalado no seu PC (`npm install -g eas-cli` se precisar
reinstalar).

```bash
eas login
```

```bash
eas init
```

O `eas init` cria o projeto na sua conta Expo e grava `extra.eas.projectId` (e
`owner`) no `app.json`. **Faça commit dessa mudança.**

### 3. Primeiro build (credenciais da Apple)

```bash
eas build --platform ios --profile production
```

No primeiro build o EAS pergunta se pode entrar na sua conta Apple. Responda
**sim**, digite o Apple ID, a senha e o código de dois fatores. Ele cria
sozinho o certificado de distribuição, o perfil de provisionamento e registra o
bundle ID. O build leva de 15 a 40 minutos na nuvem; o link aparece no terminal.

### 4. Enviar para o App Store Connect

```bash
eas submit --platform ios --latest
```

Na primeira vez ele pede para entrar na conta Apple de novo e cria o app no App
Store Connect (ou pergunta qual usar) e uma chave de API da App Store Connect,
que fica salva no EAS para os próximos envios. Depois de enviado, a Apple
processa o build em 5–30 minutos.

### 5. Testar no iPhone (TestFlight)

1. Instale o app **TestFlight** no iPhone.
2. No App Store Connect → seu app → **TestFlight**, adicione-se como testador
   interno (usuários da própria conta não precisam de revisão).
3. Abra o convite no iPhone e instale. Teste principalmente o microfone (aceite
   a permissão) e a orientação paisagem.

## Checklist do App Store Connect

Em <https://appstoreconnect.apple.com> → **Apps** → CCB Piano:

- [ ] **Capturas de tela do iPhone 6,9"** (1320 × 2868 ou 2868 × 1320 em
      paisagem; o app é paisagem). De 1 a 10 imagens.
- [ ] **Capturas do iPad 13"** (2064 × 2752 ou 2752 × 2064) — obrigatórias
      porque `supportsTablet` está `true`.
      Dica: tire as capturas no iPhone/iPad pelo TestFlight, ou da versão web
      no navegador com a janela no tamanho certo.
- [ ] **Nome** (até 30 caracteres) e **subtítulo** (até 30).
- [ ] **Descrição** (pode reaproveitar: "Aprenda os hinos da CCB no teclado e
      no órgão: partitura, notas caindo e o app ouvindo você tocar.").
- [ ] **Palavras-chave** (até 100 caracteres, separadas por vírgula; ex.:
      `hinos,hinário,órgão,teclado,piano,partitura,aprender,música,CCB`).
- [ ] **URL de suporte** (obrigatória; pode ser o site do app ou uma página de
      contato).
- [ ] **URL da política de privacidade** (obrigatória — o app usa microfone):
      `https://SEU-SITE/privacidade.html`. Antes, troque o e-mail
      `CONTATO@EXEMPLO.COM` em `public/privacidade.html` pelo seu e publique.
- [ ] **Categoria**: Música (secundária opcional: Educação).
- [ ] **Classificação etária**: responder o questionário (tudo "Não"/"Nenhum"
      → 4+).
- [ ] **Privacidade do app** (App Privacy): marque **"Não coletamos dados deste
      app"**. O áudio é processado só no aparelho e não sai dele; as
      preferências ficam só no aparelho. Pela definição da Apple, isso não é
      "coleta".
- [ ] **Preço e disponibilidade**: Gratuito; países (Brasil e outros).
- [ ] **Direitos de conteúdo**: confirme que você tem direito de usar o
      conteúdo (hinos/partituras) mostrado no app.
- [ ] **Informações para a revisão**: contato e uma nota explicando que o app
      usa o microfone para ouvir um piano/órgão real (o revisor pode testar
      com o teclado na tela). Não há login, então não precisa de conta demo.
- [ ] Na versão, escolha o **build** enviado pelo `eas submit` e clique em
      **Enviar para revisão**. A revisão costuma levar 1–3 dias.

### Pontos de atenção na revisão

- **Ícone/splash do template**: ver bloqueio acima.
- **Nome "CCB"**: "CCB" é a sigla de uma instituição (Congregação Cristã no
  Brasil). Se o revisor achar que o app parece oficial, pode pedir prova de
  autorização (diretriz 5.2 — propriedade intelectual). Deixe claro na
  descrição que é um app independente de estudo, sem vínculo oficial, ou tenha
  a autorização em mãos.

## Próximas versões

1. Aumente `version` no `app.json` (ex.: `1.0.1`) quando for publicar uma
   versão nova na loja. O número do build sobe sozinho.
2. `eas build --platform ios --profile production`
3. `eas submit --platform ios --latest`

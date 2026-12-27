# NexaCloudgfnX 2.1.4 — Seletor/login no desktop + Android 720p padrão (Linux + Windows + Android)

Cliente GeForce NOW não oficial (desktop: interface Qt/QML do OpenNOW, tema preto/roxo, pt-BR), otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60. Login e assinatura oficiais da NVIDIA, sem afiliação com a NVIDIA e sem trava artificial nossa — limites são os da sua conta/plano/região.

> **Release conjunta de correções sobre a 2.1.3:** **Linux 2.1.4**, **Windows 2.1.4** e **Android 2.1.4 nativo** na mesma release. No **desktop (Linux + Windows)**, as correções são no **seletor** e no **login**. No **Android**, a resolução padrão do stream passa a ser **720p**. SmartRouter, Advanced Performance Engine (desktop), aba Nexa e Discord Rich Presence continuam da linha 2.1.x. **Sem ganho de FPS ou de ping prometido**: o efeito real de qualquer ajuste depende do aparelho/PC, da rede e da sessão, e só vale medido em hardware real — os ~80–88 ms Brasil→Flórida seguem sendo piso de distância, não promessa de redução. O **teste em aparelho real/HD 3000 real** continua sendo a prova que falta onde indicado em "Provado / o que falta provar".

![Banner desenhado da 2.1.4 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/banner-github-2.1.4.png)

*Banner e prévias são imagens desenhadas e rotuladas, não são screenshots.*

## Correções da 2.1.4

### Desktop (Linux + Windows)

- **Seletor corrigido:** PREENCHER_DETALHE_SELETOR_DESKTOP — descrever, a partir do relatório da correção, qual seletor era, o que falhava na 2.1.3 e o que mudou; não publicar esta linha sem esse detalhe provado.
- **Login corrigido:** PREENCHER_DETALHE_LOGIN_DESKTOP — descrever, a partir do relatório da correção, o que falhava no fluxo de login na 2.1.3 e o que mudou. Login e assinatura continuam os oficiais da NVIDIA; nenhuma credencial é coletada fora do fluxo oficial.
- Fora seletor/login (e o número de versão), PREENCHER_ESCOPO_DESKTOP — confirmar se o restante do desktop é idêntico ao da 2.1.3 ou listar qualquer outra mudança real; não afirmar "só isso" sem o diff da fonte.

### Android

- **720p como resolução padrão:** o stream Android passa a abrir em **720p (1280×720)** por padrão, em vez de seguir direto a resolução automática pelo display. PREENCHER_COMPORTAMENTO_720P — confirmar no relatório: escolha manual continua disponível e preservada? O automático pelo display continua selecionável? FPS/bitrate associados ao padrão e o que acontece com quem já tinha resolução salva na 2.1.3 (migra pro 720p ou mantém a escolha?).
- Isto é mudança de **padrão**, não promessa de desempenho: 720p pede menos do decoder/rede que resoluções maiores, mas **nenhum ganho de FPS, estabilidade ou ping é declarado** sem medição em celular real com sessão de verdade.
- Fora o padrão 720p (e o número de versão), PREENCHER_ESCOPO_ANDROID — confirmar se o restante do Android é idêntico ao da 2.1.3 (ícones adaptive preto/roxo, login NexaCloud pt-BR, aba Nexa, UI leve, decoder, SmartRouter anti-pico e RPC da 2.1.3 continuam) ou listar qualquer outra mudança real.

### Geral / release

- **Fonte Android exata do CI:** `NexaCloud-Android-2.1.4-fonte.tar.gz` (PREENCHER_TAMANHO_FONTE_ANDROID bytes, SHA-256 `PREENCHER_SHA256_FONTE_ANDROID`). Na preparação destas notas o **CI do APK ainda estava pendente** (testes + assemble + apksigner/badging/ABIs); tamanho e hash finais do APK são os que o CI gerar e registrar no `SHA256SUMS.txt`.

## Downloads

- **Linux x86_64 AppImage** — `NexaCloudgfnX-2.1.4-x86_64.AppImage` (PREENCHER_TAMANHO_APPIMAGE bytes):
  ```fish
  chmod +x NexaCloudgfnX-2.1.4-x86_64.AppImage
  ./NexaCloudgfnX-2.1.4-x86_64.AppImage
  ```
- **Windows x64 portátil** — `NexaCloudgfnX-2.1.4-windows-x64-portable.zip` (PREENCHER_TAMANHO_ZIP_WINDOWS bytes): extrair e abrir `bin\NexaCloudgfnX.exe`. Sem assinatura digital (o SmartScreen pode avisar). Feche OpenNOW/NexaCloudgfnX antigo antes (instância única).
- **Android 2.1.4 nativo** — `NexaCloud-Android-2.1.4.apk`: `dev.nexacloud.gfnx`, versionName 2.1.4 / versionCode PREENCHER_VERSION_CODE (confirmar no badging do CI; padrão anterior 2.1.3 = 213), **minSdk 24** (Android 7+); targetSdk e ABIs também são conferidos nesse badging do CI, não afirmados antes dele. Tamanho e SHA-256 reais do APK gerado ficam no `SHA256SUMS.txt` gerado no CI e na seção de build que o workflow anexa a estas notas. Instalar por sideload; não é release da Play Store. **Assinatura debug gerada no CI** — se uma versão futura vier com outra assinatura, o Android pode pedir desinstalar antes de atualizar.
- **Fonte desktop 2.1.4** — `NexaCloudgfnX-2.1.4-fonte.tar.gz` (PREENCHER_TAMANHO_FONTE_DESKTOP bytes; créditos/licenças upstream em `THIRD_PARTY_NOTICES`).
- **Fonte Android 2.1.4** — `NexaCloud-Android-2.1.4-fonte.tar.gz` (PREENCHER_TAMANHO_FONTE_ANDROID bytes, SHA-256 `PREENCHER_SHA256_FONTE_ANDROID`; é a fonte exata que o CI compila, sem keystore; inclui o jar/.so oficiais do Discord Social SDK para compilar sem baixar de fora).
- **Imagens** — `banner-github-2.1.4.png`, `preview-conjunta-2.1.4-desenhada.png`, `preview-android-2.1.4-desenhada.png`: **prévias desenhadas e rotuladas, não são screenshots** de aparelho/PC.
- **Hashes** — `SHA256SUMS.txt` conjunto (8 arquivos, incluindo o APK; confira com `sha256sum -c SHA256SUMS.txt`).

## O que continua da linha 2.1.x

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — referência HD 3000: **1366×768@60 → 1366×768/60**. Escolha manual continua valendo e é preservada (por dimensão); toggle em **Configurações → Stream** volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano. No **Android**, o padrão desta versão é **720p** (ver acima).
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo, touch multitouch em jogos com suporte (ex.: Fortnite/Genshin) e gamepad virtual completo com triggers analógicos como fallback, aba Nexa com SmartRouter + Discord, SmartRouter e perfil de performance pelos codecs reais do aparelho. **Sem anúncios e sem Firebase**; anúncios de sessão/fila da própria NVIDIA (protocolo oficial do GFN) continuam, porque são do serviço.

![Prévia conjunta desenhada da 2.1.4 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-conjunta-2.1.4-desenhada.png)

![Prévia Android desenhada — não é screenshot de aparelho](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-android-2.1.4-desenhada.png)

## Discord Rich Presence (todas as plataformas)

Social SDK oficial autenticado embutido (app NEXACLOUD, OAuth2 PKCE Public Client), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local quando o Discord está aberto. Tokens só no cofre do sistema (keyring/cofre do Windows/AndroidKeyStore). No Android o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app.

## Provado / o que falta provar

Provado na preparação desta release: apenas o pacote de release (workflow clonado da 2.1.3 com guarda de placeholders, imagens desenhadas 2.1.4 geradas e conferidas visualmente, hashes das imagens calculados). PREENCHER_PROVAS_DA_VERSAO — listar aqui, com números reais, o que os relatórios de desktop/Android provaram (testes, diff, validadores, abertura offscreen etc.); o **CI do APK (testes + assemble + apksigner/badging/ABIs) estava pendente** na preparação destas notas — nada de CI verde é afirmado aqui antes de ele rodar.
**Ainda depende de reteste real:** no desktop, o seletor e o login corrigidos em sessão GFN de verdade, VAAPI i965/Niri no CachyOS/HD 3000 e abertura/detecção de monitor/stream/gravação no Windows 11/HD 3000; no **celular real**: abrir em 720p por padrão (e o comportamento de quem já tinha resolução salva), login/fila/stream/touch e a presence do Discord com o Discord fechado. Sem essa medição, nenhum ganho de FPS ou de ping é declarado. Se algo falhar no seu hardware, manda o log que a correção sai a partir dele.

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

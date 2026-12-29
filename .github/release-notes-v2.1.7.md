# NexaCloudgfnX 2.1.7 — Desktop: delay/input/estatísticas corrigidos; Android: só bump (Linux + Windows + Android)

Cliente GeForce NOW não oficial (desktop: interface Qt/QML do OpenNOW, tema preto/roxo, pt-BR), otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60. Login e assinatura oficiais da NVIDIA, sem afiliação com a NVIDIA e sem trava artificial nossa — limites são os da sua conta/plano/região.

> **Release conjunta sobre a 2.1.6:** **Linux 2.1.7**, **Windows 2.1.7** e **Android 2.1.7 nativo** na mesma release. **Desktop:** correções conservadoras do relato de 2026-12-29 no PC — input lag/delay novo, ping fora dos 80–88 ms e estatísticas sumidas. **Android:** só bump de versão (versionCode 217), comportamento idêntico ao da 2.1.6. Login/streamer/seletor/SmartRouter/touch/RPC/gravação intactos. **Sem promessa de ping menor:** o ping é o RTT real da rota e os ~80–88 ms Brasil→Flórida seguem sendo piso de distância; o que saiu foi espera adicionada pelo próprio cliente. O efeito real só vale medido em hardware real — o **reteste na HD 3000/Windows/celular** continua sendo a prova que falta onde indicado em "Provado / o que falta provar".

![Banner desenhado da 2.1.7 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/banner-github-2.1.7.png)

*Banner e prévias são imagens desenhadas e rotuladas, não são screenshots; o painel de estatísticas desenhado mostra só os rótulos, sem valores inventados.*

## O que muda na 2.1.7

### Desktop (Linux + Windows) — causas e correções

Auditoria dos diffs desktop 2.1.4 → 2.1.5 → 2.1.6: o caminho de captura/fila de input **não mudou** nessas versões; o delay novo veio de apresentação/reorder, que atrasa o frame que mostra o resultado do input. A 2.1.6 desktop foi só bump + contadores de recuperação.

- **Linux legacy (HD 3000) — piso de 16 ms removido:** a 2.1.5 forçava buffer mínimo de 16 ms (`legacy_buffer_delay`: unset/0 → 16), com fila FIFO e descarte de velho só após ~49 ms — efeito líquido de +16–33 ms constantes percebidos como input lag. Na 2.1.7: sem piso forçado (unset/0 = 0 ms; valor explícito usuário/SmartRouter preservado, teto 48 ms), descarte de frame velho em buffer + 1 intervalo e catch-up de backlog a 0,8× já com ≥2 atrás. Relógio de playout anti-burst e fila limitada mantidos. Trade-off assumido: sem o piso, jitter de chegada volta a aparecer mais como judder no legacy; quem preferir pode aplicar buffer pelo SmartRouter.
- **NVST/RTP — NACK em paralelo, deadline de 90 ms mantido:** a 2.1.5 subiu o deadline de reorder/NACK para 90 ms (necessário pra retransmissão voltar num RTT de 80–88 ms; reduzir cego mataria a recuperação e geraria IDR), mas no caminho RTP sem FEC só o gap da cabeça era NACKado — um segundo gap atrás só começava seu round trip depois do primeiro limpar, com stalls seriais de até 90 ms por gap. Na 2.1.7 os gaps atrás do principal pedem NACK **em paralelo** (até 8 runs provadas por sucessor bufferizado; ledger deduplica), como o caminho FEC já fazia. Perda real ainda pode segurar até ~90 ms uma vez, não mais serialmente por gap.
- **Input sob backlog — coalescing a partir de 2 ms:** antes 4 ms; agora coalesce a partir de 2 ms de idade ou 16 amostras. Wheel soma e snapshot de gamepad do mesmo pad substitui o pendente, só sob backlog. Teclas/botões nunca fundidos nem reordenados; amostras frescas preservadas 1 a 1.
- **Estatísticas de volta + NACK/IDR:** o pipeline de telemetria estava intacto, mas `telemetryActive` exigia `status === "streaming"` — em estado transitório (ready/paused/reconnecting) com telemetria chegando, todos os valores viravam N/A ("estatísticas sumiram"). Na 2.1.7 os valores reais são exibidos também em **ready/paused/reconnecting** quando há telemetria; estados terminais continuam escondendo. Linha de recuperação **NACK/IDR** (dos `recoveryCounters` da 2.1.6) no overlay expandido.
- **Ping honesto:** é o RTT real ICE/STUN da sessão, não estimado. Se não fica em 80–88 ms, é rota/fila real — cliente não encurta distância. O que o cliente fazia era somar espera própria (buffer/reorder serial) por cima, e é isso que esta versão remove.
- **Intactos:** login, streamer, seletor, SmartRouter/SmartBitrate (probe direto, nunca durante sessão), gravação, Discord RPC e o caminho H.264/legacy da HD 3000, sem exigir Vulkan. Diff de fonte 2.1.6 → 2.1.7: exatamente 7 arquivos.

### Android — só bump

- Um único arquivo, duas linhas: `versionCode = 217` / `versionName = "2.1.7"` no `build.gradle.kts`. Nenhuma correção de input/reorder/codec/estatísticas foi aplicada no Android nesta versão; o comportamento é exatamente o da 2.1.6 publicada (720p padrão, adaptação de codec conservadora com fallback H.264/720p, touch multitouch/gamepad virtual, aba Nexa, login NexaCloud pt-BR, Discord RPC, sem anúncios/Firebase).
- Preservação provada por identidade de hash: mesmos 799 arquivos da fonte 2.1.6, 1 único hash diferente (`build.gradle.kts`), e nele só as linhas de versão.

### Geral / release

- **Fonte Android exata do CI:** `NexaCloud-Android-2.1.7-fonte.tar.gz` (33402314 bytes, SHA-256 `6423b35804019d0a54cbcf29a63734542b51589e04f57ea891fa3edced5e1565`). Na integração destas notas o **CI do APK ainda estava pendente** (testes + assemble + apksigner/badging/ABIs); tamanho e hash finais do APK são os que o CI gerar e registrar no `SHA256SUMS.txt`.
- Releases anteriores intactas: a 2.1.7 entra ao lado, sem apagar nem sobrescrever assets antigos — se o reteste quebrar, o fallback conhecido continua baixável.

## Downloads

- **Linux x86_64 AppImage** — `NexaCloudgfnX-2.1.7-x86_64.AppImage` (99748344 bytes):
  ```fish
  chmod +x NexaCloudgfnX-2.1.7-x86_64.AppImage
  ./NexaCloudgfnX-2.1.7-x86_64.AppImage
  ```
- **Windows x64 portátil** — `NexaCloudgfnX-2.1.7-windows-x64-portable.zip` (74810409 bytes): extrair e abrir `bin\NexaCloudgfnX.exe`. Sem assinatura digital (o SmartScreen pode avisar). Feche OpenNOW/NexaCloudgfnX antigo antes (instância única).
- **Android 2.1.7 nativo** — `NexaCloud-Android-2.1.7.apk`: `dev.nexacloud.gfnx`, versionName 2.1.7 / versionCode 217, **minSdk 24** (Android 7+); targetSdk e ABIs também são conferidos nesse badging do CI, não afirmados antes dele. Tamanho e SHA-256 reais do APK gerado ficam no `SHA256SUMS.txt` gerado no CI e na seção de build que o workflow anexa a estas notas. Instalar por sideload; não é release da Play Store. **Assinatura debug gerada no CI** — se uma versão futura vier com outra assinatura, o Android pode pedir desinstalar antes de atualizar.
- **Fonte desktop 2.1.7** — `NexaCloudgfnX-2.1.7-fonte.tar.gz` (39354016 bytes; créditos/licenças upstream em `THIRD_PARTY_NOTICES`).
- **Fonte Android 2.1.7** — `NexaCloud-Android-2.1.7-fonte.tar.gz` (33402314 bytes, SHA-256 `6423b35804019d0a54cbcf29a63734542b51589e04f57ea891fa3edced5e1565`; é a fonte exata que o CI compila, sem keystore; inclui o jar/.so oficiais do Discord Social SDK para compilar sem baixar de fora).
- **Imagens** — `banner-github-2.1.7.png`, `preview-conjunta-2.1.7-desenhada.png`, `preview-android-2.1.7-desenhada.png`: **prévias desenhadas e rotuladas, não são screenshots** de aparelho/PC.
- **Hashes** — `SHA256SUMS.txt` conjunto (8 arquivos, incluindo o APK; confira com `sha256sum -c SHA256SUMS.txt`).

## O que continua da linha 2.1.x

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — referência HD 3000: **1366×768@60 → 1366×768/60**. Escolha manual continua valendo e é preservada (por dimensão); toggle em **Configurações → Stream** volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano. No **Android**, o padrão continua **720p**.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo, touch multitouch em jogos com suporte (ex.: Fortnite/Genshin) e gamepad virtual completo com triggers analógicos como fallback, aba Nexa com SmartRouter + Discord, SmartRouter e perfil de performance pelos codecs reais do aparelho.

![Prévia conjunta desenhada da 2.1.7 com painel de estatísticas desenhado — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-conjunta-2.1.7-desenhada.png)

![Prévia Android desenhada — não é screenshot de aparelho](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-android-2.1.7-desenhada.png)

## Discord Rich Presence (todas as plataformas)

Social SDK oficial autenticado embutido (app NEXACLOUD, OAuth2 PKCE Public Client), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local quando o Discord está aberto. Tokens só no cofre do sistema (keyring/cofre do Windows/AndroidKeyStore). No Android o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app.

## Provado / o que falta provar

Provado na integração: auditoria de diffs desktop 2.1.4→2.1.5→2.1.6 (input intacto; causas em legacy/NACK serial/stats); correções desktop em exatamente 7 arquivos de fonte; testes focados na VM (platform legacy/input 10/10, transport reorder 6/6 incluindo NACK em paralelo, ctest stats/network/recovery 14/14); builds Linux e Windows completos com versão 2.1.7 conferida nos binários; Android bump-only provado por hash (799 arquivos, 1 diferente); imagens 2.1.7 desenhadas e rotuladas, hashes reais no workflow. AppImage 99748344 bytes (SHA-256 `83b95db756149c0e9a535fd15d6c4dabfa65e7c7dc6314e05fe69c981e1c80d8`), zip Windows 74810409 bytes (`6bccb7448000c71f82001cb0e4049ea39777ac57bd968db4075597f2cdcefb36`), fonte desktop 39354016 bytes (`c1a26532e311a6e22072736aad728b7dbf3d2929e1e20fbd2dd2ec0d87ceef27`), fonte Android 33402314 bytes (SHA-256 `6423b35804019d0a54cbcf29a63734542b51589e04f57ea891fa3edced5e1565`), `versionCode=217`/`versionName=2.1.7`. O **CI do APK (testes + assemble + apksigner/badging/ABIs) estava pendente** na integração destas notas — nada de CI verde é afirmado aqui antes de ele rodar.
**Ainda depende de reteste real:** delay/input e estatísticas em sessão GFN de verdade na HD 3000/Niri no CachyOS (judder sem o piso de 16 ms incluso), abertura/monitor/stream/gravação no Windows 11/HD 3000 e, no **celular real**: bump 2.1.7, 720p padrão, login/fila/stream/touch e a presence do Discord com o Discord fechado. Sem essa medição, nenhum ganho de delay ou de ping é declarado. Se algo falhar no seu hardware, manda o log que a correção sai a partir dele.

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

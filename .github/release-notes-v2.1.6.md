# NexaCloudgfnX 2.1.6 — Codecs conservadores no Android (fallback H.264/720p) + telemetria NACK/IDR no desktop (Linux + Windows + Android)

Cliente GeForce NOW não oficial (desktop: interface Qt/QML do OpenNOW, tema preto/roxo, pt-BR), otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60. Login e assinatura oficiais da NVIDIA, sem afiliação com a NVIDIA e sem trava artificial nossa — limites são os da sua conta/plano/região.

> **Release conjunta só de codecs sobre a 2.1.5:** **Linux 2.1.6**, **Windows 2.1.6** e **Android 2.1.6 nativo** na mesma release. **Android:** adaptação de codec/rede **conservadora** com fallback **H.264/720p**. **Desktop:** só bump de versão + telemetria de recuperação **NACK/IDR** — nenhum codec/bitrate/resolução novo e nada no caminho de conectar/streamar mudou. **Sem tema de cor novo** — preto/roxo da linha 2.1.x mantido — e sem mexer em login, streamer, SmartRouter, touch ou Discord RPC; jitter/frame pacing da 2.1.5, seletor/login corrigidos e Android 720p padrão continuam valendo. **Sem ganho de FPS ou de ping prometido**: os ~80–88 ms Brasil→Flórida seguem sendo piso de distância, e o efeito real só vale medido em hardware real — o **teste em aparelho real/HD 3000 real** continua sendo a prova que falta onde indicado em "Provado / o que falta provar".

![Banner desenhado da 2.1.6 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/banner-github-2.1.6.png)

*Banner e prévias são imagens desenhadas e rotuladas, não são screenshots.*

## O que muda na 2.1.6 (só codecs)

### Desktop (Linux + Windows)

- **Só bump + telemetria NACK/IDR:** a 2.1.6 desktop é o bump 2.1.5 → 2.1.6 mais contadores cumulativos de recuperação no transporte NVST, incrementados só em envio admitido (NACK e PLI/IDR), expostos como `recoveryCounters` no payload de telemetria (`nackReportsSent`, `nackPacketsRequested`, `nackOverflows`, `keyframeRequestsSent`, `rfiSent`, `rfiDroppedFrames`, `idrBackstops`; null quando o transporte não publica — nunca inventado). Nenhuma decisão de recuperação lê esses contadores.
- **Por que nada mais:** a avaliação contra o estudo de codecs concluiu que o desktop já cobria o resto (bitrate inicial negociado com o servidor/SmartBitrate medido, degradação dinâmica opt-in do servidor, L4S, telemetria de decode) ou que mudar sem medição A/B em sessão real era risco alto — então não mudou. Sem ganho de codec/bitrate prometido.
- **HD 3000 sem regressão:** o caminho continua H.264 — VAAPI i965 quando disponível, software/legacy quando não — com o playout clock anti-jitter da 2.1.5 preservado. Codec novo não é forçado em hardware que não decodifica bem.
- Fora o bump e a telemetria, o restante do desktop continua o da 2.1.5 (jitter/frame pacing, seletor/login corrigidos, resolução automática pelo monitor, Performance Engine, gravação instantânea, Discord RPC).

### Android

- **Adaptação conservadora, medida — não chute:** o teto de bitrate inicial é limitado a ~70% do throughput de download **medido** no teste de rede já existente (medição fresca, mesma rede; sem medição utilizável, o perfil configurado fica intacto). Nenhum probe roda durante a sessão e nenhum atraso/dado extra é adicionado ao lançamento.
- **Degradação com histerese:** jitter/perda sustentados primeiro baixam o teto de bitrate, depois armam a resolução dinâmica do servidor (`dynamicStreamingMode`/DRC, resolução degrada antes do FPS) e por fim o piso de bitrate; a recuperação sobe um nível por vez após sequência limpa mais longa, pra um spike isolado não ficar alternando o perfil. Resolução dinâmica **não** vira padrão: só é armada sob degradação sustentada ou quando a medição pré-sessão já prova que o teto configurado não cabe na rede.
- **Fallback de codec até H.264/720p:** AV1/HEVC só com decoder de hardware verificado. Se um decoder AV1/HEVC comprovadamente não acompanha (tempo de decode acima do orçamento de frame, FPS decodificado atrasado, rede limpa) por uma sequência sustentada, o codec é rebaixado **pras próximas sessões** (com TTL): AV1 → HEVC verificado → **H.264**, que nunca é rebaixado por ser o piso de decode mais barato; o piso seguro é **H.264 no tier 720p**. Codec **nunca** troca no meio da sessão.
- **Aparelho fraco continua protegido:** sem decoder de hardware confiável, H.264 low-latency segue primeiro; FEATURE_LowLatency/KEY_LOW_LATENCY e o tuning de operating-rate do MediaCodec continuam aplicados quando suportados. Nada de codec "melhor no papel" travando celular fraco.
- **Preservado da 2.1.5:** 720p (1280×720@60) como padrão de perfil novo/reset sem rebaixar quem já tinha perfil salvo, reorder/NACK pelo RTT real, touch multitouch/gamepad virtual, aba Nexa, ícones preto/roxo, login NexaCloud pt-BR e Discord RPC. Sem anúncios/Firebase; anúncios de sessão/fila da própria NVIDIA (protocolo oficial do GFN) continuam, porque são do serviço.
- Isto é ajuste **conservador** de adaptação/codec, não promessa de desempenho: **nenhum ganho de FPS, estabilidade ou ping é declarado** sem medição em celular real com sessão de verdade.

### Geral / release

- **Fonte Android exata do CI:** `NexaCloud-Android-2.1.6-fonte.tar.gz` (33402513 bytes, SHA-256 `4b229f9a2e5c323d52052f2a07310ff03340b40db598c94735d8c5f42ebe4dd6`). Na integração destas notas o **CI do APK ainda estava pendente** (testes + assemble + apksigner/badging/ABIs); tamanho e hash finais do APK são os que o CI gerar e registrar no `SHA256SUMS.txt`.
- Releases anteriores intactas: a 2.1.6 entra ao lado, sem apagar nem sobrescrever assets antigos — se o reteste quebrar, o fallback conhecido continua baixável.

## Downloads

- **Linux x86_64 AppImage** — `NexaCloudgfnX-2.1.6-x86_64.AppImage` (99473912 bytes):
  ```fish
  chmod +x NexaCloudgfnX-2.1.6-x86_64.AppImage
  ./NexaCloudgfnX-2.1.6-x86_64.AppImage
  ```
- **Windows x64 portátil** — `NexaCloudgfnX-2.1.6-windows-x64-portable.zip` (74808634 bytes): extrair e abrir `bin\NexaCloudgfnX.exe`. Sem assinatura digital (o SmartScreen pode avisar). Feche OpenNOW/NexaCloudgfnX antigo antes (instância única).
- **Android 2.1.6 nativo** — `NexaCloud-Android-2.1.6.apk`: `dev.nexacloud.gfnx`, versionName 2.1.6 / versionCode 216, **minSdk 24** (Android 7+); targetSdk e ABIs também são conferidos nesse badging do CI, não afirmados antes dele. Tamanho e SHA-256 reais do APK gerado ficam no `SHA256SUMS.txt` gerado no CI e na seção de build que o workflow anexa a estas notas. Instalar por sideload; não é release da Play Store. **Assinatura debug gerada no CI** — se uma versão futura vier com outra assinatura, o Android pode pedir desinstalar antes de atualizar.
- **Fonte desktop 2.1.6** — `NexaCloudgfnX-2.1.6-fonte.tar.gz` (39352791 bytes; créditos/licenças upstream em `THIRD_PARTY_NOTICES`).
- **Fonte Android 2.1.6** — `NexaCloud-Android-2.1.6-fonte.tar.gz` (33402513 bytes, SHA-256 `4b229f9a2e5c323d52052f2a07310ff03340b40db598c94735d8c5f42ebe4dd6`; é a fonte exata que o CI compila, sem keystore; inclui o jar/.so oficiais do Discord Social SDK para compilar sem baixar de fora).
- **Imagens** — `banner-github-2.1.6.png`, `preview-conjunta-2.1.6-desenhada.png`, `preview-android-2.1.6-desenhada.png`: **prévias desenhadas e rotuladas, não são screenshots** de aparelho/PC.
- **Hashes** — `SHA256SUMS.txt` conjunto (8 arquivos, incluindo o APK; confira com `sha256sum -c SHA256SUMS.txt`).

## O que continua da linha 2.1.x

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — referência HD 3000: **1366×768@60 → 1366×768/60**. Escolha manual continua valendo e é preservada (por dimensão); toggle em **Configurações → Stream** volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano. No **Android**, o padrão continua **720p**.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo, touch multitouch em jogos com suporte (ex.: Fortnite/Genshin) e gamepad virtual completo com triggers analógicos como fallback, aba Nexa com SmartRouter + Discord, SmartRouter e perfil de performance pelos codecs reais do aparelho.

![Prévia conjunta desenhada da 2.1.6 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-conjunta-2.1.6-desenhada.png)

![Prévia Android desenhada — não é screenshot de aparelho](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-android-2.1.6-desenhada.png)

## Discord Rich Presence (todas as plataformas)

Social SDK oficial autenticado embutido (app NEXACLOUD, OAuth2 PKCE Public Client), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local quando o Discord está aberto. Tokens só no cofre do sistema (keyring/cofre do Windows/AndroidKeyStore). No Android o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app.

## Provado / o que falta provar

Provado na integração: estudo de codecs GFN oficial (documentado) × Nexa 2.1.5; adaptação Android conservadora com fallback H.264/720p e desktop só bump + telemetria NACK/IDR (build/testes na VM, sem sessão GFN real); fonte Android empacotada da árvore final com `versionCode 216`/`versionName 2.1.6` conferidos dentro do tar; imagens 2.1.6 regeneradas com os bullets conservadores finais, rotuladas como desenhadas, hashes reais no workflow; 7 assets subidos e URLs/hashes reais no workflow. AppImage 99473912 bytes (SHA-256 `925f69e79bdc5e3758dc0f087cd6cc0563b50a94125dc1fc279d78c4fde369bc`), zip Windows 74808634 bytes (`b0e58aa77a282ba092f6b84f29a81bc74a888e4b88c5851f71c0897c12ac7a78`), fonte desktop 39352791 bytes (`7da753eec2adc67f75ed6f04b9a2cfefe9d69f13e865b8ce6080068743046f0a`), fonte Android 33402513 bytes (SHA-256 `4b229f9a2e5c323d52052f2a07310ff03340b40db598c94735d8c5f42ebe4dd6`), `versionCode=216`/`versionName=2.1.6`. O **CI do APK (testes + assemble + apksigner/badging/ABIs) estava pendente** na integração destas notas — nada de CI verde é afirmado aqui antes de ele rodar.
**Ainda depende de reteste real:** codec/decode em sessão GFN de verdade (H.264×HEVC×AV1 no mesmo aparelho/PC, tempo de decode e fallback), VAAPI i965/Niri no CachyOS/HD 3000, abertura/detecção de monitor/stream/gravação no Windows 11/HD 3000 e, no **celular real**: 720p padrão, login/fila/stream/touch e a presence do Discord com o Discord fechado. Sem essa medição, nenhum ganho de FPS ou de ping é declarado. Se algo falhar no seu hardware, manda o log que a correção sai a partir dele.

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

![Banner desenhado do NexaCloudgfnX 2.1.6 — não é screenshot](imagens/banner-github-2.1.6.png)

# NexaCloudgfnX

Cliente **GeForce NOW** não oficial para **Linux, Windows e Android**, tema preto/roxo e pt-BR, otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60.

Login e assinatura são os oficiais da NVIDIA; sem afiliação com a NVIDIA e sem trava artificial nossa — os limites são os da sua conta/plano/região.

## Versão atual: 2.1.6 — só codecs

> **Estado honesto:** release conjunta **só de codecs, conservadora** sobre a 2.1.5. **Android:** adaptação de codec/rede conservadora com fallback **H.264/720p** (AV1/HEVC só com decoder de hardware verificado; se o decode não acompanha, o codec é rebaixado pras próximas sessões até o piso H.264 — nunca troca de codec no meio da sessão). **Desktop:** só bump de versão + telemetria de recuperação **NACK/IDR** (`recoveryCounters`); nenhum codec, bitrate, resolução ou caminho de conectar/streamar mudou. **Sem tema de cor novo** (preto/roxo da linha 2.1.x mantido) e sem mexer em login, streamer, SmartRouter, touch ou Discord RPC; as correções de jitter da 2.1.5 continuam valendo. Nenhum ganho de FPS ou de ping é prometido: codec mais eficiente não encurta a distância Brasil→Flórida (~80–88 ms de piso), e o efeito real só vale medido em hardware real (HD 3000/celular), reteste que continua sendo a prova que falta. Detalhes e limites nas notas da release v2.1.6.

![Prévia conjunta desenhada da 2.1.6 — não é screenshot](imagens/preview-conjunta-2.1.6-desenhada.png)

*Prévia desenhada e rotulada, não é screenshot. O mesmo vale para o banner acima e para a prévia Android abaixo.*

### Downloads (release v2.1.6)

| Plataforma | Arquivo | Como usar |
|---|---|---|
| Linux x86_64 | `NexaCloudgfnX-2.1.6-x86_64.AppImage` (99473912 bytes) | `chmod +x` e executar (comando abaixo) |
| Windows x64 | `NexaCloudgfnX-2.1.6-windows-x64-portable.zip` (74808634 bytes) | extrair e abrir `bin\NexaCloudgfnX.exe` (sem assinatura digital; o SmartScreen pode avisar) |
| Android | `NexaCloud-Android-2.1.6.apk` (minSdk 24, versionCode 216, assinatura debug do CI) | sideload; não é release da Play Store |
| Fonte desktop | `NexaCloudgfnX-2.1.6-fonte.tar.gz` (39352791 bytes) | créditos/licenças em `THIRD_PARTY_NOTICES` |
| Fonte Android | `NexaCloud-Android-2.1.6-fonte.tar.gz` (33402442 bytes, SHA-256 `8b1121b2da2bf6ddef03c3e3ccb6e037930351739b091cfc58ec17b411dbceab`) | fonte exata compilada no CI, sem keystore; inclui jar/.so oficiais do Discord Social SDK |
| Hashes | `SHA256SUMS.txt` | `sha256sum -c SHA256SUMS.txt` |

```fish
chmod +x NexaCloudgfnX-2.1.6-x86_64.AppImage
./NexaCloudgfnX-2.1.6-x86_64.AppImage
```

Feche OpenNOW/NexaCloudgfnX antigo antes de abrir (instância única).

## O que muda na 2.1.6 (só codecs)

- **Android — adaptação conservadora:** teto de bitrate inicial limitado a ~70% do throughput de download **medido** no teste de rede existente (sem medição fresca, o perfil configurado fica intacto; nenhum probe roda durante a sessão).
- **Android — degradação com histerese:** jitter/perda sustentados primeiro baixam o teto de bitrate, depois armam a resolução dinâmica do servidor (resolução degrada antes do FPS) e por fim o piso de bitrate; a recuperação sobe um nível por vez após sequência limpa mais longa. Resolução dinâmica **não** é padrão — só é armada sob degradação sustentada ou quando a medição pré-sessão prova que o teto não cabe na rede.
- **Android — fallback de codec H.264/720p:** AV1/HEVC só com decoder de hardware verificado; se o tempo de decode estoura o orçamento de frame de forma sustentada (com rede limpa), o codec é rebaixado pras próximas sessões (AV1 → HEVC verificado → **H.264**, que nunca é rebaixado), com piso **H.264/720p**. Codec nunca troca no meio da sessão e 720p continua o padrão de perfil novo/reset, sem rebaixar perfil salvo.
- **Desktop — só bump + telemetria NACK/IDR:** contadores cumulativos de recuperação no transporte NVST (`nackReportsSent`, `nackPacketsRequested`, `nackOverflows`, `keyframeRequestsSent`, `rfiSent`, `rfiDroppedFrames`, `idrBackstops`) expostos como `recoveryCounters` na telemetria (null quando o transporte não publica — nunca inventado). Nenhuma decisão de recuperação lê esses contadores; login/streamer, reorder/NACK de 90 ms, pacing, presenter legacy HD 3000, SmartRouter/SmartBitrate, gravação e RPC intactos. Na HD 3000 o caminho continua H.264, sem exigir Vulkan.
- **Sem promessa de ping menor:** codec/adaptação melhores rendem imagem por bit e decode mais leve onde o hardware ajuda; o piso de distância (~80–88 ms Brasil→Flórida) e spike de rede continuam existindo.

## O que tem

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — ex.: 1366×768@60 → 1366×768/60. Escolha manual continua valendo e é preservada (por dimensão); toggle em Configurações → Stream volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano. No Android, o padrão é 720p.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa. Os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.
- **Discord Rich Presence** via Social SDK oficial autenticado (app NEXACLOUD, OAuth2 PKCE), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local. Tokens só no cofre do sistema.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo em 720p por padrão, touch multitouch em jogos com suporte, gamepad virtual completo com triggers analógicos, aba Nexa com SmartRouter + Discord e perfil de performance pelos codecs reais do aparelho.

![Prévia Android desenhada — não é screenshot de aparelho](imagens/preview-android-2.1.6-desenhada.png)

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

## Estado e limitações

- Assets 2.1.6 integrados (AppImage/zip/fontes/imagens com tamanhos e hashes reais acima; fonte Android com `versionCode 216`/`versionName 2.1.6` conferidos dentro do tar); CI do APK e reteste no hardware real pendentes — codec/decode em sessão GFN de verdade, HD 3000/Niri no CachyOS, Windows 11 real e celular (720p padrão, login/fila/stream/touch e presence). Sem ganho de FPS/ping declarado sem essa medição; se algo falhar no seu, manda o log.
- Algumas parcelas do Latency Analyzer aparecem como indisponíveis até o streamer medi-las.
- No Android, o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app. O APK é assinado com chave debug gerada no CI — troca de assinatura numa versão futura pode exigir desinstalar antes de atualizar.

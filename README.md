![Banner desenhado do NexaCloudgfnX 2.1.7 — não é screenshot](imagens/banner-github-2.1.7.png)

# NexaCloudgfnX

Cliente **GeForce NOW** não oficial para **Linux, Windows e Android**, tema preto/roxo e pt-BR, otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60.

Login e assinatura são os oficiais da NVIDIA; sem afiliação com a NVIDIA e sem trava artificial nossa — os limites são os da sua conta/plano/região.

## Versão atual: 2.1.7 — desktop delay/input/estatísticas; Android só bump

> **Estado honesto:** **Desktop (Linux+Windows):** correções conservadoras do relato de 2026-12-29 no PC (input lag novo, ping fora de 80–88 ms, estatísticas sumidas). Causas achadas na auditoria 2.1.4→2.1.5→2.1.6: piso forçado de 16 ms no legacy Linux, NACK serial por gap no RTP e stats escondidas fora de `streaming`. Correções: sem piso forçado, NACK em paralelo (deadline de 90 ms mantido), coalescing de input sob backlog a partir de 2 ms e estatísticas reais também em ready/paused/reconnecting, com linha de recuperação NACK/IDR no overlay expandido. **Android:** só bump 2.1.7 (versionCode 217), comportamento idêntico ao da 2.1.6 — codecs/adaptação com fallback H.264/720p intactos. Login/streamer/seletor/SmartRouter/touch/RPC/gravação intactos. **Sem promessa de ping menor:** ping é o RTT real da rota (piso ~80–88 ms Brasil→Flórida); o que saiu foi espera nossa. Ganho só vale medido no hardware real (HD 3000/Windows/celular), reteste pendente. Detalhes nas notas da release v2.1.7.

![Prévia conjunta desenhada da 2.1.7 com painel de estatísticas desenhado — não é screenshot](imagens/preview-conjunta-2.1.7-desenhada.png)

*Prévia desenhada e rotulada, não é screenshot; o painel de estatísticas desenhado mostra só os rótulos, sem valores inventados. O mesmo vale para o banner acima e para a prévia Android abaixo.*

### Downloads (release v2.1.7)

| Plataforma | Arquivo | Como usar |
|---|---|---|
| Linux x86_64 | `NexaCloudgfnX-2.1.7-x86_64.AppImage` (99748344 bytes) | `chmod +x` e executar (comando abaixo) |
| Windows x64 | `NexaCloudgfnX-2.1.7-windows-x64-portable.zip` (74810409 bytes) | extrair e abrir `bin\NexaCloudgfnX.exe` (sem assinatura digital; o SmartScreen pode avisar) |
| Android | `NexaCloud-Android-2.1.7.apk` (minSdk 24, versionCode 217, assinatura debug do CI) | sideload; não é release da Play Store |
| Fonte desktop | `NexaCloudgfnX-2.1.7-fonte.tar.gz` (39354016 bytes) | créditos/licenças em `THIRD_PARTY_NOTICES` |
| Fonte Android | `NexaCloud-Android-2.1.7-fonte.tar.gz` (33402314 bytes, SHA-256 `6423b35804019d0a54cbcf29a63734542b51589e04f57ea891fa3edced5e1565`) | fonte exata compilada no CI, sem keystore; inclui jar/.so oficiais do Discord Social SDK |
| Hashes | `SHA256SUMS.txt` | `sha256sum -c SHA256SUMS.txt` |

```fish
chmod +x NexaCloudgfnX-2.1.7-x86_64.AppImage
./NexaCloudgfnX-2.1.7-x86_64.AppImage
```

Feche OpenNOW/NexaCloudgfnX antigo antes de abrir (instância única).

## O que muda na 2.1.7

- **Linux legacy (HD 3000) sem piso forçado:** o piso de buffer de 16 ms da 2.1.5 (unset/0 → 16) foi removido; unset/0 = 0 ms, valor explícito do usuário/SmartRouter continua valendo (teto 48 ms). Descarte de frame velho em buffer + 1 intervalo e catch-up de backlog a 0,8× já com ≥2 atrás. Relógio de playout anti-burst e fila limitada mantidos. Trade-off: sem o piso, jitter de chegada pode aparecer mais como judder; quem preferir aplica buffer pelo SmartRouter.
- **NVST/RTP — NACK em paralelo:** gaps atrás do principal pedem NACK em paralelo (até 8 runs provadas por sucessor bufferizado; ledger deduplica), em vez de stalls seriais de até 90 ms por gap. Deadline de reorder/NACK de **90 ms mantido** — necessário pra retransmissão voltar num RTT de 80–88 ms sem gerar IDR.
- **Input sob backlog:** coalescing a partir de **2 ms** de idade ou 16 amostras (antes 4 ms); wheel soma e snapshot de gamepad do mesmo pad substitui o pendente, só sob backlog. Teclas/botões nunca fundidos nem reordenados; amostras frescas preservadas 1 a 1. O caminho de captura de input não tinha mudado na 2.1.5/2.1.6 — o delay percebido vinha da apresentação/reorder.
- **Estatísticas de volta:** valores reais (ping/jitter/FPS/decode) exibidos também em **ready/paused/reconnecting** quando há telemetria — antes só em `streaming`, e nos estados transitórios tudo virava N/A. Estados terminais continuam escondendo. Linha de recuperação **NACK/IDR** (contadores da 2.1.6) no overlay expandido. Ping continua sendo o RTT real ICE/STUN, nunca estimado.
- **Android só bump:** versionCode 216→217 / versionName 2.1.7, um único arquivo; comportamento, codecs, 720p, touch, aba Nexa e RPC idênticos aos da 2.1.6.
- **Intactos:** login, streamer, seletor, SmartRouter/SmartBitrate, gravação, Discord RPC e o caminho H.264/legacy da HD 3000 (sem exigir Vulkan).

## O que tem

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — ex.: 1366×768@60 → 1366×768/60. Escolha manual continua valendo e é preservada (por dimensão); toggle em Configurações → Stream volta ao automático. Limites do plano GFN e do codec continuam mandando por cima. No Android, o padrão é 720p.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan), SmartFrame descarta frame velho, SmartInput coalesce só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa. Os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.
- **Discord Rich Presence** via Social SDK oficial autenticado (app NEXACLOUD, OAuth2 PKCE), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local. Tokens só no cofre do sistema.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo em 720p por padrão, touch multitouch em jogos com suporte, gamepad virtual completo com triggers analógicos, aba Nexa com SmartRouter + Discord e perfil de performance pelos codecs reais do aparelho.

![Prévia Android desenhada — não é screenshot de aparelho](imagens/preview-android-2.1.7-desenhada.png)

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

## Estado e limitações

- Assets 2.1.7 integrados (AppImage/zip/fontes/imagens com tamanhos e hashes reais acima; fonte Android com `versionCode 217`/`versionName 2.1.7` conferidos); CI do APK e reteste no hardware real pendentes — delay/input/estatísticas em sessão GFN de verdade na HD 3000/Niri (CachyOS), Windows 11 real e celular (bump). Sem ganho de delay/ping declarado sem essa medição; se algo falhar no seu, manda o log.
- Perda real ainda pode segurar até ~90 ms uma vez (não mais serialmente por gap) em troca de recuperar sem IDR.
- Algumas parcelas do Latency Analyzer aparecem como indisponíveis até o streamer medi-las.
- No Android, o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app. O APK é assinado com chave debug gerada no CI — troca de assinatura numa versão futura pode exigir desinstalar antes de atualizar.

![Banner desenhado do NexaCloudgfnX 2.1.3 — não é screenshot](imagens/banner-github-2.1.3.png)

# NexaCloudgfnX

Cliente **GeForce NOW** não oficial para **Linux, Windows e Android**, tema preto/roxo e pt-BR, otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60.

Login e assinatura são os oficiais da NVIDIA; sem afiliação com a NVIDIA e sem trava artificial nossa — os limites são os da sua conta/plano/região.

## Versão atual: 2.1.3 — correções

> **Estado honesto:** release conjunta de correções sobre a linha 2.1.2. As correções são do Android (ícones adaptive preto/roxo, login NexaCloud em pt-BR, aba Nexa com SmartRouter + Discord, UI com shimmer/scrims/estado lembrado, FPS do decoder com operating-rate/pacing/reorder NVST de 90 ms, SmartRouter anti-pico rotulado sem VPN e RPC com cold-start/pump/refresh/clear); o desktop é bump-only, mesmo código da 2.1.2. Provado na VM: diff de fonte desktop de 2 arquivos de versão, hashes dos pacotes conferindo, validador Windows 41 OK e AppDir Linux abrindo offscreen. O CI do APK e o teste em celular real/HD 3000 real estavam pendentes na preparação desta versão — nenhum ganho de FPS ou de ping é prometido sem essa medição.

![Prévia conjunta desenhada da 2.1.3 — não é screenshot](imagens/preview-conjunta-2.1.3-desenhada.png)

*Prévia desenhada e rotulada, não é screenshot. O mesmo vale para o banner acima e para a prévia Android abaixo.*

### Downloads (release v2.1.3)

| Plataforma | Arquivo | Como usar |
|---|---|---|
| Linux x86_64 | `NexaCloudgfnX-2.1.3-x86_64.AppImage` (99.232.248 bytes, ~94,6 MiB) | `chmod +x` e executar (comando abaixo) |
| Windows x64 | `NexaCloudgfnX-2.1.3-windows-x64-portable.zip` (74.794.837 bytes, ~71,3 MiB) | extrair e abrir `bin\NexaCloudgfnX.exe` (sem assinatura digital; o SmartScreen pode avisar) |
| Android | `NexaCloud-Android-2.1.3.apk` (minSdk 24, assinatura debug do CI) | sideload; não é release da Play Store |
| Fonte desktop | `NexaCloudgfnX-2.1.3-fonte.tar.gz` (39.333.206 bytes, ~37,5 MiB) | créditos/licenças em `THIRD_PARTY_NOTICES` |
| Fonte Android | `NexaCloud-Android-2.1.3-fonte.tar.gz` (33.380.620 bytes, ~31,8 MiB, SHA-256 `27dd9407…d8989`) | fonte exata compilada no CI, sem keystore; inclui jar/.so oficiais do Discord Social SDK |
| Hashes | `SHA256SUMS.txt` | `sha256sum -c SHA256SUMS.txt` |

```fish
chmod +x NexaCloudgfnX-2.1.3-x86_64.AppImage
./NexaCloudgfnX-2.1.3-x86_64.AppImage
```

Feche OpenNOW/NexaCloudgfnX antigo antes de abrir (instância única).

## Correções da 2.1.3

- **Desktop (Linux + Windows): bump-only** — mesmo código da 2.1.2, só o número de versão (diff de fonte: 2 arquivos). Nenhuma correção nova de desktop.
- **Android — ícones adaptive preto/roxo** no tema do NexaCloud.
- **Android — login NexaCloud em pt-BR.**
- **Android — aba Nexa** reunindo SmartRouter + Discord.
- **Android — UI mais leve:** shimmer de carregamento, scrims e estado lembrado com `remember`.
- **Android — FPS do decoder:** operating-rate, pacing de apresentação e reorder NVST de 90 ms. Sem ganho de FPS prometido; prova em celular real pendente.
- **Android — SmartRouter anti-pico:** faixa de 80–150 ms separando mediana de picos, números rotulados, sem VPN/proxy e sem promessa de baixar ping.
- **Android — Discord RPC:** cold-start, pump de callbacks, refresh e clear corrigidos; confirmação em celular real pendente.

## O que tem

- **Resolução/FPS automáticos pelo monitor/display**: sem configurar nada, o stream segue a tela onde a janela está — ex.: 1366×768@60 → 1366×768/60. Escolha manual continua valendo e é preservada (por dimensão); toggle em Configurações → Stream volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa. Os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.
- **Discord Rich Presence** via Social SDK oficial autenticado (app NEXACLOUD, OAuth2 PKCE), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local. Tokens só no cofre do sistema.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo, resolução automática pelo aparelho, touch multitouch em jogos com suporte, gamepad virtual completo com triggers analógicos, SmartRouter e perfil de performance pelos codecs reais do aparelho.

![Prévia Android desenhada — não é screenshot de aparelho](imagens/preview-android-2.1.3-desenhada.png)

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

## Estado e limitações

- Provado na VM: desktop bump-only (diff de 2 arquivos de versão, `sha256sum -c` OK nos 3 pacotes, validador Windows 41 OK, AppDir Linux abrindo offscreen) e fonte Android empacotada/hasheada (SHA-256 `27dd9407…d8989`). Pendente na preparação da 2.1.3: CI do APK (testes/assemble/apksigner/badging/ABIs) e reteste no hardware real — sessão GFN de verdade, HD 3000/Niri no CachyOS, Windows 11 real e celular (login/fila/stream/touch, FPS do decoder, anti-pico e presence). Sem ganho de FPS/ping declarado sem essa medição; se algo falhar no seu, manda o log.
- Algumas parcelas do Latency Analyzer aparecem como indisponíveis até o streamer medi-las; o buffer do SmartRouter só atua no caminho legado do desktop.
- No Android, o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app; as correções de RPC da 2.1.3 (cold-start/pump/refresh/clear) ainda não foram confirmadas em celular real. O APK é assinado com chave debug gerada no CI — troca de assinatura numa versão futura pode exigir desinstalar antes de atualizar.

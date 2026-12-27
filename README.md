![Banner desenhado do NexaCloudgfnX 2.1.4 — não é screenshot](imagens/banner-github-2.1.4.png)

# NexaCloudgfnX

Cliente **GeForce NOW** não oficial para **Linux, Windows e Android**, tema preto/roxo e pt-BR, otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60.

Login e assinatura são os oficiais da NVIDIA; sem afiliação com a NVIDIA e sem trava artificial nossa — os limites são os da sua conta/plano/região.

## Versão atual: 2.1.4 — seletor/login no desktop + Android 720p padrão

> **Estado honesto:** release conjunta de correções sobre a 2.1.3. No desktop (Linux + Windows), correções no **seletor** e no **login**; no Android, **720p (1280×720) como resolução padrão** do stream. Na preparação desta versão, os assets desktop/Android ainda seriam upados, o CI do APK estava pendente e o reteste em celular real/HD 3000 real continuava sendo a prova que falta — nenhum ganho de FPS ou de ping é prometido sem essa medição. Detalhes e limites nas notas da release v2.1.4.

![Prévia conjunta desenhada da 2.1.4 — não é screenshot](imagens/preview-conjunta-2.1.4-desenhada.png)

*Prévia desenhada e rotulada, não é screenshot. O mesmo vale para o banner acima e para a prévia Android abaixo.*

### Downloads (release v2.1.4)

| Plataforma | Arquivo | Como usar |
|---|---|---|
| Linux x86_64 | `NexaCloudgfnX-2.1.4-x86_64.AppImage` (99236344 bytes) | `chmod +x` e executar (comando abaixo) |
| Windows x64 | `NexaCloudgfnX-2.1.4-windows-x64-portable.zip` (74795905 bytes) | extrair e abrir `bin\NexaCloudgfnX.exe` (sem assinatura digital; o SmartScreen pode avisar) |
| Android | `NexaCloud-Android-2.1.4.apk` (minSdk 24, versionCode 214, assinatura debug do CI) | sideload; não é release da Play Store |
| Fonte desktop | `NexaCloudgfnX-2.1.4-fonte.tar.gz` (39333549 bytes) | créditos/licenças em `THIRD_PARTY_NOTICES` |
| Fonte Android | `NexaCloud-Android-2.1.4-fonte.tar.gz` (33385760 bytes, SHA-256 `eb74a0a093fe98d91a142f73a9386fe887091637cec9325a97b1d184f8a9bb0a`) | fonte exata compilada no CI, sem keystore; inclui jar/.so oficiais do Discord Social SDK |
| Hashes | `SHA256SUMS.txt` | `sha256sum -c SHA256SUMS.txt` |

```fish
chmod +x NexaCloudgfnX-2.1.4-x86_64.AppImage
./NexaCloudgfnX-2.1.4-x86_64.AppImage
```

Feche OpenNOW/NexaCloudgfnX antigo antes de abrir (instância única).

## Correções da 2.1.4

- **Desktop (Linux + Windows) — seletor corrigido:** seletor de contas não reabre sobre o menu e usuário logado não fica preso (preencher do relatório da correção antes de publicar).
- **Desktop (Linux + Windows) — login corrigido:** provedor NVIDIA padrão quando descoberta vem vazia (preencher do relatório da correção antes de publicar; login/assinatura oficiais da NVIDIA).
- **Android — 720p padrão:** o stream abre em 720p (1280×720) por padrão. Perfil novo/reset 1280x720@60; resoluções selecionáveis e escolha salva preservada. (confirmar: escolha manual/automático continuam? quem já tinha resolução salva mantém ou migra?). Sem ganho de FPS/ping prometido; prova em celular real pendente na preparação.

## O que tem

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — ex.: 1366×768@60 → 1366×768/60. Escolha manual continua valendo e é preservada (por dimensão); toggle em Configurações → Stream volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano. No Android, o padrão da 2.1.4 é 720p.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa. Os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.
- **Discord Rich Presence** via Social SDK oficial autenticado (app NEXACLOUD, OAuth2 PKCE), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local. Tokens só no cofre do sistema.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo em 720p por padrão, touch multitouch em jogos com suporte, gamepad virtual completo com triggers analógicos, aba Nexa com SmartRouter + Discord e perfil de performance pelos codecs reais do aparelho.

![Prévia Android desenhada — não é screenshot de aparelho](imagens/preview-android-2.1.4-desenhada.png)

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

## Estado e limitações

- Na preparação da 2.1.4: workflow/notas/README/imagens prontos com placeholders dos assets desktop/Android (a guarda do workflow falha em segundos se algum placeholder restar); CI do APK e reteste no hardware real pendentes — seletor/login em sessão GFN de verdade, HD 3000/Niri no CachyOS, Windows 11 real e celular (720p padrão, login/fila/stream/touch e presence). Sem ganho de FPS/ping declarado sem essa medição; se algo falhar no seu, manda o log.
- Algumas parcelas do Latency Analyzer aparecem como indisponíveis até o streamer medi-las; o buffer do SmartRouter só atua no caminho legado do desktop.
- No Android, o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app. O APK é assinado com chave debug gerada no CI — troca de assinatura numa versão futura pode exigir desinstalar antes de atualizar.

![Banner desenhado do NexaCloudgfnX 2.1.5 — não é screenshot](imagens/banner-github-2.1.5.png)

# NexaCloudgfnX

Cliente **GeForce NOW** não oficial para **Linux, Windows e Android**, tema preto/roxo e pt-BR, otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60.

Login e assinatura são os oficiais da NVIDIA; sem afiliação com a NVIDIA e sem trava artificial nossa — os limites são os da sua conta/plano/região.

## Versão atual: 2.1.5 — jitter/frame pacing anti-engasgo

> **Estado honesto:** release conjunta de correções sobre a 2.1.4, focada em **jitter e cadência de apresentação** (o engasgo quando o ping oscila, ex.: 80→150 ms). No desktop, o caminho legacy/software ganha relógio de apresentação (playout clock) em vez de apresentar frame na chegada; no Android, reorder/NACK passam a respeitar o RTT real medido. Nenhum ganho de FPS ou de ping é prometido: os ~80–88 ms Brasil→Flórida são piso de distância, e o efeito real só vale medido em hardware real (HD 3000/celular), reteste que continua sendo a prova que falta. Detalhes e limites nas notas da release v2.1.5.

![Prévia conjunta desenhada da 2.1.5 — não é screenshot](imagens/preview-conjunta-2.1.5-desenhada.png)

*Prévia desenhada e rotulada, não é screenshot. O mesmo vale para o banner acima e para a prévia Android abaixo.*

### Downloads (release v2.1.5)

| Plataforma | Arquivo | Como usar |
|---|---|---|
| Linux x86_64 | `NexaCloudgfnX-2.1.5-x86_64.AppImage` (99244536 bytes) | `chmod +x` e executar (comando abaixo) |
| Windows x64 | `NexaCloudgfnX-2.1.5-windows-x64-portable.zip` (74805891 bytes) | extrair e abrir `bin\NexaCloudgfnX.exe` (sem assinatura digital; o SmartScreen pode avisar) |
| Android | `NexaCloud-Android-2.1.5.apk` (minSdk 24, versionCode 215, assinatura debug do CI) | sideload; não é release da Play Store |
| Fonte desktop | `NexaCloudgfnX-2.1.5-fonte.tar.gz` (39351604 bytes) | créditos/licenças em `THIRD_PARTY_NOTICES` |
| Fonte Android | `NexaCloud-Android-2.1.5-fonte.tar.gz` (33386755 bytes, SHA-256 `79daf4d8078c6d83c2f0c741d3b009ba32a50c5db3e5672a4b6295b9b2b2769b`) | fonte exata compilada no CI, sem keystore; inclui jar/.so oficiais do Discord Social SDK |
| Hashes | `SHA256SUMS.txt` | `sha256sum -c SHA256SUMS.txt` |

```fish
chmod +x NexaCloudgfnX-2.1.5-x86_64.AppImage
./NexaCloudgfnX-2.1.5-x86_64.AppImage
```

Feche OpenNOW/NexaCloudgfnX antigo antes de abrir (instância única).

## Correções da 2.1.5 (jitter)

- **Desktop legacy/software (HD 3000) — playout clock:** frame decodificado não é mais apresentado na chegada nem descartado pro mais novo; a fila de apresentação respeita um relógio de cadência (deadline por intervalo de tela), com descarte só do frame velho demais e sem burst de recuperação depois de spike. Custo: até ~1 frame de buffer no caminho legacy, em troca de cadência estável.
- **Desktop — medição de jitter honesta:** amostragem na entrada da fila (frame descartado também conta) e spike não zera mais o histórico do pacer; SmartRouter recomenda buffer a partir do jitter medido da sessão, sem aplicar recomendação tirada de probe via proxy.
- **Android — reorder/NACK pelo RTT real:** deadline de reorder e tentativas de NACK espaçadas pelo RTT medido (antes: tentativas esgotadas em ~9 ms e expiração em 52 ms, antes de qualquer retransmissão poder voltar num RTT de 80–88 ms). 720p padrão, codecs low-latency, touch e RPC da 2.1.4 preservados.
- **Sem promessa de ping menor:** jitter tratado é o do cliente (cadência/recuperação); o piso de distância Brasil→Flórida (~80–88 ms) não muda, e spike de rede continua existindo — a correção é não transformar spike em freeze longo nem em judder.

## O que tem

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — ex.: 1366×768@60 → 1366×768/60. Escolha manual continua valendo e é preservada (por dimensão); toggle em Configurações → Stream volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano. No Android, o padrão é 720p.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa. Os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.
- **Discord Rich Presence** via Social SDK oficial autenticado (app NEXACLOUD, OAuth2 PKCE), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local. Tokens só no cofre do sistema.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo em 720p por padrão, touch multitouch em jogos com suporte, gamepad virtual completo com triggers analógicos, aba Nexa com SmartRouter + Discord e perfil de performance pelos codecs reais do aparelho.

![Prévia Android desenhada — não é screenshot de aparelho](imagens/preview-android-2.1.5-desenhada.png)

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

## Estado e limitações

- Na preparação da 2.1.5: imagens/README/notas/workflow prontos; CI do APK e reteste no hardware real pendentes — cadência/jitter em sessão GFN de verdade, HD 3000/Niri no CachyOS, Windows 11 real e celular (720p padrão, login/fila/stream/touch e presence). Sem ganho de FPS/ping declarado sem essa medição; se algo falhar no seu, manda o log.
- Algumas parcelas do Latency Analyzer aparecem como indisponíveis até o streamer medi-las.
- No Android, o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app. O APK é assinado com chave debug gerada no CI — troca de assinatura numa versão futura pode exigir desinstalar antes de atualizar.

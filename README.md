![Banner desenhado do NexaCloudgfnX 2.1.2 — não é screenshot](imagens/banner-github-2.1.2.png)

# NexaCloudgfnX

Cliente **GeForce NOW** não oficial para **Linux, Windows e Android**, tema preto/roxo e pt-BR, otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60.

Login e assinatura são os oficiais da NVIDIA; sem afiliação com a NVIDIA e sem trava artificial nossa — os limites são os da sua conta/plano/região.

## Versão atual: 2.1.2 — resolução automática

> **Estado honesto:** release conjunta **Latest**; desktop provado na VM e APK Android compilado/verificado no GitHub Actions a partir da fonte da release (testes + apksigner/badging/ABIs). Reteste no hardware real (HD 3000/CachyOS, Windows 11 e celular) continua sendo a prova que falta — nenhuma melhoria de latência real é declarada sem essa medição.

![Prévia conjunta desenhada da 2.1.2 — não é screenshot](imagens/preview-conjunta-2.1.2-desenhada.png)

*Prévia desenhada e rotulada, não é screenshot. O mesmo vale para o banner acima e para a prévia Android abaixo.*

### Downloads (release v2.1.2)

| Plataforma | Arquivo | Como usar |
|---|---|---|
| Linux x86_64 | `NexaCloudgfnX-2.1.2-x86_64.AppImage` (~99 MB) | `chmod +x` e executar (comando abaixo) |
| Windows x64 | `NexaCloudgfnX-2.1.2-windows-x64-portable.zip` (~75 MB) | extrair e abrir `bin\NexaCloudgfnX.exe` (sem assinatura digital; o SmartScreen pode avisar) |
| Android | `NexaCloud-Android-2.1.2.apk` (minSdk 24, assinatura debug do CI) | sideload; não é release da Play Store |
| Fonte desktop | `NexaCloudgfnX-2.1.2-fonte.tar.gz` (~39 MB) | créditos/licenças em `THIRD_PARTY_NOTICES` |
| Fonte Android | `NexaCloud-Android-2.1.2-fonte.tar.gz` (~33 MB) | fonte exata compilada no CI, sem keystore; inclui jar/.so oficiais do Discord Social SDK |
| Hashes | `SHA256SUMS.txt` | `sha256sum -c SHA256SUMS.txt` |

```fish
chmod +x NexaCloudgfnX-2.1.2-x86_64.AppImage
./NexaCloudgfnX-2.1.2-x86_64.AppImage
```

Feche OpenNOW/NexaCloudgfnX antigo antes de abrir (instância única).

## O que tem

- **Resolução/FPS automáticos pelo monitor/display** (novidade da 2.1.2): sem configurar nada, o stream segue a tela onde a janela está — ex.: 1366×768@60 → 1366×768/60. Escolha manual continua valendo e é preservada (por dimensão); toggle em Configurações → Stream volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano.
- **Advanced Performance Engine** (desktop, desde a 2.1.0): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa. Os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.
- **Discord Rich Presence** via Social SDK oficial autenticado (app NEXACLOUD, OAuth2 PKCE), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local. Tokens só no cofre do sistema.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo (substitui a sessão web oficial da 0.1.0), resolução automática pelo aparelho, touch multitouch em jogos com suporte, gamepad virtual completo com triggers analógicos, SmartRouter e perfil de performance pelos codecs reais do aparelho.

![Prévia Android desenhada — não é screenshot de aparelho](imagens/preview-android-2.1.2-desenhada.png)

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

## Estado e limitações

- Prova até aqui é na VM (testes, AppImage abrindo, pacote Windows validado estruturalmente, hashes conferidos); sessão GFN real, HD 3000/Niri, Windows 11 real e celular dependem de reteste no hardware — se algo falhar no seu, manda o log.
- Algumas parcelas do Latency Analyzer aparecem como indisponíveis até o streamer medi-las; o buffer do SmartRouter só atua no caminho legado do desktop.
- No Android, o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app; a presence em aparelho real ainda falta confirmar. O APK é assinado com chave debug gerada no CI — troca de assinatura numa versão futura pode exigir desinstalar antes de atualizar.

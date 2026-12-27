# NexaCloudgfnX 2.1.3 — Correções (Linux + Windows + Android)

Cliente GeForce NOW não oficial (desktop: interface Qt/QML do OpenNOW, tema preto/roxo, pt-BR), otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60. Login e assinatura oficiais da NVIDIA, sem afiliação com a NVIDIA e sem trava artificial nossa — limites são os da sua conta/plano/região.

> **Release conjunta de correções:** **Linux 2.1.3**, **Windows 2.1.3** e **Android 2.1.3 nativo** na mesma release, sobre a linha 2.1.2 (resolução/FPS automáticos pelo monitor/display, SmartRouter, Advanced Performance Engine no desktop e Discord Rich Presence continuam). As correções são do **Android**: ícones adaptive preto/roxo, login NexaCloud em pt-BR, aba Nexa reunindo SmartRouter + Discord, UI mais leve (shimmer, scrims e estado lembrado), ajustes de FPS no decoder (operating-rate, pacing e reorder NVST de 90 ms), SmartRouter anti-pico rotulado e Discord RPC com cold-start/pump/refresh/clear corrigidos. O **desktop é bump-only** — mesmo código da 2.1.2, só o número de versão, para a release conjunta não reutilizar o 2.1.2. **Sem ganho de FPS ou de ping prometido**: o efeito real depende do aparelho, da rede e da sessão, e ainda falta a prova em celular real. O **teste em aparelho real/HD 3000 real** continua sendo a prova que falta onde indicado em "Provado / o que falta provar". Nenhuma melhoria de latência real é declarada sem medição no hardware real; os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.

![Banner desenhado da 2.1.3 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/banner-github-2.1.3.png)

*Banner e prévias são imagens desenhadas e rotuladas, não são screenshots.*

## Correções da 2.1.3

### Desktop (Linux + Windows)

- **Bump-only, sem mudança de comportamento:** mesmo código da 2.1.2; a fonte difere em exatamente 2 arquivos de versão (`CMakeLists.txt` e `NEXACLOUDGFNX.md`). Streamer, runtime e SDK do Discord byte-idênticos aos da 2.1.2 nos dois sistemas. Ou seja: nenhuma correção nova de desktop nesta versão — quem já estava na 2.1.2 não ganha nem perde nada além do número.

### Android

- **Ícones adaptive preto/roxo:** ícone do app refeito como adaptive icon no tema preto/roxo do NexaCloud, em vez do ícone genérico anterior.
- **Login NexaCloud em pt-BR:** tela/fluxo de login identificado como NexaCloud e traduzido para pt-BR.
- **Aba Nexa:** SmartRouter e Discord reunidos numa aba Nexa própria, em vez de espalhados pelas configurações.
- **UI mais leve:** shimmer de carregamento, scrims (véus sobre o conteúdo) e estado lembrado com `remember`, para não refazer trabalho nem perder estado a cada recomposição/navegação.
- **FPS no decoder:** operating-rate do decoder, pacing de apresentação dos quadros e janela de reorder do NVST de 90 ms ajustados para reduzir engasgo de apresentação. Isto é ajuste de caminho, **não promessa de mais FPS** — o ganho real, se houver, só aparece medido em celular real com sessão de verdade.
- **SmartRouter anti-pico:** leitura anti-pico na faixa de 80–150 ms separando **mediana** de **picos**, com cada número rotulado pelo que foi medido. Continua **sem VPN/proxy**, sem mudar rota nem sessão ativa e sem promessa de baixar ping; os ~80–88 ms Brasil→Flórida seguem sendo piso de distância.
- **Discord RPC:** cold-start (presence ao abrir o app a frio), pump dos callbacks do SDK, refresh da presence e clear ao sair/fechar corrigidos. A confirmação em celular real nesta versão ainda está pendente (ver abaixo).

### Geral / release

- **Fonte Android exata do CI:** `NexaCloud-Android-2.1.3-fonte.tar.gz` com 33.380.620 bytes (~31,8 MiB), SHA-256 `27dd9407718c0e8d01e798e6d2b832ad8faa1be33567d43648c5f38cfbdd8989`. Na preparação destas notas o **CI do APK ainda estava pendente** (testes + assemble + apksigner/badging/ABIs); tamanho e hash finais do APK são os que o CI gerar e registrar no `SHA256SUMS.txt`.

## Downloads

- **Linux x86_64 AppImage** — `NexaCloudgfnX-2.1.3-x86_64.AppImage` (99.232.248 bytes, ~94,6 MiB):
  ```fish
  chmod +x NexaCloudgfnX-2.1.3-x86_64.AppImage
  ./NexaCloudgfnX-2.1.3-x86_64.AppImage
  ```
- **Windows x64 portátil** — `NexaCloudgfnX-2.1.3-windows-x64-portable.zip` (74.794.837 bytes, ~71,3 MiB): extrair e abrir `bin\NexaCloudgfnX.exe`. Sem assinatura digital (o SmartScreen pode avisar). Feche OpenNOW/NexaCloudgfnX antigo antes (instância única).
- **Android 2.1.3 nativo** — `NexaCloud-Android-2.1.3.apk`: `dev.nexacloud.gfnx`, versionName 2.1.3 / versionCode 213 (a confirmar no badging do CI, ainda pendente na preparação destas notas), **minSdk 24** (Android 7+); targetSdk e ABIs também são conferidos nesse badging do CI, não afirmados antes dele. Tamanho e SHA-256 reais do APK gerado ficam no `SHA256SUMS.txt` gerado no CI e na seção de build que o workflow anexa a estas notas. Instalar por sideload; não é release da Play Store. **Assinatura debug gerada no CI** — se uma versão futura vier com outra assinatura, o Android pode pedir desinstalar antes de atualizar.
- **Fonte desktop 2.1.3** — `NexaCloudgfnX-2.1.3-fonte.tar.gz` (39.333.206 bytes, ~37,5 MiB; créditos/licenças upstream em `THIRD_PARTY_NOTICES`).
- **Fonte Android 2.1.3** — `NexaCloud-Android-2.1.3-fonte.tar.gz` (33.380.620 bytes, ~31,8 MiB, SHA-256 `27dd9407…d8989`; é a fonte exata que o CI compila, sem keystore; inclui o jar/.so oficiais do Discord Social SDK para compilar sem baixar de fora).
- **Imagens** — `banner-github-2.1.3.png`, `preview-conjunta-2.1.3-desenhada.png`, `preview-android-2.1.3-desenhada.png`: **prévias desenhadas e rotuladas, não são screenshots** de aparelho/PC.
- **Hashes** — `SHA256SUMS.txt` conjunto (8 arquivos, incluindo o APK; confira com `sha256sum -c SHA256SUMS.txt`).

## O que continua da linha 2.1.x

- **Resolução/FPS automáticos pelo monitor/display** (desktop e Android): sem configurar nada, o stream segue a tela onde a janela está — referência HD 3000: **1366×768@60 → 1366×768/60**. Escolha manual continua valendo e é preservada (por dimensão); toggle em **Configurações → Stream** volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo, resolução automática pelo aparelho, touch multitouch em jogos com suporte (ex.: Fortnite/Genshin) e gamepad virtual completo com triggers analógicos como fallback, SmartRouter e perfil de performance pelos codecs reais do aparelho. **Sem anúncios e sem Firebase**; anúncios de sessão/fila da própria NVIDIA (protocolo oficial do GFN) continuam, porque são do serviço.

![Prévia conjunta desenhada da 2.1.3 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-conjunta-2.1.3-desenhada.png)

![Prévia Android desenhada — não é screenshot de aparelho](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-android-2.1.3-desenhada.png)

## Discord Rich Presence (todas as plataformas)

Social SDK oficial autenticado embutido (app NEXACLOUD, OAuth2 PKCE Public Client), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local quando o Discord está aberto. Tokens só no cofre do sistema (keyring/cofre do Windows/AndroidKeyStore). No Android o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app; as correções de RPC desta versão (cold-start/pump/refresh/clear) ainda **não foram confirmadas em celular real** — no desktop, a presence com o Discord fechado já tinha sido confirmada em versão anterior.

## Provado / o que falta provar

Provado nesta versão (VM, na preparação da release): desktop bump-only com diff de fonte de exatamente 2 arquivos de versão e `sha256sum -c` OK nos 3 pacotes desktop; validador do pacote Windows com **41 OK** (PE x86-64, fechamento de DLLs, strings de versão/recursos, zip com 214 entradas); AppDir Linux aberto offscreen com perfil limpo (`window-shown` 695 ms, `first-frame` 884 ms); fonte Android empacotada e hasheada (33.380.620 bytes, SHA-256 `27dd9407…d8989`). O **CI do APK (testes + assemble + apksigner/badging/ABIs) estava pendente** na preparação destas notas — nada de CI verde é afirmado aqui antes de ele rodar.
**Ainda depende de reteste real:** sessão GFN de verdade; VAAPI i965/Niri no CachyOS/HD 3000 e abertura/detecção de monitor/stream/gravação no Windows 11/HD 3000 (desktop é o mesmo código da 2.1.2, então vale o reteste que já faltava dela); e no **celular real**: ícones adaptive no launcher, login NexaCloud pt-BR, aba Nexa, shimmer/scrims/estado lembrado, FPS do decoder com operating-rate/pacing/reorder NVST de 90 ms, leitura anti-pico do SmartRouter, login/fila/stream/touch e a presence do Discord com o Discord fechado (cold-start/pump/refresh/clear). Sem essa medição, nenhum ganho de FPS ou de ping é declarado. Se algo falhar no seu hardware, manda o log que a correção sai a partir dele.

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

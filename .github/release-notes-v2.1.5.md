# NexaCloudgfnX 2.1.5 — Jitter/frame pacing anti-engasgo (Linux + Windows + Android)

Cliente GeForce NOW não oficial (desktop: interface Qt/QML do OpenNOW, tema preto/roxo, pt-BR), otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60. Login e assinatura oficiais da NVIDIA, sem afiliação com a NVIDIA e sem trava artificial nossa — limites são os da sua conta/plano/região.

> **Release conjunta de correções sobre a 2.1.4:** **Linux 2.1.5**, **Windows 2.1.5** e **Android 2.1.5 nativo** na mesma release. O foco é **jitter e cadência de apresentação**: o engasgo percebido quando o ping oscila (ex.: 80→150 ms) mesmo com FPS médio ok. Seletor/login corrigidos e Android 720p padrão da 2.1.4 continuam valendo; SmartRouter, Advanced Performance Engine (desktop), aba Nexa e Discord Rich Presence continuam da linha 2.1.x. **Sem ganho de FPS ou de ping prometido**: os ~80–88 ms Brasil→Flórida seguem sendo piso de distância, spike de rede continua existindo, e o efeito real só vale medido em hardware real — o **teste em aparelho real/HD 3000 real** continua sendo a prova que falta onde indicado em "Provado / o que falta provar".

![Banner desenhado da 2.1.5 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/banner-github-2.1.5.png)

*Banner e prévias são imagens desenhadas e rotuladas, não são screenshots.*

## Correções da 2.1.5 (jitter)

### Desktop (Linux + Windows)

- **Playout clock no caminho legacy/software (HD 3000):** antes não havia buffer de apresentação com relógio nesse caminho — o frame decodificado era apresentado na chegada (mailbox latest-only / pop imediato), então o jitter da rede passava direto pra tela: buraco virava freeze e o burst seguinte era apresentado de uma vez ou descartado por sobrescrita (judder, sensação de queda). Agora a apresentação respeita um deadline de cadência por intervalo de tela, devolve o frame pronto mais antigo (não drena pro mais novo), descarta só o frame velho demais pra valer um intervalo e limita a recuperação pós-spike (sem burst). Custo honesto: até ~1 frame de buffer no legacy, em troca de cadência estável. Login, sessão, proxy de sessão e protocolo NVST intocados — só muda *quando* o frame já decodificado é apresentado.
- **Pacer mede jitter no lugar certo:** amostragem na entrada da fila de apresentação (frame descartado/sobrescrito também conta, sem viés de burst) e spike acima do limiar não zera mais histórico/deadline do pacer — a amostra é limitada e o buffer adaptativo se mantém.
- **SmartRouter sem recomendação fantasma:** recomendação de buffer a partir do jitter medido da sessão; probe medido via proxy de sessão é rotulado como tal e não gera failover nem recomendação automática (o caminho da mídia UDP é direto, o do probe via proxy pode não refletir a rota real). Sem VPN/proxy novo, sem mudar rota nem sessão ativa.
- Fora jitter/cadência e o número de versão, o restante do desktop continua o da 2.1.4 (seletor/login corrigidos, resolução automática pelo monitor, Performance Engine, gravação instantânea, Discord RPC).

### Android

- **Reorder/NACK respeitando o RTT real (caminho NVST):** antes as tentativas de NACK se esgotavam em ~9 ms e o rastreio expirava em 52 ms, enquanto o reorder esperava 90 ms fixos — num RTT Brasil→Flórida de 80–88 ms, perda dupla virava IDR garantido e pico de 150 ms sempre estourava o deadline. Agora deadline de reorder e espaçamento das tentativas seguem o RTT medido, com teto global por episódio de gap. No caminho WebRTC (padrão), o jitter buffer é do libwebrtc; o controle do app continua sendo SDP/codec, tuning low-latency do MediaCodec e a fila de apresentação — nada disso foi afrouxado.
- **Preservado da 2.1.4:** 720p (1280×720@60) como padrão de perfil novo/reset sem rebaixar quem já tinha perfil salvo, codecs hardware/low-latency ranqueados por capacidade real, touch multitouch/gamepad virtual, aba Nexa, ícones preto/roxo, login NexaCloud pt-BR e Discord RPC. Sem anúncios/Firebase; anúncios de sessão/fila da própria NVIDIA (protocolo oficial do GFN) continuam, porque são do serviço.
- Isto é correção de **recuperação/cadência**, não promessa de desempenho: **nenhum ganho de FPS, estabilidade ou ping é declarado** sem medição em celular real com sessão de verdade.

### Geral / release

- **Fonte Android exata do CI:** `NexaCloud-Android-2.1.5-fonte.tar.gz` (33386755 bytes, SHA-256 `79daf4d8078c6d83c2f0c741d3b009ba32a50c5db3e5672a4b6295b9b2b2769b`). Na preparação destas notas o **CI do APK ainda estava pendente** (testes + assemble + apksigner/badging/ABIs); tamanho e hash finais do APK são os que o CI gerar e registrar no `SHA256SUMS.txt`.
- Releases anteriores intactas: a 2.1.5 entra ao lado, sem apagar nem sobrescrever assets antigos — se o reteste quebrar, o fallback conhecido continua baixável.

## Downloads

- **Linux x86_64 AppImage** — `NexaCloudgfnX-2.1.5-x86_64.AppImage` (99244536 bytes):
  ```fish
  chmod +x NexaCloudgfnX-2.1.5-x86_64.AppImage
  ./NexaCloudgfnX-2.1.5-x86_64.AppImage
  ```
- **Windows x64 portátil** — `NexaCloudgfnX-2.1.5-windows-x64-portable.zip` (74805891 bytes): extrair e abrir `bin\NexaCloudgfnX.exe`. Sem assinatura digital (o SmartScreen pode avisar). Feche OpenNOW/NexaCloudgfnX antigo antes (instância única).
- **Android 2.1.5 nativo** — `NexaCloud-Android-2.1.5.apk`: `dev.nexacloud.gfnx`, versionName 2.1.5 / versionCode 215, **minSdk 24** (Android 7+); targetSdk e ABIs também são conferidos nesse badging do CI, não afirmados antes dele. Tamanho e SHA-256 reais do APK gerado ficam no `SHA256SUMS.txt` gerado no CI e na seção de build que o workflow anexa a estas notas. Instalar por sideload; não é release da Play Store. **Assinatura debug gerada no CI** — se uma versão futura vier com outra assinatura, o Android pode pedir desinstalar antes de atualizar.
- **Fonte desktop 2.1.5** — `NexaCloudgfnX-2.1.5-fonte.tar.gz` (39351604 bytes; créditos/licenças upstream em `THIRD_PARTY_NOTICES`).
- **Fonte Android 2.1.5** — `NexaCloud-Android-2.1.5-fonte.tar.gz` (33386755 bytes, SHA-256 `79daf4d8078c6d83c2f0c741d3b009ba32a50c5db3e5672a4b6295b9b2b2769b`; é a fonte exata que o CI compila, sem keystore; inclui o jar/.so oficiais do Discord Social SDK para compilar sem baixar de fora).
- **Imagens** — `banner-github-2.1.5.png`, `preview-conjunta-2.1.5-desenhada.png`, `preview-android-2.1.5-desenhada.png`: **prévias desenhadas e rotuladas, não são screenshots** de aparelho/PC.
- **Hashes** — `SHA256SUMS.txt` conjunto (8 arquivos, incluindo o APK; confira com `sha256sum -c SHA256SUMS.txt`).

## O que continua da linha 2.1.x

- **Resolução/FPS automáticos pelo monitor** (desktop): sem configurar nada, o stream segue a tela onde a janela está — referência HD 3000: **1366×768@60 → 1366×768/60**. Escolha manual continua valendo e é preservada (por dimensão); toggle em **Configurações → Stream** volta ao automático. Limites do plano GFN e do codec continuam mandando por cima; automático nunca promete taxa fora do plano. No **Android**, o padrão continua **720p**.
- **Advanced Performance Engine** (desktop): automático em segundo plano, sem perfis/modos, sem VPN/proxy/servidores intermediários, sem geração artificial de quadros e sem macros. SmartHardware/SmartDecoder detectam o hardware real (GPU antiga não precisa de Vulkan; sem fingir zero-copy), SmartFrame descarta frame velho, SmartInput coalesce mouse só sob backlog, SmartBitrate recomenda a partir de medição real e o Latency Analyzer rotula cada parcela como medido/estimado/indisponível.
- **SmartRouter**: RTT/jitter/perda medidos até endpoints oficiais, diagnóstico, histórico e failover pré-sessão. Sem VPN/proxy, sem mudar rota nem sessão ativa.
- **Gravação instantânea** no desktop (Ctrl+G/F12) em qualquer preset, "gravou, salvou" sem pós-transcode, inclusive se a sessão acabar no meio.
- **Android nativo** (fork do OpenNOW Android): streaming nativo, touch multitouch em jogos com suporte (ex.: Fortnite/Genshin) e gamepad virtual completo com triggers analógicos como fallback, aba Nexa com SmartRouter + Discord, SmartRouter e perfil de performance pelos codecs reais do aparelho.

![Prévia conjunta desenhada da 2.1.5 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-conjunta-2.1.5-desenhada.png)

![Prévia Android desenhada — não é screenshot de aparelho](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-android-2.1.5-desenhada.png)

## Discord Rich Presence (todas as plataformas)

Social SDK oficial autenticado embutido (app NEXACLOUD, OAuth2 PKCE Public Client), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local quando o Discord está aberto. Tokens só no cofre do sistema (keyring/cofre do Windows/AndroidKeyStore). No Android o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app.

## Provado / o que falta provar

Provado na preparação: auditorias de jitter desktop/Android sobre a fonte 2.1.4 (causa mapeada no caminho legacy sem playout clock e no NACK/reorder Android incompatível com o RTT real); imagens 2.1.5 geradas e rotuladas como desenhadas, com hashes reais registrados no workflow. AppImage 99244536 bytes (SHA-256 `7a614e94b3efcebcfa58fff8a1712c732da6e6767b309412ce971afd2660fa36`), zip Windows 74805891 bytes (`20a7803f92ad1279092fa44fa214954895a61f9115df7a1653512b2d97d8dd86`), fonte desktop 39351604 bytes (`b9e4a495a3edfc9a3d79b4ff9a19c6af250777937f3ebddbbe4de4d583565564`), fonte Android 33386755 bytes (SHA-256 `79daf4d8078c6d83c2f0c741d3b009ba32a50c5db3e5672a4b6295b9b2b2769b`), `versionCode=215`/`versionName=2.1.5`. O **CI do APK (testes + assemble + apksigner/badging/ABIs) estava pendente** na preparação destas notas — nada de CI verde é afirmado aqui antes de ele rodar.
**Ainda depende de reteste real:** cadência/jitter em sessão GFN de verdade (spike 80→150 ms sem freeze longo nem judder), VAAPI i965/Niri no CachyOS/HD 3000, abertura/detecção de monitor/stream/gravação no Windows 11/HD 3000 e, no **celular real**: 720p padrão, login/fila/stream/touch e a presence do Discord com o Discord fechado. Sem essa medição, nenhum ganho de FPS ou de ping é declarado. Se algo falhar no seu hardware, manda o log que a correção sai a partir dele.

## Créditos e licenças

- Base desktop e Android: **[OpenNOW](https://github.com/OpenCloudGaming/OpenNOW)** (MIT License, © 2025 Zortos) — interface Qt/QML e motor de streaming originais adaptados (preto/roxo, pt-BR e os recursos acima). Licença completa no arquivo `LICENSE` e avisos de terceiros em `THIRD_PARTY_NOTICES`.
- NVIDIA e GeForce NOW são marcas da NVIDIA Corporation. Este projeto não é afiliado nem endossado pela NVIDIA; você precisa da sua própria conta GeForce NOW.

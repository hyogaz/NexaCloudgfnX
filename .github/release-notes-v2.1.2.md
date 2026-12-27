# NexaCloudgfnX 2.1.2 — Resolução automática (Linux + Windows + Android)

Cliente GeForce NOW não oficial (desktop: interface Qt/QML do OpenNOW, tema preto/roxo, pt-BR), otimizado também para PCs antigos como Intel i5-2450M / HD Graphics 3000 / 8 GB / 1366×768@60. Login e assinatura oficiais da NVIDIA, sem afiliação com a NVIDIA e sem trava artificial nossa — limites são os da sua conta/plano/região.

> **Release conjunta:** **Linux 2.1.2**, **Windows 2.1.2** e **Android 2.1.2 nativo** na mesma release. A novidade é a **resolução/FPS automáticos pelo monitor/display** nas três plataformas. SmartRouter, Advanced Performance Engine (desktop) e Discord Rich Presence continuam. O **APK Android é compilado e verificado no GitHub Actions** a partir da fonte desta release (testes unitários + `assembleDebug` + apksigner/badging/ABIs — dados reais no fim destas notas); a prova do desktop até aqui é na VM e o **teste em aparelho real/HD 3000 real ainda falta** (ver "Provado / o que falta provar"). Nenhuma melhoria de latência real é declarada sem medição no hardware real; os ~80–88 ms Brasil→Flórida são piso de distância, não promessa de redução.

![Banner desenhado da 2.1.2 — não é screenshot](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/banner-github-2.1.2.png)

## Downloads

- **Linux x86_64 AppImage** — `NexaCloudgfnX-2.1.2-x86_64.AppImage` (~99 MB):
  ```fish
  chmod +x NexaCloudgfnX-2.1.2-x86_64.AppImage
  ./NexaCloudgfnX-2.1.2-x86_64.AppImage
  ```
- **Windows x64 portátil** — `NexaCloudgfnX-2.1.2-windows-x64-portable.zip` (~75 MB): extrair e abrir `bin\NexaCloudgfnX.exe`. Sem assinatura digital (o SmartScreen pode avisar). Feche OpenNOW/NexaCloudgfnX antigo antes (instância única).
- **Android 2.1.2 nativo** — `NexaCloud-Android-2.1.2.apk`: `dev.nexacloud.gfnx`, versionName 2.1.2 / versionCode 212, **minSdk 24** (Android 7+), targetSdk 37, ABIs arm64-v8a/armeabi-v7a/x86_64/x86 (lista real conferida no CI no fim das notas). Tamanho e SHA-256 reais do APK gerado estão na seção final destas notas e no `SHA256SUMS.txt`. Instalar por sideload; não é release da Play Store. **Assinatura debug gerada no CI** — se uma versão futura vier com outra assinatura, o Android pode pedir desinstalar antes de atualizar.
- **Fonte desktop 2.1.2** — `NexaCloudgfnX-2.1.2-fonte.tar.gz` (~39 MB; créditos/licenças upstream em `THIRD_PARTY_NOTICES`).
- **Fonte Android 2.1.2** — `NexaCloud-Android-2.1.2-fonte.tar.gz` (~33 MB; é a fonte exata que o CI compila, sem keystore; inclui o jar/.so oficiais do Discord Social SDK para compilar sem baixar de fora).
- **Imagens** — `banner-github-2.1.2.png`, `preview-conjunta-2.1.2-desenhada.png`, `preview-android-2.1.2-desenhada.png`: **prévias desenhadas e rotuladas, não são screenshots** de aparelho/PC.
- **Hashes** — `SHA256SUMS.txt` conjunto (8 arquivos, incluindo o APK; confira com `sha256sum -c SHA256SUMS.txt`).

## Desktop (Linux + Windows) — resolução automática pelo monitor

- **Sem configurar nada, o stream segue a tela onde a janela está**: tamanho físico (lógico × devicePixelRatio) + refresh. Referência HD 3000: **1366×768@60 → 1366×768/60** (antes o padrão fixo era 1280×720/60). Trocar de monitor com o automático ligado acompanha; com sessão ativa/iniciando nada é reescrito — aplica no próximo momento livre.
- **Escolha manual preservada**: escolher resolução/FPS à mão (configurações, onboarding, console) desliga o automático só naquela dimensão; o toggle em **Configurações → Stream** volta a seguir o monitor. Reset volta ao automático.
- **Migração honesta**: perfil antigo ainda no par padrão 1280×720/60 é adotado pelo automático uma vez (não dá pra distinguir de quem escolheu justamente esse par à mão — reescolher depois fixa manual); qualquer outro par antigo é preservado exato.
- **Limites continuam mandando por cima**: só presets GFN existentes, nunca acima do monitor, teto automático 3840×2160, teto H.264 histórico respeitado (4K + H.264 → 2560×1440), FPS snap-down do refresh com tetos por codec (H.264/AV1 ≤120, H.265 ≤240, 360 nunca automático). Entitlement do plano continua via clamp — automático não promete taxa fora do plano.
- Continua da 2.1.0: **Advanced Performance Engine** automático (SmartHardware/SmartDecoder/SmartFrame/SmartInput/SmartBitrate/Latency Analyzer, sem perfis/modos, sem VPN/proxy, sem geração artificial de quadros, sem macros, GPU antiga sem Vulkan), **SmartRouter** (RTT/jitter/perda até endpoints oficiais, failover pré-sessão, sessão ativa nunca tocada), **gravação instantânea** Ctrl+G/F12 em qualquer preset ("gravou, salvou", inclusive a sessão acabando no meio) e parar sessão sem travar.

## Android 2.1.2 — cliente nativo

- **Nativo de verdade** (fork do OpenNOW Android, MIT — créditos no README), preto/roxo, pt-BR, login NVIDIA oficial: substitui a sessão web oficial da 0.1.0.
- **Resolução automática pelo aparelho**: display físico + refresh + plano decidem resolução/FPS/bitrate; escolha manual continua disponível e preservada.
- **Touch nativo multitouch** em jogos com suporte (ex.: Fortnite/Genshin) e **gamepad virtual completo** como fallback, com triggers analógicos.
- **SmartRouter** automático (medição real até endpoints oficiais, sem VPN/proxy), perfil de performance pelos codecs de hardware reais do aparelho e **Discord Rich Presence** via Social SDK oficial conectando a conta (pensado pra funcionar sem o Discord aberto).
- **Sem anúncios e sem Firebase**: dependências de ads/UMP e plugin google-services removidos da fonte; anúncios de sessão/fila da própria NVIDIA (protocolo oficial do GFN) continuam, porque são do serviço.

![Prévia Android desenhada — não é screenshot de aparelho](https://raw.githubusercontent.com/Salabimsgoat/NexaCloudgfnX/main/imagens/preview-android-2.1.2-desenhada.png)

## Discord Rich Presence (todas as plataformas)

Social SDK oficial autenticado embutido (app NEXACLOUD, OAuth2 PKCE Public Client), pensado pra mostrar a presence **sem o Discord aberto**; no desktop há fallback IPC local quando o Discord está aberto. Tokens só no cofre do sistema (keyring/cofre do Windows/AndroidKeyStore). No Android o redirect `nexacloud://discord-callback` está registrado no Developer Portal do app; a confirmação em aparelho real ainda falta.

## Provado / o que falta provar

Provado na VM (desktop): 16 testes novos de display-default/migração/manual/clamp/reset verdes (suíte relacionada 103/104; a falha restante é pré-existente da 2.1.0, sem relação), teste Qt de detecção do display PASS, prévia executada contra o core real (1366×768@60→1366×768/60, 1080p144 H.264→1920×1080/120, manual preservado), AppImage 2.1.2 aberto em Xvfb 1366×768 salvando sozinho `resolution=1366x768, fps=60, resolutionAuto=true, fpsAuto=true`, pacote Windows validado estruturalmente (PE x86-64, fechamento de DLLs, strings 2.1.2/displayDefault, SDK Discord, zip sem exe de teste) e hashes conferidos.
Android: fonte integrada (ads/Firebase fora, auto-resolução em núcleo único com 45/45 checks locais, touch e overlay SmartRouter/Performance/Discord) e **compilação/testes/verificação do APK rodando no GitHub Actions desta release** — se o job Android não ficar verde, a release não é publicada. O resultado real (tamanho, SHA-256, badging, ABIs, certificado) é anexado no fim destas notas pelo próprio workflow.
**Ainda depende de reteste real:** sessão GFN de verdade, VAAPI i965/Niri no CachyOS/HD 3000, abertura/detecção de monitor/stream/gravação no Windows 11/HD 3000, login/fila/stream/touch no celular e a presence do Discord com o Discord fechado. Se algo falhar no seu hardware, manda o log que a correção sai a partir dele.

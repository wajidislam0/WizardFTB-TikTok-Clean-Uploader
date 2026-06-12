# WizardFTB Uploader

## WizardFTB fork contacts

- TikTok: @wizardftb1
- Telegram channel: https://t.me/TopazClip
- Telegram account: @wizardftbl
- Discord: @wizardftbl

Licenca MIT original e creditos originais preservados.

Intercepta e limpa metadados de upload no TikTok pra preservar FPS e qualidade. Funciona em duas camadas: hook no navegador + patch local no MP4.

## O que essa extension faz

TikTok ainda deixa muita logica de recompressao nascer no front-end. Se ele ve campos como `tiktok_snap_shot_lite_params`, `canvas_config` ou sinais de cloud edit, ele tende a recomprimir. Se esses sinais somem e o arquivo chega com a estrutura certa, ele pode preservar qualidade.

Nessa extension eu:

- intercepto `JSON.stringify`, `fetch` e `XMLHttpRequest` pra limpar o payload antes de sair do navegador
- mantenho a assinatura de legenda `WizardFTB method` no payload final, com `@wizardftb1` como mencao clicavel
- aplico o patch local de MP4 direto no popup
- removi o metodo antigo `moov/mvhd.matrix_b = 1`
- removi tambem qualquer dependencia do patch antigo de `elst + 8`

## O que e limpo no upload

```javascript
// Removidos completamente
draft
canvas_config
vedit_segment_info
tiktok_snap_shot_lite_params

// Forcados pra evitar recompressao
cloud_edit_is_use_video_canvas = false
enter_post_page_from = 1
post_type = 3
has_original_audio = 1
application = 1 (quando tem audio selecionado)
```

## Assinatura clicavel

A assinatura entra so no payload final de publicacao:

```text
⚡︎ upload method ⚡︎ @wizardftb1
```

O `@wizardftb1` e enviado como entidade de mencao:

```text
user_id = 7414927374225081349
type    = 0
start/end calculados em cima da legenda final
markup  = <m id="...">@wizardftb1</m>
```

## Fluxo tecnico

### Camada 1: JSON.stringify hook

Intercepta serializacao de objetos e limpa metadados antes do TikTok montar o body final.

### Camada 2: fetch interceptor

Intercepta requests de publish/upload e reaplica a limpeza no body.

### Camada 3: XMLHttpRequest hook

Fallback porque o TikTok web alterna entre `fetch` e XHR dependendo da tela/fluxo.

### Camada 4: MP4 patch offline

O metodo atual nao mexe mais em `mvhd.matrix_b`.

Agora o patch reconstrui as tabelas do track de video e adiciona samples falsos no final do arquivo:

```text
video real samples     = sample_count original do stsz
fake video samples     = 8573
fake sample size       = 8 bytes
fake sample bytes      = 00 00 00 04 00 00 00 00
fake sample offset     = final do mdat, onde esses 8 bytes sao anexados
video mdhd.timescale   = 90000
video mdhd.duration    = 2269500
video elst.media_time  = 3000
video stts delta       = 1500
```

O popup recalcula os `stco` de todos os tracks porque o `moov` cresce. Isso e importante: se mover o `mdat` e corrigir so o video, o audio quebra. O patch novo desloca audio e video corretamente, mas adiciona os 8573 offsets falsos somente no track de video.

## Metodo atual: fake EOF video samples

O metodo foi validado com o par:

```text
original.mp4
patched.mp4
```

O `patched.mp4` funcional tinha:

```text
video real samples      = 1513
fake video samples      = 8573
total declarado no stsz = 10086
fake sample size        = 8
fake sample offset      = 32506323
fake sample bytes       = 00 00 00 04 00 00 00 00
audio MD5 preservado    = da55cc811b2de67dac26e8621c8078f2
```

O `apply_copy_attempt.py` recriou o conceito no `original.mp4` sem reencodar:

```text
mdhd.timescale: 1000000 -> 90000
mdhd.duration: 25216667 -> 2269500
elst.media_time: 0 -> 3000
stts: 1513 frames reais + 8573 fake samples
stsz: 1513 -> 10086 samples
stco: adiciona 8573 offsets falsos apontando para o mesmo final do arquivo
fake bytes: 00 00 00 04 00 00 00 00
```

Depois disso eu portei o script pro `popup.js`. A saida JS bateu byte-a-byte com a saida Python:

```text
copy attempt.mp4    SHA256 FDB258A12A0E3A426ADD2EC3823F23DC231ACB640BE6575D9E9BACD21F246844
copy attempt js.mp4 SHA256 FDB258A12A0E3A426ADD2EC3823F23DC231ACB640BE6575D9E9BACD21F246844
```

Validacao de audio:

```text
audio MD5 original = da55cc811b2de67dac26e8621c8078f2
audio MD5 patched  = da55cc811b2de67dac26e8621c8078f2
```

O warning do H.264 e esperado:

```text
missing picture in access unit with size 8
Last message repeated 8572 times
```

Isso confirma que os 8573 fake samples de 8 bytes foram declarados.

## Como usar

Importante: usa os dois passos.

### Passo 1: patch offline

1. Clica no icone da extension.
2. Seleciona o MP4.
3. Clica em **Patch & Download**.
4. Usa o arquivo `_clean.mp4` gerado.

### Passo 2: upload com a extension ativa

1. Abre o TikTok Studio.
2. Faz upload do `_clean.mp4`.
3. A extension limpa os metadados do payload.
4. Publica.

## Estrutura

```text
manifest.json        config da extension MV3
content.js           injeta inject.js na pagina
inject.js            hooks de JSON.stringify, fetch e XHR
popup.html           UI local do patch
popup.js             patch MP4 fake EOF video samples
repost_injected.js   Repost Remover
icons/icon128.png    icone
```

## Compatibilidade

- Chrome 90+
- Edge Chromium
- Firefox nao suportado
- Safari nao suportado

## Validacao

```bash
node --check popup.js
node --check inject.js
node --check repost_injected.js
```

Teste funcional feito:

```text
popup.js gerou o mesmo arquivo que apply_copy_attempt.py
audio preservado byte-a-byte
ffprobe leu duration normal de 25.216871s
video declarou 10086 samples
```

## Troubleshooting

**"MP4 sem as tabelas necessarias"**

O arquivo precisa ter `mdhd`, `elst`, `stts`, `stsc`, `stsz` e `stco` no track de video.

**"Esse metodo ainda nao suporta MP4 com co64"**

O arquivo usa offsets 64-bit. Por enquanto o patch do popup suporta `stco` 32-bit.

**Audio quebrado**

Isso normalmente acontece quando o `moov` cresce e so o `stco` do video e recalculado. A versao atual recalcula todos os tracks; se quebrar, o arquivo tem estrutura diferente e precisa ser analisado.

**Video ainda comprimido**

- Confirma que fez upload do `_clean.mp4`
- Recarrega a pagina do TikTok Studio
- Confirma que a extension esta ativa
- Testa sem audio promocional selecionado

## Disclaimer

- Uso por sua conta
- Nao afiliado com ByteDance
- Cumpre ToS do TikTok por sua conta
- Feito pra uso pessoal/educacional

## Creditos

Reverse engineering baseado em:

- Editing News - conceito original de interceptacao de metadados
- Kuronai - investigacao inicial do fluxo de upload
- NXT_Shark537 - metodo local atual com fake EOF video samples
- WizardFTB - pacote rebuild/customizacao de perfil

Os metodos antigos usavam servidor remoto privado. Aqui a ideia e ficar 100% local: nada de mandar arquivo, payload ou sessao pra servidor externo.

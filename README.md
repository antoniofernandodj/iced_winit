# iced_winit (fork com suporte a Android)

Fork do [`iced_winit`](https://crates.io/crates/iced_winit) **0.14.1** (MIT,
© Héctor Ramón Jiménez) usado pelo preset `android` do
[glacier-ui](https://github.com/antoniofernandodj/glacier-ui). O pacote mantém o
nome `iced_winit` de propósito: o `[patch.crates-io]` só substitui um crate por
outro de mesmo nome.

```toml
[patch.crates-io]
iced_winit = { git = "https://github.com/antoniofernandodj/iced_winit", tag = "0.14.1-android4" }
```

## O que muda

Tudo atrás de `#[cfg(target_os = "android")]` ou de um evento que só o Android
emite. Em qualquer outro alvo o crate se comporta como o publicado (diff completo
em `ANDROID.patch`):

1. **`EventLoop`** (`src/lib.rs`). O `winit` 0.30 só o cria no Android com o
   `AndroidApp` do `android_main`. O módulo `iced_winit::android` guarda esse
   valor (`set_android_app`) e o `run()` o entrega ao
   `EventLoopBuilderExtAndroid::with_android_app`.
2. **Teclado** (`src/conversion.rs`). `winit::platform::modifier_supplement` não
   existe no Android; lá o teclado usa `logical_key`/`text` direto.
3. **Abrir** (`src/lib.rs`, desde a `android2`). O app só é conduzido a partir do
   primeiro `resumed`, quando a janela nativa existe.
4. **Minimizar e voltar** (`src/lib.rs`, `src/window.rs`, desde a `android3`). O
   sistema destrói a janela nativa ao minimizar. O `suspended` solta a superfície
   e o `resumed` cria outra; antes, a tela voltava preta.
5. **Área útil** (`src/lib.rs`, desde a `android3`). Quando as barras do sistema ou
   o teclado mudam a área útil, o app recebe um `Resized` do mesmo tamanho, para
   reler o `AndroidApp::content_rect`. O winit só registra a mudança no log.
6. **Ponteiro do dedo** (`src/lib.rs`, `src/window/state.rs`, desde a `android4`).
   O dedo que sai da tela não deixa ponteiro para trás. Antes, a posição do último
   toque continuava valendo, e o que foi tocado ficava com o `hover` e a dica
   acesos até o toque seguinte. A interface recebe um `CursorLeft` logo depois do
   soltar, antes de tratar as mensagens dele.

Ao subir o `iced`, refazer a partir do `iced_winit` novo e reaplicar o patch
(`patch -p2 < ANDROID.patch` dentro de uma cópia da versão original).

# Percussion Live V1.0
Protótipo funcional de acompanhamento manual. Sons sintetizados localmente; não contém samples reais.

## Windows / Android
Instale Node.js 22+, Android Studio e JDK 21. Extraia o ZIP, abra o terminal na pasta e execute:

```
npm install
npm run dev
```

Abra o endereço indicado pelo Vite para testar o áudio. Para Android:

```
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

No Android Studio, aguarde a sincronização Gradle e use Build > Generate App Bundles or APKs > Generate APKs (ou execute em um celular conectado). Para atualizar, execute npm run build e npx cap sync android novamente. Não execute cap add android novamente.

## Uso
8 ritmos, 9 instrumentos sintetizados, BPM, Tap Tempo, mixer, 4 variações, editor local, intro, virada de compasso completo e finalização. Em 6/8 o BPM representa colcheias. Mudança de estilo exige parar. Pedal HID: espaço, F, N, E. O mapeamento depende do pedal.

## Limitações
Não inclui APK compilado, samples reais, detecção de violão, MIDI, looper, repertório, áudio em segundo plano ou viradas curtas. O áudio é agendado pelo relógio AudioContext com janela antecipada; temporizador apenas abastece a fila. A precisão, latência e funcionamento offline do APK precisam ser testados em aparelho real. O pacote Android inclui os arquivos locais após a compilação. Não há service worker para a versão web.

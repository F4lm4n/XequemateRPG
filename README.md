# Xeque-Mate RPG — projeto para gerar o APK

Jogo de cartas + xadrez + RPG com armas, 10 estágios, progresso salvo no aparelho.

## Gerar o APK sem instalar nada
1. Crie um repositório no GitHub e envie o conteúdo desta pasta (inclusive `.github`).
2. Aba **Actions** → **Compilar APK** → **Run workflow**.
3. Em ~5 min baixe `app-debug.apk` em **Artifacts** e instale no Android (permita fontes desconhecidas).

## No seu computador
Android Studio: abra a pasta `android` → Build → Build APK(s).
Ou: `gradle -p android assembleDebug` (Gradle 8.7, JDK 17, Android SDK).

## Testar rápido
Abra `android/app/src/main/assets/index.html` no navegador do celular ou do PC.

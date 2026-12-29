# EquipShare Mobile

Aplicativo mobile do EquipShare, feito em Flutter para Android e iOS.

- Projeto: `equipshare_mobile`
- Identificador do app: `com.equipshare.app`

## Pré-requisitos

- [Flutter](https://docs.flutter.dev/get-started/install) no canal stable, com Dart 3.13.2 ou superior (o Dart já vem com o Flutter)
- **Android:** Android Studio com o Android SDK e um emulador ou dispositivo físico
- **iOS:** macOS com Xcode

Para conferir o ambiente:

```bash
flutter doctor
```

## Como executar

Na raiz do repositório:

```bash
flutter pub get
flutter devices
flutter run
```

Com mais de um dispositivo conectado, escolha um pelo ID mostrado em `flutter devices`:

```bash
flutter run -d <id-do-dispositivo>
```

## Análise estática

```bash
flutter analyze
```

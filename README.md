# Femboy After Dark

Novela visual romántica para Android, creada con HTML/CSS/JavaScript y empaquetada con Capacitor 7.

## Contenido
- Tres rutas narrativas: Nico (21), Ren (24) y Alex (23).
- Decisiones y finales alternativos.
- Guardado local del progreso.
- Interfaz adaptable a pantallas táctiles.
- Personajes ficticios adultos y contenido romántico/sugerente no gráfico.

## Compilar
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

## APK automático
Cada push a `main` ejecuta GitHub Actions y publica el APK como pre-release en GitHub Releases.

## Privacidad
El progreso se almacena localmente en el dispositivo mediante localStorage. No se envían datos a servidores.

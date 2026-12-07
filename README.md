# AR Tablero (PWA de realidad aumentada para tableros eléctricos)

## Publicar en GitHub Pages
1. Crea un repositorio en GitHub (ej. `ar-tablero`) y sube TODO el contenido de esta carpeta a la raíz.
2. Settings → Pages → Branch: `main`, carpeta `/ (root)` → Save.
3. En 1-2 minutos tendrás `https://TU-USUARIO.github.io/ar-tablero/` (HTTPS, necesario para la cámara).
4. Ábrelo en Chrome del celular → menú ⋮ → "Instalar aplicación".

## Uso
1. **Nuevo tablero**: foto de frente, nítida, luz pareja, sin flash ni reflejos. La app compila la imagen objetivo en el celular (1-2 min).
2. **Marcar componentes**: toca la foto sobre cada componente; llena nombre, tipo, modelo, enlaces. "Detectar con IA" (opcional, clave Gemini gratis de Google AI Studio) los propone en naranja = verificar.
3. **Escanear**: apunta al tablero real a 40-80 cm, de frente. Toca una etiqueta para ver la ficha, el manual y preguntar a la IA.
4. **Informe**: imprime o guarda en PDF.

## Importante
- No se pudo probar la cámara ni MindAR al crear este código: la primera prueba es en tu celular. Si falla, abre Chrome → inspeccionar (en PC con el celular conectado) o cuéntame el error.
- La clave Gemini se guarda solo en tu celular. Si da "modelo no disponible", cambia el nombre del modelo en `gem()` dentro de index.html.
- Parámetros: A-Frame 1.5.0, MindAR 1.2.5, foto máx. 1000 px (JPEG 85 %).

## Novedades
- Flujo en 4 pasos: Foto → IA detecta (automática si ya pegaste tu clave) → Revisar → Escanear.
- Botones "Marcar todo verificado" y "Siguiente sin verificar", con contador de verificados.
- Exportar e importar copia (archivo .json) para pasar tableros a otro celular o respaldarlos.

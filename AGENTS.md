# Ejecución del Proyecto

* **Runtime:** Node.js 26
* **Administrador de versiones:** pnpm, a partir de pnpm 12 no es necesario fnm ni nvm
* **Manejador de paquetes:** pnpm
* **Archivo de bloqueo:** pnpm-lock.yaml

# Reglas Obligatorias
* Para maquetar siempre dar prioridad a usar Tailwind, solamente en casos especiales de que exista algo que no se pueda maquetar con Tailwind entonces usar CSS modules

* En caso de que sea necesario usar CSS, entonces usar:
   * CSS usar Media Query Range Syntax
   * CSS Nesting

* Para tema oscuro y claro usar prefijo dark: de Tailwind

* Siempre usar import alias de tsconfig.json con ruta absoluta, está prohibido importar con ruta relativa

* Usar etiquetas HTML semánticas

* Todas las constantes usan UPPER_SNAKE_CASE

## Buenas Practicas de TypeScript
* Usar strict type checking

* Preferir la inferencia de tipos cuando el tipo sea obvio

* Prohibido el tipo `any`; usa `unknown` cuando el tipo sea incierto

* Preferir `interface` para definir tipos de objeto literal y arrays de objetos

* Usar `Record` para objetos literales dinámicos

* Usar `type` para tipos primitivos, literales o uniones

## Playwright CLI
- Usar la skill `.claude\skills\playwright-cli\SKILL.md` para entender el funcionamiento de `playwright-cli`

* **SIEMPRE**, después de realizar cualquier modificación solicitada, usar `playwright-cli` para probar y verificar el resultado, especialmente cualquier cambio de maquetación o funcionalidad.

* Usar `playwright-cli screenshot` para obtener capturas de pantalla y probar cambios de maquetación o funcionalidad.

## Preguntar
Implementar directamente las modificaciones triviales. Si detectas ambigüedades, contradicciones o errores, preguntar antes de modificar usando la [skill `question-me`](.claude/skills/question-me/SKILL.md).

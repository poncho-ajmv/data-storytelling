# Data Storytelling

*[Read in English](README.md)*

**Una guía práctica y basada en evidencia para encontrar hallazgos importantes y comunicar datos con claridad.**

Este repositorio contiene dos ediciones completas, una por idioma, de la misma versión 2.0 de la skill. Elegí el idioma con el que querés trabajar e instalá solo esa edición.

## Elegir una edición

| Edición | Carpeta de la skill | ID de la skill | Idioma |
|---|---|---|---|
| English | `skills/data-storytelling/` | `data-storytelling` | Inglés |
| Español | `skills/storytelling-con-datos/` | `storytelling-con-datos` | Español |

Cada carpeta contiene su propio `SKILL.md`, `references/`, `CHANGELOG.md` y un README en su idioma. Las dos ediciones son paquetes completos de Agent Skills; sus instrucciones y referencias no se mezclan.

## Qué hace la skill

La skill ayuda a un agente a identificar qué hallazgos importan, conectar la evidencia con una narrativa clara, adaptar el mensaje a su audiencia y comunicar los datos de una forma que facilite entender y decidir con información. Ajusta el flujo de trabajo a cada pedido y distingue la evidencia de la interpretación y de la recomendación.

Las dos ediciones tienen el mismo alcance de la versión 2.0. La edición en inglés es para quienes prefieren trabajar con la skill en inglés; la edición en español conserva la versión final en ese idioma. Cada una incluye el núcleo metodológico, su material complementario, 17 módulos de referencia y la trazabilidad de las fuentes.

## Instalar una edición

Instalá la carpeta del idioma que quieras. Mantené juntos su `SKILL.md` y su directorio `references/`.

### Instalación en un proyecto

Desde la raíz del proyecto donde querés usar la skill, copiá una carpeta o las dos:

**Codex u OpenCode**

```bash
mkdir -p .agents/skills
cp -R /ruta/a/data-storytelling/skills/storytelling-con-datos .agents/skills/storytelling-con-datos
# O instalá la edición en inglés:
cp -R /ruta/a/data-storytelling/skills/data-storytelling .agents/skills/data-storytelling
```

**Claude Code**

```bash
mkdir -p .claude/skills
cp -R /ruta/a/data-storytelling/skills/storytelling-con-datos .claude/skills/storytelling-con-datos
# O instalá la edición en inglés:
cp -R /ruta/a/data-storytelling/skills/data-storytelling .claude/skills/data-storytelling
```

Reemplazá `/ruta/a/data-storytelling` por la ubicación donde clonaste o extrajiste este repositorio. En Windows, usá PowerShell:

```powershell
New-Item -ItemType Directory -Force .agents\skills | Out-Null
Copy-Item .\skills\storytelling-con-datos -Destination .\.agents\skills -Recurse
```

Usá `.claude\skills` en lugar de `.agents\skills` para una instalación de Claude Code a nivel de proyecto. Para instalar los dos idiomas, copiá las dos carpetas. OpenCode encuentra skills tanto en `.agents/skills/` como en `.claude/skills/`.

### Instalación personal

Usá el directorio personal de skills de tu agente: Codex `~/.agents/skills/`, Claude Code `~/.claude/skills/` u OpenCode `~/.config/opencode/skills/`. Copiá ahí la carpeta de la skill elegida. Si no aparece, recargá o reiniciá el agente como recomienda su documentación.

## Invocar una skill

- **Codex:** `$data-storytelling` o `$storytelling-con-datos`
- **Claude Code:** `/data-storytelling` o `/storytelling-con-datos`
- **OpenCode:** `@data-storytelling` o `@storytelling-con-datos`

Podés instalar cualquiera de las dos ediciones por separado o las dos juntas. Sus ID son distintos, así que pueden convivir.

## Fuentes y atribución

Los paquetes en inglés y en español documentan sus fuentes y la ubicación de las páginas en sus archivos `references/17-sources-and-traceability.md` y `references/17-fuentes-y-trazabilidad.md`. Esos archivos distinguen los conceptos atribuidos a sus fuentes de las adaptaciones operativas originales. Ninguna edición contiene transcripciones completas de libros ni figuras originales, y este repositorio no es un producto oficial de los autores ni de las editoriales.

Los paquetes v2.0 son reconstrucciones consolidadas; el ZIP original de la v1.0 no estaba disponible durante la consolidación, así que no se afirma que cada archivo de la v1 se haya conservado byte por byte.

## Compatibilidad y licencia

Las dos ediciones usan el formato abierto `SKILL.md` e incluyen sus referencias de apoyo. Las ubicaciones de instalación siguen las convenciones documentadas de Codex, Claude Code, OpenCode y las herramientas compatibles con Agent Skills. El comportamiento no se probó en todas las versiones ni configuraciones de cada agente.

Este repositorio no declara una licencia de reutilización. Acordá los términos de licencia antes de ofrecer su reutilización o aceptar contribuciones públicas.

## Documentación de las plataformas

- [Especificación de Agent Skills](https://agentskills.io/specification)
- [Skills de Codex](https://learn.chatgpt.com/docs/build-skills)
- [Skills de Claude Code](https://code.claude.com/docs/en/skills)
- [Skills de OpenCode](https://opencode.ai/docs/skills/)
- [Guía de README de GitHub](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

# oss-release-auditor
OSS Release Auditor

**A read-only Python CLI and portable Agent Skill that checks visible release-readiness evidence in small open-source repositories.** Reports are available in English, Spanish, and Simplified Chinese.

> **Status: early prototype (0.1.0).** This project checks for files and simple text patterns. It does not execute the repository being reviewed, verify test results, judge whether a license is legally suitable, or certify that a project is ready to release. Review every finding yourself.

## English

### What it checks

- A project overview such as `README.md`
- A license file
- Contribution instructions
- A changelog or release notes
- Files with common test filename patterns
- Common continuous-integration configuration files
- A version field in a few common package manifests
- A security policy and code of conduct

Each finding is `present` or `missing` and lists the file paths that support it. `present` means that a recognizable file or text pattern was found; it does not mean that the material is complete, correct, or effective.

### Requirements and installation

- Python 3.10 or newer
- No runtime dependencies

From this repository's root:

```sh
python -m pip install .
```

### Usage

```sh
oss-release-auditor /path/to/repository --language en
oss-release-auditor /path/to/repository --language es --format markdown --output report.md
oss-release-auditor /path/to/repository --language zh --format json
```

Supported report languages: `en`, `es`, and `zh`. Supported formats: `markdown` and `json`. If no repository path is supplied, the current directory is inspected.

### Agent Skill

The portable Skill is in [`skills/oss-release-auditor`](skills/oss-release-auditor/). It is intended for Claude Code and other Agent Skills hosts that can run a local shell and have the companion CLI installed. Read its `SKILL.md` before using it. The Skill is an assistant workflow; the Python CLI performs the actual deterministic file checks.

### Safety and limits

- The scanner reads repository paths and selected text files only.
- It never imports, builds, installs, or runs code from the repository being audited.
- It does not contact a network or modify the audited repository.
- A detected CI file does not mean CI passed. A detected test file does not mean tests pass.
- A detected `LICENSE` file does not prove that the license is OSI-approved or that the project has rights to use it.
- This is a checklist aid, not a security, legal, or release-readiness certification.

### Current limitations

The checks are intentionally small and based on familiar filenames and manifest patterns. They may miss valid files with unusual names, and they may find files that are empty or incomplete. Automated tests and CI for this project itself are not included in this initial prototype.

## Español

### Qué revisa

- Una descripción del proyecto, como `README.md`
- Un archivo de licencia
- Instrucciones para contribuir
- Un historial de cambios o notas de versión
- Archivos con patrones de nombre comunes para pruebas
- Archivos comunes de configuración de integración continua
- Un campo de versión en algunos manifiestos de paquetes conocidos
- Una política de seguridad y un código de conducta

Cada hallazgo aparece como `presente` o `faltante` e incluye las rutas que lo respaldan. `Presente` solo significa que se encontró un archivo o patrón reconocible; no significa que el contenido esté completo, sea correcto o funcione.

### Requisitos e instalación

- Python 3.10 o posterior
- Sin dependencias de ejecución

Desde la raíz de este repositorio:

```sh
python -m pip install .
```

### Uso

```sh
oss-release-auditor /ruta/al/repositorio --language es
oss-release-auditor /ruta/al/repositorio --language en --format markdown --output informe.md
oss-release-auditor /ruta/al/repositorio --language zh --format json
```

Idiomas disponibles: `en`, `es` y `zh`. Formatos disponibles: `markdown` y `json`. Si no indicas una ruta, se revisa la carpeta actual.

### Agent Skill

La Skill portable está en [`skills/oss-release-auditor`](skills/oss-release-auditor/). Está pensada para Claude Code y otros entornos Agent Skills con acceso a una terminal local y con la CLI complementaria instalada. Lee su archivo `SKILL.md` antes de usarla. La Skill guía al asistente; la CLI de Python realiza las comprobaciones deterministas de archivos.

### Seguridad y límites

- El analizador solo lee rutas del repositorio y ciertos archivos de texto.
- Nunca importa, compila, instala ni ejecuta código del repositorio revisado.
- No accede a la red ni modifica el repositorio analizado.
- Encontrar un archivo de CI no significa que CI haya pasado. Encontrar pruebas no significa que pasen.
- Encontrar un archivo `LICENSE` no demuestra que la licencia esté aprobada por OSI ni que el proyecto tenga derechos para usarla.
- Es una ayuda de checklist, no una certificación de seguridad, legalidad o preparación para publicar.

### Límites actuales

Las comprobaciones son deliberadamente pequeñas y se basan en nombres de archivos y patrones comunes de manifiestos. Podría no detectar archivos válidos con nombres poco habituales y podría encontrar archivos vacíos o incompletos. Este prototipo inicial aún no incluye pruebas automatizadas ni CI para sí mismo.

## 简体中文

### 检查内容

- 项目概览文件，例如 `README.md`
- 许可证文件
- 贡献指南
- 更新日志或发布说明
- 符合常见测试文件命名模式的文件
- 常见持续集成配置文件
- 若干常见软件包清单中的版本字段
- 安全政策和行为准则

每项结果为 `已发现` 或 `未发现`，并列出支持该结果的文件路径。`已发现` 仅表示找到了可识别的文件或文本模式，不代表内容完整、正确或有效。

### 要求与安装

- Python 3.10 或更高版本
- 无运行时依赖

在本代码库根目录运行：

```sh
python -m pip install .
```

### 使用方法

```sh
oss-release-auditor /path/to/repository --language zh
oss-release-auditor /path/to/repository --language en --format markdown --output report.md
oss-release-auditor /path/to/repository --language es --format json
```

报告语言：`en`、`es`、`zh`。报告格式：`markdown`、`json`。如果未提供代码库路径，则检查当前目录。

### Agent Skill

可移植的 Skill 位于 [`skills/oss-release-auditor`](skills/oss-release-auditor/)。它面向 Claude Code 及其他能够使用本地 shell、并已安装配套 CLI 的 Agent Skills 环境。使用前请阅读 `SKILL.md`。Skill 负责指导助手，Python CLI 负责执行确定性的文件检查。

### 安全与限制

- 扫描器只读取代码库路径和选定的文本文件。
- 它不会导入、构建、安装或运行被检查代码库中的代码。
- 它不会联网，也不会修改被检查的代码库。
- 找到 CI 配置不代表 CI 已通过；找到测试文件也不代表测试已通过。
- 找到 `LICENSE` 文件不代表许可证已获 OSI 批准，也不代表项目有权使用该许可证。
- 这是清单辅助工具，不是安全、法律或发布就绪认证。

### 当前限制

检查逻辑刻意保持简单，依赖常见文件名和清单文本模式。它可能漏掉采用特殊名称的有效文件，也可能找到空文件或不完整文件。这个初始原型尚未包含自动化测试或自身 CI。

## License

MIT. See [`LICENSE`](LICENSE).

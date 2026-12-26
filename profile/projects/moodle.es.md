<!--
  GENERATED FILE — DO NOT EDIT.
  Rendered from profile/data/content.json + the GitHub API by
  profile-generator. Last generated: 2026-12-26
-->

<a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-en-off-dark.svg"><img alt="EN" src="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-en-off-light.svg" height="32"></picture></a><a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle.es.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-es-on-dark.svg"><img alt="ES" src="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-es-on-light.svg" height="32"></picture></a>

# Plugins de Moodle

Plugins que añaden funciones a Moodle para docentes, administración e integraciones.

<p><b>17 plugins</b> · Moodle <code>4.0</code> – <code>5.3</code> · <a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle-unpublished.es.md#con-release-en-github"><b>6</b> con release</a> · <a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle-unpublished.es.md#en-desarrollo"><b>4</b> en desarrollo</a></p>

---

<sub>Se instala desde el directorio de plugins de Moodle.</sub>

## Encuentra un plugin

| Plugin | Qué hace | Moodle | PHP | Última |
|:--|:--|:-:|:-:|:-:|
| <a href="#local_autograder"><b>local_autograder</b></a> | Califica automáticamente las actividades completadas que un docente no ha calificado tras la fecha límite | 4.0 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_autograder/releases/tag/v1.3.1-m503">v1.3.1-m503</a> |
| <a href="#local_delegateaccount"><b>local_delegateaccount</b></a> | Moodle local plugin for granting authorised users access to specific accounts through Moodle&#39;s built-in Log… | 4.5 – 5.3 | 8.1+ | <a href="https://github.com/didactika/moodle-local_delegateaccount/releases/tag/v1.3.7-m503">v1.3.7-m503</a> |
| <a href="#local_extendednav"><b>local_extendednav</b></a> | Gestiona todas las navegaciones de Moodle, desde la principal hasta la administración del sitio: añade,… | 4.5 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_extendednav/releases/tag/v2.2.1-m503">v2.2.1-m503</a> |
| <a href="#local_modoverrides"><b>local_modoverrides</b></a> | Excepciones de fechas por usuario y grupo para foros y talleres, con la misma pestaña, formulario y lista que… | 4.5 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_modoverrides/releases/tag/v1.0.0-m503">v1.0.0-m503</a> |
| <a href="#local_servicemanager"><b>local_servicemanager</b></a> | Crea y administra servicios web de Moodle desde esquemas YAML versionados | 4.0 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_servicemanager/releases/tag/v1.2.1-m503">v1.2.1-m503</a> |
| <a href="#mod_smarturl"><b>mod_smarturl</b></a> | Moodle activity module for resources that live at a URL: shows them inside Moodle as cards, embeds or… | 4.5 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-mod_smarturl/releases/tag/v1.0.2-m503">v1.0.2-m503</a> |
| <a href="#report_autograder"><b>report_autograder</b></a> | Informe para revisar qué calificó el plugin local Autograder, qué está pendiente y qué falló, por actividad,… | 4.0 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-report_autograder/releases/tag/v1.3.1-m503">v1.3.1-m503</a> |

## ¿Qué funciona en mi Moodle?

<sub>Una marca indica que esa versión de Moodle está dentro del rango que declara el plugin. Se listan todas las versiones entre la mínima y la máxima.</sub>

| Plugin | 4.0 | 4.1 | 4.2 | 4.3 | 4.4 | 4.5 | 5.0 | 5.1 | 5.2 | 5.3 |
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| <a href="#local_autograder">local_autograder</a> | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| <a href="#local_delegateaccount">local_delegateaccount</a> | · | · | · | · | · | ✅ | ✅ | ✅ | ✅ | ✅ |
| <a href="#local_extendednav">local_extendednav</a> | · | · | · | · | · | ✅ | ✅ | ✅ | ✅ | ✅ |
| <a href="#local_modoverrides">local_modoverrides</a> | · | · | · | · | · | ✅ | ✅ | ✅ | ✅ | ✅ |
| <a href="#local_servicemanager">local_servicemanager</a> | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| <a href="#mod_smarturl">mod_smarturl</a> | · | · | · | · | · | ✅ | ✅ | ✅ | ✅ | ✅ |
| <a href="#report_autograder">report_autograder</a> | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Detalle

### local_autograder

<p><a href="https://moodle.org"><img alt="Moodle 4.0+" src="https://img.shields.io/badge/Moodle-4.0+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_autograder/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_autograder?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Califica automáticamente las actividades completadas que un docente no ha calificado tras la fecha límite.

<p><b>Moodle compatible:</b> <code>4.0</code> · <code>4.1</code> · <code>4.2</code> · <code>4.3</code> · <code>4.4</code> · <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_autograder">GitHub</a> · <a href="https://moodle.org/plugins/local_autograder">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_autograder/releases">Versiones</a></sub>

---

### local_delegateaccount

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.1+" src="https://img.shields.io/badge/PHP-8.1+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_delegateaccount/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_delegateaccount?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Moodle local plugin for granting authorised users access to specific accounts through Moodle&#39;s built-in Log in as workflow.

<p><b>Moodle compatible:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_delegateaccount">GitHub</a> · <a href="https://moodle.org/plugins/local_delegateaccount">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_delegateaccount/releases">Versiones</a></sub>

---

### local_extendednav

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_extendednav/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_extendednav?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Gestiona todas las navegaciones de Moodle, desde la principal hasta la administración del sitio: añade, renombra, reordena u oculta elementos, elige quién los ve y bloquea las páginas de los que no puede ver.

<p><b>Moodle compatible:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_extendednav">GitHub</a> · <a href="https://moodle.org/plugins/local_extendednav">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_extendednav/releases">Versiones</a></sub>

---

### local_modoverrides

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_modoverrides/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_modoverrides?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Excepciones de fechas por usuario y grupo para foros y talleres, con la misma pestaña, formulario y lista que ya tienen los cuestionarios y las tareas.

<p><b>Moodle compatible:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_modoverrides">GitHub</a> · <a href="https://moodle.org/plugins/local_modoverrides">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_modoverrides/releases">Versiones</a></sub>

---

### local_servicemanager

<p><a href="https://moodle.org"><img alt="Moodle 4.0+" src="https://img.shields.io/badge/Moodle-4.0+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_servicemanager/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_servicemanager?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Crea y administra servicios web de Moodle desde esquemas YAML versionados. Genera automáticamente el usuario, el rol, las capacidades, el servicio externo y un token acotado en un solo paso.

<p><b>Moodle compatible:</b> <code>4.0</code> · <code>4.1</code> · <code>4.2</code> · <code>4.3</code> · <code>4.4</code> · <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_servicemanager">GitHub</a> · <a href="https://moodle.org/plugins/local_servicemanager">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_servicemanager/releases">Versiones</a></sub>

---

### mod_smarturl

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-mod_smarturl/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-mod_smarturl?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Moodle activity module for resources that live at a URL: shows them inside Moodle as cards, embeds or viewers, describes them with site-defined fields and builds each learner&#39;s link. Extensible with players, metadata types, catalogues and completion rules.

<p><b>Moodle compatible:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-mod_smarturl">GitHub</a> · <a href="https://moodle.org/plugins/mod_smarturl">Moodle.org</a> · <a href="https://github.com/didactika/moodle-mod_smarturl/releases">Versiones</a></sub>

---

### report_autograder

<p><a href="https://moodle.org"><img alt="Moodle 4.0+" src="https://img.shields.io/badge/Moodle-4.0+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-report_autograder/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-report_autograder?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Informe para revisar qué calificó el plugin local Autograder, qué está pendiente y qué falló, por actividad, curso o sitio.

<p><b>Moodle compatible:</b> <code>4.0</code> · <code>4.1</code> · <code>4.2</code> · <code>4.3</code> · <code>4.4</code> · <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-report_autograder">GitHub</a> · <a href="https://moodle.org/plugins/report_autograder">Moodle.org</a> · <a href="https://github.com/didactika/moodle-report_autograder/releases">Versiones</a></sub>

---

<sub><a href="https://github.com/didactika/.github/blob/main/profile/README.es.md">← Volver al perfil de Didactika</a></sub>

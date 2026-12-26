<!--
  GENERATED FILE — DO NOT EDIT.
  Rendered from profile/data/content.json + the GitHub API by
  profile-generator. Last generated: 2026-12-26
-->

<a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-en-on-dark.svg"><img alt="EN" src="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-en-on-light.svg" height="32"></picture></a><a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle.es.md"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-es-off-dark.svg"><img alt="ES" src="https://raw.githubusercontent.com/didactika/.github/main/profile/assets/tab-es-off-light.svg" height="32"></picture></a>

# Moodle plugins

Plugins that add features to Moodle for teachers, administrators and integrations.

<p><b>17 plugins</b> · Moodle <code>4.0</code> – <code>5.3</code> · <a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle-unpublished.md#released-on-github"><b>6</b> released</a> · <a href="https://github.com/didactika/.github/blob/main/profile/projects/moodle-unpublished.md#in-development"><b>4</b> in development</a></p>

---

<sub>Install it from the Moodle plugins directory.</sub>

## Find a plugin

| Plugin | What it does | Moodle | PHP | Latest |
|:--|:--|:-:|:-:|:-:|
| <a href="#local_autograder"><b>local_autograder</b></a> | Automatically grades completed activities a teacher hasn&#39;t graded after the deadline | 4.0 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_autograder/releases/tag/v1.3.1-m503">v1.3.1-m503</a> |
| <a href="#local_delegateaccount"><b>local_delegateaccount</b></a> | Moodle local plugin for granting authorised users access to specific accounts through Moodle&#39;s built-in Log… | 4.5 – 5.3 | 8.1+ | <a href="https://github.com/didactika/moodle-local_delegateaccount/releases/tag/v1.3.7-m503">v1.3.7-m503</a> |
| <a href="#local_extendednav"><b>local_extendednav</b></a> | Manages every navigation of Moodle, from the primary navigation to the site administration: add, rename,… | 4.5 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_extendednav/releases/tag/v2.2.1-m503">v2.2.1-m503</a> |
| <a href="#local_modoverrides"><b>local_modoverrides</b></a> | User and group date overrides for forums and workshops, with the same tab, form and list that quizzes and… | 4.5 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_modoverrides/releases/tag/v1.0.0-m503">v1.0.0-m503</a> |
| <a href="#local_servicemanager"><b>local_servicemanager</b></a> | Provisions and manages Moodle web services from version-controlled YAML schemas | 4.0 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-local_servicemanager/releases/tag/v1.2.1-m503">v1.2.1-m503</a> |
| <a href="#mod_smarturl"><b>mod_smarturl</b></a> | Moodle activity module for resources that live at a URL: shows them inside Moodle as cards, embeds or… | 4.5 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-mod_smarturl/releases/tag/v1.0.2-m503">v1.0.2-m503</a> |
| <a href="#report_autograder"><b>report_autograder</b></a> | Report to review what the Autograder local plugin graded, what is pending and what failed, per activity,… | 4.0 – 5.3 | 8.3+ | <a href="https://github.com/didactika/moodle-report_autograder/releases/tag/v1.3.1-m503">v1.3.1-m503</a> |

## What runs on my Moodle?

<sub>A tick means that Moodle release is inside the range the plugin declares. Every release between the lowest and the highest is listed.</sub>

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

## Details

### local_autograder

<p><a href="https://moodle.org"><img alt="Moodle 4.0+" src="https://img.shields.io/badge/Moodle-4.0+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_autograder/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_autograder?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Automatically grades completed activities a teacher hasn&#39;t graded after the deadline.

<p><b>Supported Moodle:</b> <code>4.0</code> · <code>4.1</code> · <code>4.2</code> · <code>4.3</code> · <code>4.4</code> · <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_autograder">GitHub</a> · <a href="https://moodle.org/plugins/local_autograder">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_autograder/releases">Releases</a></sub>

---

### local_delegateaccount

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.1+" src="https://img.shields.io/badge/PHP-8.1+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_delegateaccount/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_delegateaccount?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Moodle local plugin for granting authorised users access to specific accounts through Moodle&#39;s built-in Log in as workflow.

<p><b>Supported Moodle:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_delegateaccount">GitHub</a> · <a href="https://moodle.org/plugins/local_delegateaccount">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_delegateaccount/releases">Releases</a></sub>

---

### local_extendednav

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_extendednav/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_extendednav?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Manages every navigation of Moodle, from the primary navigation to the site administration: add, rename, reorder or hide items, choose who sees them and block the pages behind the ones they cannot.

<p><b>Supported Moodle:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_extendednav">GitHub</a> · <a href="https://moodle.org/plugins/local_extendednav">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_extendednav/releases">Releases</a></sub>

---

### local_modoverrides

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_modoverrides/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_modoverrides?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

User and group date overrides for forums and workshops, with the same tab, form and list that quizzes and assignments already have.

<p><b>Supported Moodle:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_modoverrides">GitHub</a> · <a href="https://moodle.org/plugins/local_modoverrides">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_modoverrides/releases">Releases</a></sub>

---

### local_servicemanager

<p><a href="https://moodle.org"><img alt="Moodle 4.0+" src="https://img.shields.io/badge/Moodle-4.0+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-local_servicemanager/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-local_servicemanager?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Provisions and manages Moodle web services from version-controlled YAML schemas. Auto-creates the service user, role, capabilities, external service and scoped token in a single step.

<p><b>Supported Moodle:</b> <code>4.0</code> · <code>4.1</code> · <code>4.2</code> · <code>4.3</code> · <code>4.4</code> · <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-local_servicemanager">GitHub</a> · <a href="https://moodle.org/plugins/local_servicemanager">Moodle.org</a> · <a href="https://github.com/didactika/moodle-local_servicemanager/releases">Releases</a></sub>

---

### mod_smarturl

<p><a href="https://moodle.org"><img alt="Moodle 4.5+" src="https://img.shields.io/badge/Moodle-4.5+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-mod_smarturl/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-mod_smarturl?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Moodle activity module for resources that live at a URL: shows them inside Moodle as cards, embeds or viewers, describes them with site-defined fields and builds each learner&#39;s link. Extensible with players, metadata types, catalogues and completion rules.

<p><b>Supported Moodle:</b> <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-mod_smarturl">GitHub</a> · <a href="https://moodle.org/plugins/mod_smarturl">Moodle.org</a> · <a href="https://github.com/didactika/moodle-mod_smarturl/releases">Releases</a></sub>

---

### report_autograder

<p><a href="https://moodle.org"><img alt="Moodle 4.0+" src="https://img.shields.io/badge/Moodle-4.0+-f98012?style=flat-square&logo=moodle&logoColor=white"></a> <a href="https://www.php.net"><img alt="PHP 8.3+" src="https://img.shields.io/badge/PHP-8.3+-777bb4?style=flat-square&logo=php&logoColor=white"></a> <a href="https://github.com/didactika/moodle-report_autograder/blob/main/LICENSE"><img alt="License GPL v3" src="https://img.shields.io/badge/License-GPL_v3-blue?style=flat-square"></a> <img alt="release" src="https://img.shields.io/github/v/release/didactika/moodle-report_autograder?style=flat-square&color=0d9488&labelColor=1f2328&label=release"></p>

Report to review what the Autograder local plugin graded, what is pending and what failed, per activity, course or site.

<p><b>Supported Moodle:</b> <code>4.0</code> · <code>4.1</code> · <code>4.2</code> · <code>4.3</code> · <code>4.4</code> · <code>4.5</code> · <code>5.0</code> · <code>5.1</code> · <code>5.2</code> · <code>5.3</code></p>

<sub><a href="https://github.com/didactika/moodle-report_autograder">GitHub</a> · <a href="https://moodle.org/plugins/report_autograder">Moodle.org</a> · <a href="https://github.com/didactika/moodle-report_autograder/releases">Releases</a></sub>

---

<sub><a href="https://github.com/didactika">← Back to the Didactika profile</a></sub>

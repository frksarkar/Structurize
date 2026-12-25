# Structurize

**Structurize** is a config-driven Python tool that generates complete project folder and file structures from human-readable templates — `.tree` (indentation-based) or `.json` — so you can scaffold consistent project layouts in seconds.

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org)
[![PyYAML](https://img.shields.io/badge/Config-YAML-6DB33F?style=for-the-badge&logo=yaml&logoColor=white)](https://yaml.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

## Features

- Generate nested folders and files automatically from a single template.
- Supports **`.tree`** templates (space-indented plain text; Unicode tree glyphs like `├──`, `└──` and `│` are tolerated and stripped).
- Supports **`.json`** templates (nested objects and arrays describing folders and files).
- YAML-based configuration for input directory, output directory, indentation, template format and more.
- Inline documentation using a configurable separator (`##`): comments become header comments inside generated files, or a `README.md` inside generated folders.
- Multi-file mode to scaffold several templates in one run, or single-file mode to target one template.
- Validates paths and skips reserved/invalid filenames.
- Progress bars and a clean summary while generating files.
- Small, modular codebase that is easy to extend.

## Repository Structure

```text
Structurize/
├── config/
│   ├── config.yaml            # Generator configuration
│   └── ConfigManager.py       # Loads and normalises YAML config
├── src/
│   ├── main.py                # Entry point — discovers templates and runs the generator
│   ├── core/
│   │   ├── folder_builder.py  # Creates folders, files and documentation headers
│   │   └── template_parser.py # Splits template lines into path + documentation
│   ├── features/
│   │   └── path_converter_from_json.py  # Converts nested JSON to path entries
│   └── utils/
│       ├── file_io.py         # Reads template files
│       ├── path_builder.py    # Resolves indentation into nested paths
│       ├── text_cleaner.py    # Strips tree glyphs and inline comments
│       └── validation.py      # File/folder and filename validation
├── structure/                 # Sample templates (indentation.tree, fullstack-app.tree, student_manage.tree, structure.json)
├── tests/                     # Placeholder for future tests
├── Type.py                    # Shared type aliases and enums
├── requirements.txt
└── README.md
```

## Template Formats

### 1. `.tree` — indentation / ASCII tree

Use **4 spaces per directory level** (configurable through `indent`) and place template files in `structure/`. Tree drawing characters are optional.

```tree
my-app/                        ## Application root
    src/                       ## Source code
        main.py                ## Application entry point
        utils/
            helpers.py
    docs/
    README.md
```

How documentation is written:

- A folder's documentation becomes a `README.md` inside that folder.
- A file's documentation becomes a header comment appropriate to the file extension (for example `#` for Python files or `//` for JS/CSS files).
- The documentation marker is defined by `doc_separator` in `config/config.yaml` and defaults to `##`.

### 2. `.json` — nested structure

In a JSON template, object keys are folders, keys mapped to strings are files (the string is used as the file's documentation), and arrays list files inside the parent folder:

```json
{
  "my-app": {
    "src": {
      "main.py": "Application entry point",
      "utils": ["helpers.py", "validators.py"]
    },
    "README.md": ""
  }
}
```

## Configuration

Edit [`config/config.yaml`](./config/config.yaml):

```yaml
path:
  output_dir: 'output'
  working_dir: 'structure'
  file_path: 'student_manage.tree'   # used when multi_file_mode is false

mode: 'normal'                       # reserved — see note below
multi_file_mode: true
indent: 4
read_file_extension: 'tree'          # tree or json

# Reserved for template variables (not yet wired into the generator)
variables:
  project_name: 'MyApp'
  author: 'Omar Faruk Sarkar'

doc_separator: '##'
```

| Key                         | Description                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------- |
| `path.output_dir`           | Destination folder for generated projects (relative to the project root). Default: `output`     |
| `path.working_dir`          | Folder that contains your templates. Default: `structure`                                       |
| `path.file_path`            | Specific template to use when `multi_file_mode` is `false`                                      |
| `multi_file_mode`           | `true` processes every template matching the extension in `working_dir`; `false` uses `file_path` |
| `indent`                    | Number of spaces that represent one nesting level in `.tree` files                              |
| `read_file_extension`       | Template type to process — `tree` or `json` (the leading dot is added automatically)             |
| `doc_separator`             | Marker separating a path from its inline documentation (default `##`)                          |
| `mode`                      | Reserved for the planned normal / dry-run / verbose modes — generation always runs normally for now |
| `variables`                 | Reserved for planned template variables — currently ignored by the generator                    |

> Paths in the config are resolved relative to the repository root, so the generator can be launched from any working directory.

## Usage

### 1. Create and activate a virtual environment

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add your template(s)

Place one or more `.tree` or `.json` files inside `structure/` (or point `path.working_dir` to another folder).

### 4. Run the generator

```bash
python src/main.py
```

Generated folders and files are written to the `output/` directory (or the `output_dir` you configured), which is ignored by Git.

## How It Works

1. `ConfigManager` loads `config/config.yaml` and resolves working and output paths.
2. `main.py` scans the working directory for files matching `read_file_extension`, respecting `multi_file_mode`.
3. For `.tree` files, `TemplateProcessor` splits each line into a path and inline documentation, `TextCleaner` removes tree glyphs, and `PathBuilder` converts indentation into nested paths.
4. For `.json` files, `JsonToStructure` walks the nested object/array structure and produces equivalent path entries.
5. `Validation` filters unsafe or reserved filenames, then `FolderGenerator` creates the directory tree and files — writing README.md files for documented folders and header comments for documented files.

## Roadmap

- [ ] CLI commands such as `structurize init` and `structurize generate`
- [ ] Dry-run preview and verbose logging modes
- [ ] Template variables (for example `{{project_name}}`)
- [ ] Plugin architecture and feature registry
- [ ] Automated test suite and PyPI package release

## Contributing

Contributions, bug reports and feature ideas are welcome — feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create a branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push the branch (`git push origin feature/your-feature`)
5. Open a pull request

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**Omar Faruk Sarkar** — Full-Stack Engineer

- GitHub: [@frksarkar](https://github.com/frksarkar)
- Portfolio: [frksarkar.com](https://www.frksarkar.com)
- LinkedIn: [frk-sarkar](https://www.linkedin.com/in/frk-sarkar/)
- Email: [frksarkar1@gmail.com](mailto:frksarkar1@gmail.com)

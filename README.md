# README.md Generator

`Release/Generator.ahk` is a Windows AutoHotkey v1 GUI tool that drafts a Markdown README for a selected project folder. It collects the project name, description, installation notes, features, optional links, and license details; scans the folder to build a file structure; and writes `Readme.MD` into that project folder. The scan reads the project's `.gitignore` so ignored files can be omitted from the generated inventory.

The generated template uses neutral prompts for optional author, website, social, and support details. Review the result and replace every prompt with project-specific information before publishing.

## Requirements

Windows and AutoHotkey v1.

## License

See [LICENSE.md](LICENSE.md).
\r\n
# Support

Thanks for using dynfetch, an animated ASCII art fetch tool for Linux.

## Before you ask for help

1. Read the [README](README.md), including its FAQ section.
2. Check the existing issues to see whether your problem has already been reported.
3. Update to the latest version and try again, so you are not reporting a problem that has already been fixed.

## Troubleshooting

### The build fails

- Confirm that the build tools listed in the README are installed.
- Run the build again from a clean checkout and note the first error message, not only the last one.
- Include your distribution, compiler version and the exact command you ran in your report.

### The animation does not display correctly

- Try a different terminal emulator, since terminal support for animation and colour varies.
- Check that your terminal window is large enough for the selected preset.
- Try one of the bundled presets before testing a custom configuration, so you can tell whether the problem is in the preset or in dynfetch itself.

### A custom preset does not load

- Compare your file with a bundled preset in the `presets` directory.
- Check for missing commas, brackets or quotation marks.
- Remove your recent changes one at a time until the preset loads again.

## Reporting a problem

Open an issue and include:

- What you expected to happen.
- What happened instead.
- Steps to reproduce the problem.
- Your operating system, terminal emulator and dynfetch version or commit.
- The full error output, with any private information removed.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to propose a fix or a new preset.

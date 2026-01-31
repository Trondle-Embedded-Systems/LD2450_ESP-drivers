# Contributing to LD2450 ESP32 Human Sensor Driver

Thank you for your interest in contributing to the LD2450 ESP32 Human Sensor Driver! We welcome contributions from the community.

## How to Contribute

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates.

When creating a bug report, please include:

- **Hardware setup:** ESP32 board type, LD2450 sensor version
- **Firmware version:** Check CHANGELOG.md or git log
- **Steps to reproduce:** Detailed steps to recreate the issue
- **Expected behavior:** What you expected to happen
- **Actual behavior:** What actually happened
- **Logs:** Serial output, error messages, or relevant logs
- **Configuration:** Any custom GPIO or configuration settings

Use the bug report template when possible.

### Suggesting Enhancements

We appreciate ideas for improving the project! When suggesting an enhancement:

- **Use a clear title:** Summarize the enhancement in a few words
- **Provide a detailed description:** Explain the feature and why it's useful
- **Consider examples:** Show how the feature would work in practice
- **Use the feature request template:** If available

### Pull Requests

We love pull requests! Here's how to get yours merged:

#### 1. Fork and Clone

```bash
# Fork the repository on GitHub
git clone https://github.com/YOUR_USERNAME/LD2450_ESP-drivers.git
cd LD2450_ESP-drivers
```

#### 2. Create a Branch

```bash
# Create a descriptive branch
git checkout -b feature/your-feature-name
# or for fixes:
git checkout -b fix/issue-description
```

#### 3. Make Changes

- **Write clean code** following existing style
- **Add comments** for complex logic
- **Update documentation** if changing functionality
- **Test thoroughly** on real hardware when possible

#### 4. Commit Changes

```bash
# Stage changes
git add .

# Commit with a clear message
git commit -m "feat: Add support for XYZ sensor mode

- Implement new detection algorithm
- Add configuration option for mode selection
- Update README with usage examples

Fixes #42"
```

**Commit Message Guidelines:**
- Use present tense: "Add feature" not "Added feature"
- Be concise but descriptive
- Reference related issues with `Fixes #42`
- Separate subject from body with blank line
- Limit subject line to 50 characters

#### 5. Push and Create PR

```bash
# Push to your fork
git push origin feature/your-feature-name

# Create Pull Request on GitHub
```

**PR Requirements:**
- Clear title and description
- Reference related issues
- All tests pass (if applicable)
- Documentation updated
- No merge conflicts with upstream

## Coding Standards

### Code Style

- Follow ESP-IDF or Arduino coding conventions (depending on platform)
- Use meaningful variable and function names
- Limit line length to ~100 characters
- Add comments for non-obvious logic

### GPIO Pin Configuration

- Document any new GPIO pins in `gpio-reference-config.yaml`
- Provide pinout diagrams for major board types
- Consider compatibility with common ESP32 boards

## Testing

### Hardware Testing

When possible, test changes on:
- ✅ At least one ESP32 board variant
- ✅ With actual LD2450 sensor
- ✅ Under normal operating conditions

### Simulation Testing

If hardware is unavailable:
- Verify code compiles without warnings
- Check for logic errors
- Review GPIO assignments

## Documentation

When adding or changing features:
- Update `README.md` with usage instructions
- Update `gpio-reference-config.yaml` if pins change
- Add changelog entry to `CHANGELOG.md`
- Comment complex logic in code

## Project Structure

```
LD2450_ESP-drivers/
├── components/           # ESP-IDF components
├── 2a/                # ESP32 Arduino version (if applicable)
├── gpio-reference-config.yaml  # GPIO pin configuration
├── CHANGELOG.md        # Version history
└── README.md           # User documentation
```

## Questions?

Feel free to:
- Open an issue for questions
- Start a GitHub Discussion
- Contact: [nicolas.trondle@gmail.com](mailto:nicolas.trondle@gmail.com)

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

---

Thank you for contributing! 🙏

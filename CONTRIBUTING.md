# Contributing to AgentFlow-Canvas

Thank you for your interest in contributing! This guide will help you get started.

## Development Setup

1. Fork the repository
2. Clone your fork locally
3. Open `index.html` in a browser or use a local server:

```bash
python3 -m http.server 8080
```

## How to Contribute

### Reporting Bugs
- Open an Issue with a clear description of the bug
- Include steps to reproduce, expected vs actual behavior
- Specify browser and OS

### Suggesting Features
- Open an Issue with the feature description
- Explain the use case and expected behavior

### Submitting Changes
1. Create a branch from `main`
2. Make your changes
3. Test in multiple browsers (Chrome, Firefox, Safari, Edge)
4. Submit a Pull Request

### Adding New Node Types
1. Add a new entry to the `NODE_TYPES` object in `index.html`
2. Define inputs, outputs, and properties
3. Test drag-and-drop, connections, and property editing

### Code Style
- Use consistent indentation (2 spaces)
- Add comments for complex logic
- Keep the zero-dependency principle

## Project Structure

```
AgentFlow-Canvas/
├── index.html      # Complete application (single file)
├── README.md       # Documentation
├── LICENSE         # MIT License
├── CONTRIBUTING.md # This file
└── .gitignore      # Git ignore rules
```

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

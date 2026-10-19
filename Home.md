# GTK-OpenRC 🛠️

**A modern GTK+ 3 graphical service manager for OpenRC.**

GTK-OpenRC is an open-source desktop application written in C that makes managing OpenRC services easier through a clean, native GTK interface.

Instead of relying entirely on the terminal, you can inspect services, control their state, explore dependencies, view logs, and manage runlevels from one graphical application.

![GTK-OpenRC Logo](assets/gtk-openrc-logo.png)

---

## ✨ Features

- **Service management** — Start, stop, and restart OpenRC services.
- **Live service status** — View service states with visual indicators.
- **Search and filtering** — Find services quickly.
- **Service details** — Inspect information about individual services.
- **Dependency viewer** — Explore service dependencies.
- **Log viewer** — Inspect available OpenRC logs.
- **Runlevel management** — View and edit service runlevel assignments.
- **System information** — Display useful information collected from `/proc`.
- **Asynchronous operations** — Execute service actions without blocking the interface.
- **Desktop notifications** — Receive feedback about service operations.
- **Custom styling** — Personalize the interface with GTK CSS.
- **Polkit integration** — Support privileged operations through `pkexec`.

*Feature availability and privileged operations depend on the system configuration and the installed application version.*

---

## 📚 Wiki

Welcome to the GTK-OpenRC documentation! Use the pages below to get started.

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Learn about GTK-OpenRC and its requirements. |
| [Installation](Installation) | Build and install GTK-OpenRC from source. |
| [Building from Source](Building-from-Source) | Configure, compile, and test the application. |
| [Usage Guide](Usage-Guide) | Learn how to use the graphical interface. |
| [Service Management](Service-Management) | Start, stop, restart, and inspect services. |
| [Runlevel Management](Runlevel-Management) | Understand service runlevels. |
| [Permissions and Security](Permissions-and-Security) | Learn about root privileges, `pkexec`, and Polkit. |
| [Configuration and Theming](Configuration-and-Theming) | Customize application settings and GTK CSS. |
| [Troubleshooting](Troubleshooting) | Diagnose common build and runtime problems. |
| [Development](Development) | Explore the source code and development workflow. |
| [Contributing](Contributing) | Help improve GTK-OpenRC. |

*These pages can be created as the wiki documentation grows.*

---

## 🚀 Quick Start

### Requirements

- Linux with OpenRC
- GTK 3.24 or newer
- GLib and GIO
- A C compiler
- `pkg-config`
- Autotools
- A graphical display environment

Polkit and `pkexec` are recommended if you want to perform privileged service operations without running the entire application as root.

### Build

Clone the repository:

```bash
git clone git@github.com:Francesco12o/GTK-OpenRC.git
cd GTK-OpenRC
```

Configure and compile:

```bash
./autogen.sh
./configure
make
```

Launch the application:

```bash
./src/gtk-openrc
```

Install system-wide:

```bash
sudo make install
```

See the [Installation](Installation) and [Building from Source](Building-from-Source) pages for additional details.

---

## 🖥️ Designed for OpenRC

GTK-OpenRC is built around the OpenRC service-management system. It is intended for Linux distributions that use OpenRC, including Alpine Linux and Gentoo.

The application provides a graphical frontend for common service-management tasks while keeping the underlying OpenRC tools and system configuration in place.

GTK-OpenRC is **not a replacement for OpenRC**. It is a graphical tool for working with it.

---

## 🧰 Technology Stack

| Component | Technology |
|---|---|
| Programming language | C |
| GUI toolkit | GTK 3 |
| Core libraries | GLib / GIO |
| Service management | OpenRC |
| Build system | Autotools |
| Privilege escalation | Polkit / `pkexec` |
| License | GNU GPL v3 or later |

---

## 🔒 Security

Service-management operations can require elevated privileges.

- Use the intended privilege-escalation mechanism for administrative actions.
- Avoid running the entire graphical application as root unless absolutely necessary.
- Review Polkit policies and system permissions before granting access.
- Remember that starting or stopping system services can affect system stability.

For more information, see [Permissions and Security](Permissions-and-Security).

---

## 🤝 Contributing

Contributions, bug reports, documentation improvements, and feature suggestions are welcome!

Before submitting changes:

1. Read the project documentation.
2. Test your changes on an OpenRC-based system.
3. Check compiler output for warnings.
4. Keep changes focused and consistent with the existing C codebase.
5. Describe your changes clearly in your pull request.

Visit the [GitHub repository](https://github.com/Francesco12o/GTK-OpenRC) to explore the source code and contribute.

---

## 📜 License

GTK-OpenRC is distributed under the **GNU General Public License v3.0 or later (GPL-3.0-or-later)**.

See the `COPYING` file in the repository for the complete license text.

---

<p align="center">
  <strong>GTK-OpenRC</strong><br>
  Making OpenRC service management more accessible through GTK.
</p>
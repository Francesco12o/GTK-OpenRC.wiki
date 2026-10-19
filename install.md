# Installation 🛠️

This guide explains how to build and install GTK-OpenRC from source on a Linux system using OpenRC.

## 📋 Requirements

Before building GTK-OpenRC, make sure you have the following:

- A Linux distribution using OpenRC
- GTK 3.24 or newer
- GLib and GIO development libraries
- GCC or another compatible C compiler
- `pkg-config`
- Autoconf
- Automake
- Libtool, if required by the build configuration
- `make`
- Git

**Optional runtime dependencies:**
- Polkit and `pkexec` for privileged service operations
- A graphical display environment supported by GTK 3

---

## 📥 1. Clone the Repository

Clone the official repository and enter the project directory:

```bash
git clone https://github.com/Francesco12o/GTK-OpenRC.git
cd GTK-OpenRC
```

---

## 🐧 2. Install Build Dependencies

The exact package names depend on your Linux distribution.

### Alpine Linux

Update the package index and install the build tools and GTK development libraries:

```bash
doas apk update
doas apk add git build-base gtk+3.0-dev glib-dev pkgconf autoconf automake libtool
```

If you use `sudo` instead of `doas`, substitute it in the commands above.

For privileged graphical operations, install Polkit if it is not already available:

```bash
doas apk add polkit
```

The availability and configuration of `pkexec` may depend on your Alpine release and installed packages.

### Gentoo Linux

Install the GTK, build, and configuration tools:

```bash
sudo emerge --ask \
  x11-libs/gtk+:3 \
  dev-util/pkgconf \
  sys-devel/autoconf \
  sys-devel/automake \
  sys-devel/libtool
```

For Polkit support:

```bash
sudo emerge --ask sys-auth/polkit
```

### Other Linux Distributions

Install the equivalent development packages for GTK 3, GLib/GIO, a C compiler, `pkg-config`, Autoconf, Automake, Libtool, and GNU Make.

GTK-OpenRC is intended for OpenRC-based systems. Installing its build dependencies alone does not make it compatible with a system that uses a different init system.

---

## ⚙️ 3. Configure the Build

From the project directory, generate the configuration scripts if necessary:

```bash
./autogen.sh
```

If the repository already includes a usable `configure` script, this step may be unnecessary.

Configure the project:

```bash
./configure
```

The configuration step checks whether the required compiler, libraries, and build tools are available.

If configuration fails, read the error message and install the missing dependency before continuing.

---

## 🔨 4. Compile GTK-OpenRC

Build the application:

```bash
make
```

If compilation succeeds, the executable should be available at:

```text
src/gtk-openrc
```

---

## ▶️ 5. Run GTK-OpenRC

You can launch the application directly from the project directory:

```bash
./src/gtk-openrc
```

A graphical session is required to display the GTK interface.

**Important:** Run the application as your regular user. Use the configured privilege-escalation mechanism for administrative service actions rather than running the entire GUI as root.

---

## 📦 6. Install GTK-OpenRC System-Wide

To install the application using the configured installation paths:

```bash
sudo make install
```

On Alpine systems using `doas`:

```bash
doas make install
```

Depending on the configuration, installation may place the executable under `/usr/local/bin` and install supporting desktop files or assets.

If you receive a `Permission denied` error, ensure the installation command has the necessary privileges.

---

## 🧪 7. Verify the Installation

After installation, try launching the application:

```bash
gtk-openrc
```

If the command is not found, check whether the installation directory is included in your `PATH`:

```bash
command -v gtk-openrc
```

You can also run the executable directly from the build directory:

```bash
./src/gtk-openrc
```

---

## 🧹 Uninstalling

If the project provides an uninstall target, you can try:

```bash
sudo make uninstall
```

Or, on Alpine:

```bash
doas make uninstall
```

This target may not be available in every build configuration. Check the Makefile before relying on it.

---

## 🛠️ Troubleshooting

### GTK development libraries are missing

Install the GTK 3 and GLib/GIO development packages for your distribution, then rerun:

```bash
./configure
make
```

### `configure` does not exist

If the project contains `autogen.sh`, run:

```bash
./autogen.sh
```

### Permission denied during installation

Use the appropriate privilege-escalation command:

```bash
doas make install
```

### The application does not open

Check that you are running it in a graphical session and inspect terminal output:

```bash
./src/gtk-openrc
```

### Service actions fail

Check that OpenRC is installed and functioning, and verify the configuration of Polkit and `pkexec` if the application uses them for privileged operations.

---

## 📚 Next Steps

- [Home](Home)
- [Getting Started](Getting-Started)
- [Usage Guide](Usage-Guide)
- [Permissions and Security](Permissions-and-Security)
- [Troubleshooting](Troubleshooting)

---

**GTK-OpenRC** — A graphical way to manage OpenRC services on Linux.
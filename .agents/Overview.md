# Architectural Specification and Implementation Strategy for macOS Workstation Provisioning

## 1. Executive Summary

The provisioning of a developer workstation has evolved from a
collection of ad-hoc shell scripts into a rigorous discipline of
Infrastructure as Code (IaC). As operating systems like macOS enforce
stricter security models through System Integrity Protection (SIP),
sandboxing, and read-only system volumes, the methodologies for managing
user configuration files—commonly known as "dotfiles"—must adapt to
maintain functionality and reproducibility. This report provides an
exhaustive analysis of the architecture required to establish a modern,
scalable, and declarative dotfiles repository.

The primary objective is to engineer a greenfield repository named
dotfiles that automates the deployment of a specific high-performance
toolchain—Homebrew, SDKMAN, NVM, Pipenv, and Colima—alongside a curated
suite of applications including Xcode, Chrome, 1Password, and IntelliJ.
A central requirement is the alignment with the architectural style of
the nicknisi/dotfiles repository, which favors a bespoke CLI wrapper
(dot command) over generic package managers, recently pivoting to GNU
Stow for symlink management.

This analysis concludes that while package installation can be fully
automated via Homebrew Bundles, the configuration of sandboxed
applications (such as Magnet and Chrome) requires hybrid strategies
involving defaults scripting and manual synchronization steps.
Furthermore, the integration of 1Password CLI (op) fundamentally shifts
the security posture of the environment, moving secrets from the
filesystem to encrypted, non-exportable enclaves. The following report
details the theoretical underpinnings, technical implementation paths,
and strategic recommendations for building this system, ensuring a
balance between automation, security, and maintainability.

## 2. Theoretical Framework of Workstation Provisioning

The management of a developer environment is fundamentally a problem of
state management. The "state" of a machine is defined by the installed
binaries, the configuration files (dotfiles) that govern their behavior,
and the ephemeral data that accumulates over time. To achieve a
reproducible setup, one must treat the workstation not as a "pet"
(unique, manually tended) but as "cattle" (replaceable, automated), a
concept borrowed from cloud infrastructure management.

### 2.1 The Evolution from Imperative to Declarative Systems

Historically, dotfile management was imperative. Developers wrote shell
scripts (install.sh) that executed a sequence of commands: "install
this, then move that, then link this." This approach is inherently
brittle. If a script fails halfway through, the system is left in an
inconsistent state. Furthermore, imperative scripts are rarely
idempotent; running them twice might duplicate configurations or cause
errors.<sup>1</sup>

The modern standard, and the one observed in the nicknisi reference
architecture, is declarative. In a declarative system, the developer
defines the *desired state* (e.g., "Files A, B, and C should exist in
\`$HOME` and point to the repo"), and a state engine ensures the
filesystem matches this description.

### 2.2 The Symlink Farm Paradigm

The most prevalent mechanism for mapping a version-controlled repository
to the operating system’s expected file paths is the "symlink farm."
Tools like GNU Stow, which the reference repository recently adopted
<sup>2</sup>, operate on this principle.

**GNU Stow Analysis:**

Stow was originally designed to manage software installations in
/usr/local, keeping binaries in separate directories while symlinking
them into a common bin folder. In the context of dotfiles, it allows the
repository to be organized by topic or package (e.g., a git folder, a
zsh folder) rather than mirroring the home directory structure flatly.

- **Mechanism:** When `stow zsh is executed`, the tool calculates the
  relative path from the `stow directory to the target directory `(usually
  \`$HOME`). It then creates symbolic links for every file within the zsh
  package, replicating the directory structure if necessary.

- **Benefits over Copying:** Symlinks ensure that the "source of truth"
  remains in the Git repository. Any edit made to `~/.zshrc` is
  immediately reflected in the repo, ready to be committed. This
  eliminates the "drift" that occurs when files are copied.<sup>1</sup>

- **Conflict Resolution:** Stow provides built-in safety mechanisms. It
  will refuse to overwrite an existing file that is not a symlink,
  forcing the user to consciously resolve conflicts (usually by deleting
  the existing default config) before linking the managed
  version.<sup>4</sup>

| **Feature** | **GNU Stow** | **Shell Script (ln -s)** | **Bare Git Repo** | **Chezmoi** |
|----|----|----|----|----|
| **State Management** | Declarative | Imperative | Native Git | Template-based |
| **Conflict Handling** | Aborts/Warns | Overwrites (usually) | Git Conflicts | Diff Logic |
| **Templating** | No | Manual via sed | No | Yes (Go templates) |
| **Secret Management** | External | External | External | Built-in |
| **Performance** | Instant | Linear Scan | Git Speed | Compiled Binary |

### 2.3 The "Dot" Command Abstraction

A distinctive feature of the nicknisi architecture is the abstraction of
underlying tools behind a unified CLI, typically named dot. This wrapper
script serves several architectural purposes:

1.  **Interface Stabilization:** The underlying tools (brew, stow, git)
    may change flags or syntax over time. The dot command provides a
    consistent API (`dot install`, `dot bootstrap`) that insulates the
    user's muscle memory from these changes.<sup>5</sup>

2.  **Context Injection:** The script can inject environment variables
    (like $DOTFILES path or $XDG_CONFIG_HOME) ensuring that all
    subprocesses operate with a consistent worldview.<sup>5</sup>

3.  **Visual Feedback:** It standardizes output logging, error handling,
    and success notifications, often using color codes to indicate
    status, which improves the developer experience during long-running
    install processes.<sup>5</sup>

## 3. System Bootstrapping and Dependency Resolution

The "Bootstrap Paradox" is the first challenge in any automation
project: how does one automate the installation of tools required to run
the automation? On a fresh macOS installation, strictly speaking,
*nothing* is available—not even git.

### 3.1 The Primordial Dependency: Xcode Command Line Tools

The Xcode Command Line Tools (CLT) are the bedrock of the macOS
developer environment. They provide the BSD subsystem utilities (make,
gcc, git, svn) that package managers like Homebrew rely upon.

**Installation Strategy:**

While full automation (zero-touch) is theoretically possible via complex
scripts that manipulate temporary system flags
(/tmp/.com.apple.dt.CommandLineTools.installondemand.in-progress) 6,
this approach is fragile and often breaks between macOS versions. The
professional recommendation is to accept a single manual step:

1.  **Trigger:** Execute `xcode-select --install` in the terminal.

2.  **Interaction:** The user must click "Install" and agree to the
    license in the GUI popup.

3.  **Verification:** The bootstrap script should loop, checking
    `xcode-select -p` until a valid path is returned, ensuring the script
    blocks until the user completes the installation.<sup>7</sup>

### 3.2 The Package Manager: Homebrew

Homebrew is the de facto package manager for macOS. Its installation
script is written in Ruby and Bash and is fetched via curl.

**Security Considerations:**

The standard install command pipes a script from GitHub directly into
bash. In a high-security context, the bootstrap script should inspect
the SHA checksum of the installer before execution. However, for
personal dotfiles, the standard curl \| bash is generally accepted risk.

- **Path Management:** On Apple Silicon (M1/M2/M3), Homebrew installs to
  /opt/homebrew, whereas on Intel Macs, it lived in /usr/local. The
  bootstrap script must dynamically detect the architecture (uname -m)
  and add the correct binary path to the shell profile (.zprofile or
  .zshrc) immediately, so subsequent commands in the same script session
  can find the brew executable.<sup>8</sup>

### 3.3 The Declarative Manifest: Brewfile

Homebrew Bundle allows dependencies to be listed in a Brewfile. This
file is critical for meeting the requirement of installing specific apps
like Xcode, Chrome, and Docker.

**Proposed Brewfile Architecture:**

```ruby
# Taps: Extensions to the default repository  
tap "homebrew/bundle"  
tap "homebrew/services" # For managing background daemons (Colima)  
tap "homebrew/cask-fonts" # For Nerd Fonts  
  
# Binaries: CLI Tools  
brew "git"  
brew "stow" # The core linker  
brew "mas" # Mac App Store CLI  
brew "jq" # JSON processor for scripts  
brew "gh" # GitHub CLI  
brew "zsh" # Modern Zsh (newer than system default)  
brew "starship" # Prompt engine (alternative to custom) or specific
deps for custom prompt  
brew "colima" # Container runtime  
brew "docker" # Docker CLI  
brew "docker-credential-helper"  
  
# Casks: GUI Applications  
cask "google-chrome"  
cask "1password"  
cask "alfred"  
cask "slack"  
cask "intellij-idea" # The IDE  
cask "magnet" # Window manager (Direct download version preferred if
available, else MAS)  
cask "obsidian"  
cask "spotify"  
cask "font-hack-nerd-font" # Required for the 'nicknisi' style prompt
icons  
  
# Mac App Store: Sandboxed Apps  
# Note: User must be signed into App Store for 'mas' to work  
mas "Xcode", id: 497799835  
mas "Magnet", id: 441258766 # If utilizing the App Store version

```

**Complexity with mas:**

The mas tool interacts with the private framework CommerceKit. It cannot
perform the initial login. The bootstrapping documentation must
explicitly state: "Sign in to the Mac App Store manually before running
the install script." Failure to do so will cause the mas portion of the
Brewfile to fail silently or hang.9

### 3.4 Python Isolation and pipenv

The user requests pipenv. It is crucial to define the scope of Python
usage.

- **System Python:** macOS ships with a stripped-down Python 3 that
  should never be used for development.

- **Homebrew Python:** `brew install python provides a managed Python`.

- **Pipenv Installation:** The official recommendation for pipenv is pip
  install --user pipenv to avoid conflicts with system
  packages.<sup>11</sup> However, this requires a working pip.

- **Best Practice:** The bootstrap script should install a base Python
  via Homebrew (`brew install python3`), then use that python to install
  pipenv into the user space. This ensures pipenv itself is decoupled
  from specific project virtual environments.

## 4. Runtime Environment Orchestration

Managing language versions (Node, Java, Python) is notoriously complex
due to conflicting requirements between global tools and local projects.
The requested stack includes nvm, sdkman, and pipenv.

### 4.1 Node.js Version Management (NVM)

NVM is implemented as a shell function that modifies the PATH variable.

- **Installation:** NVM should be installed via its own install script
  (Git clone or curl), *not* Homebrew. The Homebrew formula for NVM is
  notoriously problematic because it requires manual sourcing that often
  breaks the "auto-use" functionality.<sup>12</sup>

- **Performance Impact:** Initializing NVM at shell startup is slow
  (adding 500ms-1s to load time).

- **Lazy Loading Strategy:** To maintain the "snappy" feel of the
  nicknisi setup, the .zshrc should invoke a lazy-load wrapper. This
  wrapper defines placeholder functions for node, npm, and nvm. Only
  when the user types one of these commands does the script source the
  actual nvm.sh.  
```bash
  # Concept for Lazy Load in.zshrc  
  zsh-nvm-lazy-load() {  
  unset -f node npm nvm  
  && \\ "$NVM_DIR/nvm.sh"  
  "$0" "$@"  
  }  
  alias node='zsh-nvm-lazy-load node'  
  alias npm='zsh-nvm-lazy-load npm'

```

- **Zsh Prompt Integration:** The nicknisi prompt displays the Node
  version. If NVM is lazy-loaded, querying nvm current in the prompt
  will trigger the heavy load, negating the optimization. The prompt
  logic must be intelligent: it should parse .nvmrc or package.json
  directly using cat or jq to display the *intended* version without
  actually initializing the NVM runtime environment.<sup>5</sup>

### 4.2 JVM Ecosystem Management (SDKMAN)

SDKMAN is the superior tool for managing the Java ecosystem, including
Gradle, Maven, and Kotlin.

- **Installation:** curl -s "https://get.sdkman.io" \| bash.

- **Non-Interactive Mode:** For the `dot install`er to run without user
  intervention, the ci=true flag must be passed to the installer: curl
  -s "https://get.sdkman.io?ci=true" \| bash. This forces the script to
  accept defaults and suppress prompts.<sup>14</sup>

- **Declarative Config:** SDKMAN does not natively support a global
  "bundle" file like Homebrew. To manage the user's requirement for
  specific versions, the dot script must implement a simple loop reading
  a text file (e.g., config/sdkman/candidates) or include explicit
  commands:  
```bash
  # install/sdk.sh  
  source "$HOME/.sdkman/bin/sdkman-init.sh"  
  sdk install java 21.0.2-tem  
  sdk install gradle 8.5  
  sdk install maven 3.9.6

```

- **Project Integration:** The user should be advised to use sdk env
  init in their projects to generate .sdkmanrc files, which allow for
  directory-scoped auto-switching of Java versions.<sup>15</sup>

## 5. Containerization Infrastructure: Colima

The transition from Docker Desktop to **Colima** represents a shift
toward open-source, headless virtualization. Colima wraps **Lima**
(Linux Machines), which uses QEMU or macOS's native
Virtualization.Framework (vz) to run a Linux kernel containing the
Docker daemon.

### 5.1 Architecture and Installation

- **Components:** colima (the manager), docker (the client CLI), and
  docker-credential-helper (for secure registry login) are all installed
  via Homebrew.

- **Runtime:** Colima defaults to the Docker runtime but can manage
  Kubernetes (k3s) as well. The user requested "Docker/colima," implying
  standard Docker usage.

### 5.2 The Autostart Challenge

Unlike Docker Desktop, Colima does not automatically install a helper to
start on system boot. If the machine reboots, `docker ps` will fail until
the user manually runs `colima start`.

- **Solution: LaunchAgents:** The dotfiles architecture must implement
  persistence via launchd.

- **Implementation Details:**

  1.  Create a property list file:
      ~/Library/LaunchAgents/com.github.abiosoft.colima.plist.

  2.  **Plist Content:** The plist must define the ProgramArguments to
      execute `colima start`. Crucially, it must run in the foreground to
      prevent launchd from thinking the process exited prematurely, or
      use the RunAtLoad key.

  3.  **Environment Variables:** launchd processes do not inherit the
      user's shell PATH. The plist or the wrapper script it calls must
      explicitly set the PATH to include /usr/local/bin and
      /opt/homebrew/bin, otherwise colima will fail to find
      limactl.<sup>16</sup>

  4.  **Automation:** The `dot install`ation script should symlink this
      plist from the repo to ~/Library/LaunchAgents/ and execute
      `launchctl load -w
`      ~/Library/LaunchAgents/com.github.abiosoft.colima.plist.<sup>18</sup>

## 6. Application Configuration and State Management

Configuring CLI tools is straightforward via symlinks. Configuring GUI
applications (Mac Apps) is complex due to sandboxing and proprietary
binary formats.

### 6.1 Magnet (Window Manager)

Magnet's configuration includes keyboard shortcuts and window snapping
behaviors.

- **Storage Location:** As a sandboxed App Store app, its data lives in
  ~/Library/Containers/com.crowdcafe.windowmagnet/Data/Library/Preferences/com.crowdcafe.windowmagnet.plist.<sup>19</sup>

- **Sync Challenge:** Symlinking this file directly is dangerous.
  macOS's preference caching daemon (cfprefsd) often holds preference
  data in memory. Overwriting the file on disk while the app is running
  (or even while the daemon is caching it) will result in the settings
  being ignored or overwritten by the cache on shutdown.<sup>21</sup>

- **Recommended Strategy:**

  1.  **Export:** Create a script bin/export-magnet that uses defaults
      export com.crowdcafe.windowmagnet config/magnet/magnet.plist to
      save the current state to the repo.

  2.  **Import:** Create a script bin/import-magnet that:

      - Kills the Magnet process: `killall Magnet`.

      - Imports the settings: `defaults import com.crowdcafe.windowmagnet
`        config/magnet/magnet.plist.

      - Restarts Magnet: `open -a Magnet`.  
        This `defaults import method is the only reliable way to modify
`        sandboxed preferences programmatically.22

### 6.2 Google Chrome

- **Extensions and Profile:** Chrome stores its user profile in
  ~/Library/Application Support/Google/Chrome. This directory contains
  thousands of files, including IndexedDB databases and local storage.
  It is **not** suitable for Git version control due to size,
  volatility, and security (session tokens).

- **Extensions:** Chrome Extensions cannot be reliably installed via CLI
  flags or config files on macOS. The Brewfile can install the browser,
  but the extensions must sync via **Google Account Sync**.<sup>23</sup>

- **Shortcuts (Apps):** The user mentioned "Chrome Apps" (likely
  Progressive Web Apps installed as standalone windows). These generate
  .app wrappers in ~/Applications/Chrome Apps. These wrappers contain
  hardcoded paths and unique App IDs. Migrating them is fragile.

- **Recommendation:** Do not attempt to manage Chrome's internal state
  via dotfiles. Rely on the browser's built-in cloud sync. For the
  "shortcuts," include a manual checklist or a script that opens the
  URLs, prompting the user to "Install as App".<sup>25</sup>

### 6.3 Alfred

Alfred is designed with synchronization in mind.

- **Mechanism:** Alfred allows the user to set a "Sync Folder" in its
  Advanced preferences.

- **Dotfile Integration:** The repository should contain a directory
  config/alfred/Alfred.alfredpreferences.

- **Bootstrapping:** The first time the user sets up the machine, they
  must manually open Alfred and point the sync setting to
  ~/dotfiles/config/alfred. Once linked, all workflows, themes, and
  snippets are automatically version-controlled.

- **Limitations:** Some absolute paths in workflows (e.g., "Open file at
  /Users/nick/...") will break across machines with different usernames.
  The usage of ~ (tilde) in workflow paths is encouraged.<sup>26</sup>

### 6.4 Obsidian

- **Vault vs. System:** Obsidian stores configuration *per vault* in a
  hidden folder .obsidian. It does not have a global system config file.

- **Conflict:** If the user utilizes **Obsidian Sync** or iCloud to sync
  their notes, the .obsidian folder is synced through that channel.

- **Dotfile Strategy:** If the user wants to manage the Obsidian
  *workspace layout* and *plugins* via dotfiles, they must disable the
  config sync in Obsidian Sync and symlink the .obsidian folder from the
  repo to their Vault. However, this is risky if the Vault location
  changes.

- **Recommendation:** Treat Obsidian config as *content*, not *system
  configuration*. Let the vault sync mechanism (iCloud/Obsidian Sync)
  handle it. Do not symlink it via Stow to avoid sync
  conflicts.<sup>28</sup>

### 6.5 Spotify

Spotify is an Electron-based application with encrypted configuration
files (prefs) that are not user-editable.

- **"Config" Interpretation:** When the user mentions "Spotify config"
  in the context of dotfiles, they likely refer to **control
  integrations**. The nicknisi repo includes scripts to control Spotify
  from the terminal (using AppleScript/JXA) and display the current song
  in the Zsh prompt or tmux status bar.<sup>5</sup>

- **Implementation:** Include bin/spotify-control scripts in the repo
  that utilize osascript -e 'tell application "Spotify" to...'. These
  are safe to version control and provide the desired "configuration" of
  the environment's interaction with the media player.

## 7. Security Architecture: SSH and 1Password

The requirement for **1Password** significantly alters the security
model of the dotfiles. In a traditional setup, SSH keys (id_rsa) might
be manually copied to ~/.ssh. In this modern architecture, private keys
should never touch the disk.

### 7.1 The 1Password SSH Agent

1Password provides a built-in SSH agent that authenticates requests
using the keys stored in the vault.

- **Config:** The dotfiles repo should contain an SSH config file
  (config/ssh/config) symlinked to `~/.ssh/config`.

- **Agent Directives:**  
```ssh
  Host *  
  IdentityAgent "~/Library/Group
  Containers/2BUA8C4S2C.com.1password/t/agent.sock"  
    
  This directive tells the system ssh client to talk to 1Password for
  authentication.

```

- **Key Management:** The public keys can be stored in the repo (e.g.,
  config/ssh/id_ed25519.pub) or fetched dynamically using op
  read.<sup>30</sup>

### 7.2 GitHub Authentication and Signing

- **Authentication:** The gh CLI (GitHub CLI) installed via Brew can
  hook into the system keychain, but utilizing the SSH key from
  1Password is more unified.

- **Commit Signing:** Instead of managing GPG keys (which are
  cumbersome), the user should configure Git to sign commits using the
  SSH key in 1Password.

- **Git Config:**  
```toml
  [gpg]  
  format = ssh  
  [gpg "ssh"]  
  program = "/Applications/1Password.app/Contents/MacOS/op-ssh-sign"  
  [user]  
  signingkey = ssh-ed25519 AAAA...  
    
  This configuration should be part of the global .gitconfig managed by
  Stow.<sup>30</sup>

```

## 8. Shell Environment and the "Nick Nisi" Style

The user explicitly requested the style of nicknisi/dotfiles. This
implies a specific aesthetic and functional setup for the shell.

### 8.1 The Z Shell (Zsh)

macOS uses Zsh by default. The configuration should be modular.

- **Structure:**

  - .zshrc: Main entry point. Sources other files.

  - config/zsh/aliases.zsh: Application specific aliases.

  - config/zsh/exports.zsh: Environment variables (PATH, EDITOR, LANG).

  - config/zsh/functions.zsh: Custom utility functions.

- **Plugin Management:** While nicknisi historically used a manual
  plugin loader (fetching repos into a folder), modern best practice
  suggests a lightweight manager like **Antidote** or **Zap**. However,
  adhering to the "style" request, one should implement a simple loop in
  .zshrc that iterates over a plugins directory and sources
  *.plugin.zsh files.

### 8.2 The Custom Prompt

The nicknisi prompt is a defining feature. It is a "pure" Zsh prompt (no
Starship/Powerlevel10k dependency) that displays:

- **Path:** Current directory (shortened).

- **Git:** Branch, status (dirty/clean), utilizing git status
  --porcelain for speed.

- **Node:** Version (read from package.json or .nvmrc).

- **Status:** A color-coded character indicating the exit code of the
  last command.

- **Implementation:** This requires advanced usage of Zsh's PROMPT_SUBST
  and precmd hooks. The report recommends porting the prompt.zsh file
  from the reference repo, ensuring the Node version check is optimized
  to avoid NVM initialization lag.<sup>5</sup>

## 9. Architectural Blueprint and Implementation Plan

### 9.1 Directory Structure

The repository should adopt the **XDG Base Directory** specification
where possible, while accommodating macOS idiosyncrasies.

```text
dotfiles/
├── bin/ # Executable scripts (added to PATH)
│ ├── dot # Main wrapper CLI
│ ├── magnet-export # Helper for Magnet
│ └── spotify-control # Helper for Spotify
├── config/ # Stowed to ~/.config/
│ ├── alfred/ # Alfred preferences bundle
│ ├── colima/ # Colima templates
│ ├── karabiner/ # Keyboard remapping
│ └── nvim/ # Neovim config
├── home/ # Stowed to $HOME
│ ├──.zshrc
│ ├──.gitconfig
│ ├──.p10k.zsh # If using Powerlevel10k
│ └──.ssh/
│ └── config # SSH Config pointing to 1Password
├── install/ # Installation logic
│ ├── Brewfile
│ ├── bootstrap.sh # Installs Xcode CLT, Homebrew, Stow
│ ├── macos.sh # Sets 'defaults write' preferences
│ └── sdk.sh # Installs SDKMAN candidates
└── README.md
```
### 9.2 The dot Command Logic

The bin/dot script serves as the orchestrator.

- **`dot bootstrap`**:

  1.  Checks `xcode-select -p`. If missing, prompts install.

  2.  Checks brew. If missing, curls installer.

  3.  Runs `brew install `stow gi`t`.

- **`dot install`**:

  1.  Runs `stow -t `\`$HOME` home (Links dotfiles).

  2.  Runs `stow -t `\`$HOME/.config` config (Links XDG configs).

  3.  Runs `brew bundle --file=install/Brewfile.
`
  4.  Runs install/macos.sh to set system preferences.

  5.  Runs install/sdk.sh for Java/Kotlin.

- **`dot update`**:

  1.  `brew update` && `brew upgrade`.

  2.  brew cu (if using buo/cask-upgrade tap) to upgrade Casks.

  3.  `sdk selfupdate` && `sdk update`.

  4.  `omz update` (if using Oh My Zsh).

## 10. Recommendations and Future-Proofing

### 10.1 Strategic Recommendations

1.  **Adopt the "Stow" Pattern:** Reject the legacy install.sh that
    manually copies files. Use GNU Stow for its reversibility and
    cleanliness.

2.  **Separate Secrets:** Do not commit .env files. Use 1Password CLI
    injection (op run -- app) for running commands that need secrets, or
    the 1Password SSH agent for authentication.

3.  **LaunchAgent for Colima:** Do not rely on manual starts. Implement
    the com.github.abiosoft.colima.plist to ensure Docker availability
    on reboot.

4.  **Hybrid Magnet Management:** Use defaults export/import for Magnet
    settings rather than symlinking, as the latter is unreliable with
    sandboxed containers.

5.  **Documentation:** The README.md must explicitly list the "Manual
    Steps" (App Store login, Alfred Sync folder selection) that cannot
    be automated.

### 10.2 Continuous Integration (CI)

To ensure the dotfiles remain valid, implement a GitHub Action workflow.
This workflow can spin up a macOS runner, checkout the repo, and run dot
bootstrap. While it cannot test GUI apps or App Store logins, it can
verify that the shell scripts have valid syntax (shellcheck), that brew
bundle resolves correctly, and that `stow creates links without
`conflicts.

## 11. Project Scoping Questions for the AI Agent

To proceed with generating the specific code and scripts for this
repository, the following questions must be answered to define the
precise scope:

1.  **Zsh Framework Selection:** The nicknisi repo uses a custom prompt
    system. Do you wish to maintain this custom, lightweight approach,
    or would you prefer a standard framework like **Oh My Zsh** or
    **Powerlevel10k** for easier maintainability, even if it deviates
    slightly from the reference style?

2.  **Backup Strategy:** When the `dot install` script encounters an
    existing .zshrc or .gitconfig, should it:

    - Abort and warn?

    - Silently overwrite?

    - Rename the existing file to .zshrc.backup (Non-destructive)?

3.  **1Password Dependency:** Should the bootstrapping process *require*
    1Password? (i.e., Should the script attempt to authenticate with op
    immediately to fetch secrets, or should it degrade gracefully if
    1Password is not yet signed in?)

4.  **Java Version Specificity:** Do you have specific versions of Java
    (e.g., "Java 8 and 17") that must be pinned, or should the script
    always pull the latest LTS?

5.  **Obsidian Sync:** Do you use **Obsidian Sync**, **iCloud**, or
    **Git** to sync your notes? This determines whether the .obsidian
    configuration folder should be ignored by the dotfiles repo to
    prevent sync conflicts.

6.  **Directory Preference:** GNU Stow works best when relative paths
    are simple. Do you consent to the repo living at ~/dotfiles, or do
    you require a custom location like ~/Developer/config/dotfiles?

#### Works cited

1.  Sharing my fast, easy to use and extensible dotfiles manager :
    r/archlinux - Reddit, accessed December 8, 2025,
    [<u>https://www.reddit.com/r/archlinux/comments/1koqyls/sharing_my_fast_easy_to_use_and_extensible/</u>](https://www.reddit.com/r/archlinux/comments/1koqyls/sharing_my_fast_easy_to_use_and_extensible/)

2.  Activity · nicknisi/dotfiles - GitHub, accessed December 8, 2025,
    [<u>https://github.com/nicknisi/dotfiles/activity</u>](https://github.com/nicknisi/dotfiles/activity)

3.  Effortlessly Manage Dotfiles on Unix-based Systems with GNU Stow and
    GitHub - Corti.com, accessed December 8, 2025,
    [<u>https://corti.com/effortlessly-manage-dotfiles-on-unix-with-gnu-stow-and-github/</u>](https://corti.com/effortlessly-manage-dotfiles-on-unix-with-gnu-stow-and-github/)

4.  Best way to manage dotfiles using just Git : r/linux - Reddit,
    accessed December 8, 2025,
    [<u>https://www.reddit.com/r/linux/comments/paldp4/best_way_to_manage_dotfiles_using_just_git/</u>](https://www.reddit.com/r/linux/comments/paldp4/best_way_to_manage_dotfiles_using_just_git/)

5.  nicknisi/dotfiles: vim, zsh, git, homebrew, neovim - my whole
    world - GitHub, accessed December 8, 2025,
    [<u>https://github.com/nicknisi/dotfiles</u>](https://github.com/nicknisi/dotfiles)

6.  Brew Bundle Brewfile Tips - GitHub Gist, accessed December 8, 2025,
    [<u>https://gist.github.com/ChristopherA/a579274536aab36ea9966f301ff14f3f</u>](https://gist.github.com/ChristopherA/a579274536aab36ea9966f301ff14f3f)

7.  Brew Install Xcode, accessed December 8, 2025,
    [<u>https://mac.install.guide/commandlinetools/brew-install</u>](https://mac.install.guide/commandlinetools/brew-install)

8.  Installation - Homebrew Documentation, accessed December 8, 2025,
    [<u>https://docs.brew.sh/Installation</u>](https://docs.brew.sh/Installation)

9.  mas-cli/mas: :package: Mac App Store command-line interface -
    GitHub, accessed December 8, 2025,
    [<u>https://github.com/mas-cli/mas</u>](https://github.com/mas-cli/mas)

10. Using mas with homebrew for a streamlined macOS setup -
    amanhimself.dev, accessed December 8, 2025,
    [<u>https://amanhimself.dev/blog/using-mas-with-homebrew/</u>](https://amanhimself.dev/blog/using-mas-with-homebrew/)

11. Installing Pipenv — pipenv 2025.1.1 documentation - Python Packaging
    Authority, accessed December 8, 2025,
    [<u>https://pipenv.pypa.io/en/latest/installation.html</u>](https://pipenv.pypa.io/en/latest/installation.html)

12. Installing and Using NVM (Node Version Manager) - Hostman, accessed
    December 8, 2025,
    [<u>https://hostman.com/tutorials/installing-and-using-nvm/</u>](https://hostman.com/tutorials/installing-and-using-nvm/)

13. nvm-sh/nvm: Node Version Manager - POSIX-compliant bash script to
    manage multiple active node.js versions - GitHub, accessed December
    8, 2025,
    [<u>https://github.com/nvm-sh/nvm</u>](https://github.com/nvm-sh/nvm)

14. Installation \| SDKMAN! the Software Development Kit Manager,
    accessed December 8, 2025,
    [<u>https://sdkman.io/install/</u>](https://sdkman.io/install/)

15. Usage \| SDKMAN! the Software Development Kit Manager, accessed
    December 8, 2025,
    [<u>https://sdkman.io/usage/</u>](https://sdkman.io/usage/)

16. [How to start Colima automatically on macOS] Instructions for
    starting Colima automatically on macOS similar to Docker Desktop
    #macos #colima #docker - GitHub Gist, accessed December 8, 2025,
    [<u>https://gist.github.com/fardjad/a83c30b9b744b9612d793666f28361a5</u>](https://gist.github.com/fardjad/a83c30b9b744b9612d793666f28361a5)

17. Automatically start Colima on Mac - Chris, from Redfin!, accessed
    December 8, 2025,
    [<u>https://chrisfromredfin.dev/posts/colima-autostart/</u>](https://chrisfromredfin.dev/posts/colima-autostart/)

18. Script management with launchd in Terminal on Mac - Apple Support,
    accessed December 8, 2025,
    [<u>https://support.apple.com/guide/terminal/script-management-with-launchd-apdc6c1077b-5d5d-4d35-9c19-60f2397b2369/mac</u>](https://support.apple.com/guide/terminal/script-management-with-launchd-apdc6c1077b-5d5d-4d35-9c19-60f2397b2369/mac)

19. Window manager for Mac - Magnet, accessed December 8, 2025,
    [<u>https://magnet.crowdcafe.com/faq.html</u>](https://magnet.crowdcafe.com/faq.html)

20. How to find the preferences and file location of an app? :
    r/macapps - Reddit, accessed December 8, 2025,
    [<u>https://www.reddit.com/r/macapps/comments/1dvlrsk/how_to_find_the_preferences_and_file_location_of/</u>](https://www.reddit.com/r/macapps/comments/1dvlrsk/how_to_find_the_preferences_and_file_location_of/)

21. Where are the application preference files location on Mac - Stack
    Overflow, accessed December 8, 2025,
    [<u>https://stackoverflow.com/questions/22956749/where-are-the-application-preference-files-location-on-mac</u>](https://stackoverflow.com/questions/22956749/where-are-the-application-preference-files-location-on-mac)

22. Discovering macOS Settings with PlistWatch - Okta Developer,
    accessed December 8, 2025,
    [<u>https://developer.okta.com/blog/2021/07/19/discover-macos-settings-with-plistwatch</u>](https://developer.okta.com/blog/2021/07/19/discover-macos-settings-with-plistwatch)

23. View and configure apps and extensions - Chrome Enterprise and
    Education Help, accessed December 8, 2025,
    [<u>https://support.google.com/chrome/a/answer/6177447?hl=en</u>](https://support.google.com/chrome/a/answer/6177447?hl=en)

24. How to backup your web browser settings/profiles. - Spaces -
    Fairfield University Wiki, accessed December 8, 2025,
    [<u>https://fairfield-university.atlassian.net/wiki/spaces/ITSKB/pages/784498692/How+to+backup+your+web+browser+settings+profiles.</u>](https://fairfield-university.atlassian.net/wiki/spaces/ITSKB/pages/784498692/How+to+backup+your+web+browser+settings+profiles.)

25. Create application shortcuts in Google Chrome on a Mac \| LACRM
    Blog, accessed December 8, 2025,
    [<u>https://www.lessannoyingcrm.com/blog/create-application-shortcuts-in-google-chrome-on-a-mac</u>](https://www.lessannoyingcrm.com/blog/create-application-shortcuts-in-google-chrome-on-a-mac)

26. Sync your Alfred settings between Macs - Alfred Help and Support,
    accessed December 8, 2025,
    [<u>https://www.alfredapp.com/help/advanced/sync/</u>](https://www.alfredapp.com/help/advanced/sync/)

27. How to safely back up and sync your preferences before upgrading OS
    X - Alfred Blog, accessed December 8, 2025,
    [<u>https://www.alfredapp.com/blog/tips-and-tricks/how-to-back-up-and-sync-before-upgrading-os-x/</u>](https://www.alfredapp.com/blog/tips-and-tricks/how-to-back-up-and-sync-before-upgrading-os-x/)

28. Hidden folders (dotfiles) not showing in File Explorer despite
    "Detect all file types" being enabled - Obsidian Forum, accessed
    December 8, 2025,
    [<u>https://forum.obsidian.md/t/hidden-folders-dotfiles-not-showing-in-file-explorer-despite-detect-all-file-types-being-enabled/106685</u>](https://forum.obsidian.md/t/hidden-folders-dotfiles-not-showing-in-file-explorer-despite-detect-all-file-types-being-enabled/106685)

29. Sync settings and selective syncing - Obsidian Help, accessed
    December 8, 2025,
    [<u>https://help.obsidian.md/sync/settings</u>](https://help.obsidian.md/sync/settings)

30. Manage SSH keys - 1Password Developer, accessed December 8, 2025,
    [<u>https://developer.1password.com/docs/ssh/manage-keys/</u>](https://developer.1password.com/docs/ssh/manage-keys/)

31. 1Password for SSH & Git, accessed December 8, 2025,
    [<u>https://developer.1password.com/docs/ssh/</u>](https://developer.1password.com/docs/ssh/)

# Microsoft 365 Copilot in Luotsi: step by step

Updated 21 December 2026 · Luotsi 0.1.5 · Windows and macOS

Luotsi connects through **Copilot CLI**, a separate command-line program. The Microsoft Copilot desktop app and browser chat do not replace it. GitHub Copilot and Microsoft 365 Copilot share a CLI agent but have separate account entitlements.

**Restricted preview:** Luotsi's setup page and CLI launch path are implemented and tested without a real Microsoft 365 account. Microsoft 365 sign-in, Entra-only account detection and an actual model request through Luotsi still need verification.

## Before you start

**An eligible Microsoft 365 Copilot subscription is required.** This is a paid Microsoft service: the appropriate license must be assigned to your work account. A standard Microsoft 365 subscription, free Copilot chat or installing Copilot CLI does not provide this entitlement. Check the exact subscription and preview eligibility with your administrator before setup; a Copilot subscription alone does not guarantee CLI access or that all usage is included.

The current Microsoft 365 route requires Copilot CLI **1.0.113 or newer** on Windows or macOS, eligible organizational Microsoft 365 Copilot access and Frontier availability. An administrator must enable the Microsoft Copilot Code spending policy, Copilot Frontier and GitHub Copilot access (Frontier). Check the [official account requirements](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli) before starting.

**You or your organization pay the provider's charges.** The spending policy may involve usage-based billing. Luotsi does not include a Copilot subscription, pay for requests or enable administrator settings. No organization or account is preconfigured.

## 1. Install Copilot CLI

Choose **one** installation method. If Luotsi shows an **Install** button for Copilot, you can use it. Otherwise install from your terminal.

### Windows: PowerShell and WinGet

Open **PowerShell** from the Windows Start menu and run:

```powershell
winget install GitHub.Copilot
```

Follow the installer prompts. Close and reopen your terminal and Luotsi after installation so they can detect the updated command path.

### macOS: Homebrew

If Homebrew is already installed, open **Terminal** and run:

```sh
brew install --cask copilot-cli
```

Reopen Terminal and Luotsi afterward. A Luotsi macOS package has not yet been validated for this release.

### Alternative: npm

If you already have Node.js 22 or newer, you can use this instead of WinGet or Homebrew:

```sh
npm install -g @github/copilot
```

See the [official installation guide](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli) for other supported methods. Follow your organization's software installation rules.

If you installed the CLI through Luotsi, use **Open Copilot CLI** in Luotsi. Version 0.1.5 starts the downloaded executable directly and sets its command path in that terminal. A separate terminal may not have this private installation on its PATH.

## 2. Check the installation

In PowerShell or Terminal, run:

```sh
copilot --version
```

You should see a version number. Microsoft Entra support requires at least **1.0.113**. If the command is not recognized, use the troubleshooting section before continuing.

## 3. Open the CLI from Luotsi

1. Open **Settings → Bots → Add model service**.
2. Search for **Microsoft 365 Copilot** and open its setup page. The same choice is available during first-run setup.
3. Turn on the agent switch and choose **Check again**.
4. Press **Open Copilot CLI**.

If the window shows only a normal Windows prompt such as `C:\Users\…>`, enter:

```sh
copilot
```

Press Enter and wait for Copilot CLI's own interface. If it asks whether to trust a folder, approve only a folder you chose and recognize.

## 4. Sign in with your work account

Enter this **inside Copilot CLI**, not at the normal Windows command prompt:

```text
/login
```

1. Press Enter.
2. Select **Your organization (Microsoft Entra)**, if offered.
3. Follow the prompts and sign in with your own work account in the browser.
4. Return to the CLI and wait for sign-in to finish.

The standalone `copilot login` command defaults to GitHub authentication. For Microsoft 365, use the interactive `/login` menu and choose Microsoft Entra. Never paste passwords or access tokens into Luotsi, GitHub issues or support messages.

## 5. Choose a model and return to Luotsi

Inside the CLI, run:

```text
/model
```

Choose a model permitted by your account. Return to Luotsi, press **Check again** and select the Copilot CLI agent. The chat's **Model & service** picker shows the choices the agent exposes to Luotsi. If you try a small task, use non-confidential test content; a model request may incur charges.

The Microsoft and GitHub setup entries share one CLI agent. Its active account and model determine the service used. Opening the Microsoft setup page does not itself switch accounts or models.

## Troubleshooting

### A command window opens, but nothing happens

If it is a normal command prompt, type `copilot` and press Enter. Only enter `/login` once you are inside Copilot CLI. An open CMD window does not mean you are signed in.

### The copilot command is not recognized

Install the CLI using step 1, reopen your terminal and Luotsi, then try `copilot --version`. If installation is blocked or your package manager is missing, follow the official installation guide or contact your administrator.

### The Microsoft Entra option is missing

Check your CLI version and your organization's eligibility. A standard Microsoft 365 subscription alone does not guarantee preview access. Ask an administrator to check Frontier, CLI and spending policies. Luotsi cannot grant these entitlements.

### The CLI works, but Luotsi says Not logged in

Luotsi's inherited status detection primarily recognizes GitHub accounts. Entra-only detection may be incomplete. Do not copy tokens or use someone else's credentials to work around the status. Report the CLI version and error message without secrets; Microsoft 365 support still needs account testing.

### I want to use GitHub Copilot

Choose the GitHub sign-in method and use your own GitHub account with the appropriate Copilot entitlement. This is separate from the Microsoft 365 route.

## Official references

Checked 21 December 2026. Preview requirements may change.

- [Install Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/install-copilot-cli)
- [Authentication and Microsoft Entra requirements](https://docs.github.com/en/copilot/how-tos/copilot-cli/set-up-copilot-cli/authenticate-copilot-cli)
- [Copilot CLI's ACP server](https://docs.github.com/en/copilot/reference/copilot-cli-reference/acp-server)

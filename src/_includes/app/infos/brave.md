### Modifications

Here is what differs from the original release to ensure portability :

* Following switches are passed to the process.
  * `--user-data-dir=<data_path>` : Directory where the browser stores the user profile. `<data_path>` is dynamically generated at launch.
  * `--disable-brave-update` : Disable automatic update to avoid regressions.
  * `--no-default-browser-check` : Stops {{ include.app.label }} from checking if it is the default browser at startup.
  * `--disable-logging` : Force logging to be disabled.
  * `--disable-breakpad` : Disables the crash reporting.
  * `--disable-machine-id` : Allows disabling the machine ID generation on Windows.
  * `--disable-encryption-win` : Allows disabling encryption on Windows for cookies, passwords, settings...
* A shortcut is created at launch to allow native notifications and removed when {{ include.app.label }} is closed

`--disable-machine-id` and `--disable-encryption-win` have been specially crafted to ensure portability. This means that passwords, cookies and other settings will not be encrypted on your hard drive. It is therefore advisable to have this data on an encrypted hard disk. For more info see [portapps/brave-portable#4](https://github.com/portapps/brave-portable/issues/4), [portapps/brave-portable#15](https://github.com/portapps/brave-portable/issues/15) and [brave/brave-core#795](https://github.com/brave/brave-core/pull/795).

### Configuration

{{ include.app.label }} portable can be configured through the [main YAML configuration file](/doc/configuration/) :

<div class="language-yml highlighter-rouge"><div class="highlight"><pre class="highlight"><code>app:
  cleanup: true
</code></pre></div></div>

* `cleanup` : Cleanup leftover folders (default `false`)

### Default browser

External links reuse your portable session or start Brave if it is closed.
Launching the wrapper again without arguments displays an existing-instance
error instead of opening another window.

Run this command from the portable directory in PowerShell:

```powershell
.\brave-portable.exe register-browser
```

In Windows Settings > Apps > Default apps, select **Brave Portable** for
**HTTP** and **HTTPS**.

Registration is per user and needs no admin rights. Run the command again if
you move the portable directory.

Use one portable copy at a time. Start Brave before opening several links
simultaneously to avoid initialization and cleanup conflicts.

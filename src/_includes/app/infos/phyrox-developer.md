> {% gemoji warning %} Following a trademark violation report ([#5](https://github.com/{{ include.app.github.user }}/{{ include.app.github.repo }}/issues/5){:target="_blank"}) from Mozilla, Firefox Developer Edition portable has been named Phyrox Developer Edition portable on Portapps. Nothing changes except its name.

> {% gemoji bulb %} [Standard]({{ site.baseurl }}/app/phyrox-portable/) and [ESR (Extended Support Release)]({{ site.baseurl }}/app/phyrox-esr-portable/) are also available

### Modifications

Some modifications have been made through policies to ensure portability:

* **Disable updater** : Firefox Developer Edition updates are turned off.
* **Don't check default browser** : Stops Firefox Developer Edition from checking if it is the default browser at startup.
* **Crash reporter**: Disabled by default and configurable.
* **Profile**: Profile path is overrided to `data\profile` folder (see below).
* A shortcut is created at launch to allow native notifications and removed when Firefox is closed

### Configuration

{{ include.app.label }} portable can be configured through the [main YAML configuration file](/doc/configuration/):

<div class="language-yml highlighter-rouge"><div class="highlight"><pre class="highlight"><code>app:
  profile: default
  multiple_instances: false
  disable_telemetry: false
  disable_crash_reporter: true
  cleanup: false
</code></pre></div></div>

* `profile` : Name of the profile created in `data\profile\<name>` (default `default`)
* `multiple_instances` : Allow multiple instances (default `false`)
* `disable_telemetry` : If enabled, telemetry is not uploaded and Firefox studies are disabled (default `false`).
* `disable_crash_reporter` : If enabled, the crash reporter is disabled (default `true`).
* `cleanup` : Cleanup leftover folders (default `false`)

### Default browser

External links reuse your portable session or start Firefox Developer Edition if
it is closed.

Keep `app.multiple_instances: false` in `phyrox-developer-portable.yml`. Remove
`-no-remote`, `-new-instance`, and `MOZ_NO_REMOTE` overrides.

Run this command from the portable directory in PowerShell:

```powershell
.\phyrox-developer-portable.exe register-browser
```

In Windows Settings > Apps > Default apps, select **Phyrox Developer Edition
Portable** for **HTTP** and **HTTPS**.

Registration is per user and needs no admin rights. Run the command again if you
move the portable directory.

Use one portable copy/profile at a time. Start Firefox Developer Edition before
opening several links simultaneously to avoid initialization and cleanup
conflicts.

### Policies

You can use [custom policies](https://support.mozilla.org/en-US/kb/customizing-firefox-using-policiesjson) by creating `data/policies.json` file like this one:

<div class="language-json highlighter-rouge"><div class="highlight"><pre class="highlight"><code>{
  "policies": {
    "AIControls": {
      "Chatbot": false,
      "History": false,
      "Pdf": false,
      "SmartTabGroups": false
    },
    "IPProtectionAvailable": false
  }
}</code></pre></div></div>

> `DisableAppUpdate` and `DontCheckDefaultBrowser` are awlays forced to `true`.

> `DisableTelemetry` and `DisableFirefoxStudies` are forced to `true` when `disable_telemetry` is enabled in the main configuration file.

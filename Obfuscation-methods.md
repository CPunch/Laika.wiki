Laika uses several fairly common obfuscation techniques. (Enabled by passing `-DLAIKA_OBFUSCATE=On` to cmake)

## VM boxes, string obfuscations

Laika has a tiny VM embedded in the library (`/lib/` && `/lib/core/`). This mostly handles things like deobfuscating strings during runtime. For more information regarding this, please read [this post on my blog](https://openpunk.com/pages/obfuscation-in-c/) which goes into detail on how it works.

## Importing WinAPI during runtime (windows only)

This method is extremely common and most AVs have smartened up to it. Basically instead of having WinAPI in our IAT (Import Address Table) of the executable, we load the commonly flagged functions (things like CreatePseudoConsole, ShellExecuteA, etc.) during runtime. For details on adding another API to be loaded during runtime, please refer to the [contributing guide](https://github.com/CPunch/Laika/blob/main/CONTRIBUTING.md#bot-windows-api-imports-obfuscation).
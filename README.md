# SeriesBridge 0.8 · Windows x64 tools

**In development · Public preview · Windows testing pending**

SeriesBridge checks DirectX 12 hardware, inspects Windows executable metadata, and asks Windows to open two specific Xbox Developer Mode homebrew packages already registered on the PC.

**No games have been confirmed playable in this release.** The launcher has two UWP profiles. Neither has passed a Windows gameplay test. Retail Xbox Series X|S game binaries are unsupported.

[Download the Windows ZIP](https://github.com/dakshraj3457-web/SeriesBridge/releases/download/v0.8.0/SeriesBridge-0.8-Windows-x64-Public.zip) · [SHA-256 checksum](./SHA256SUMS.txt) · [Release notes](./RELEASE.md)

## Quick start

1. Use Windows 10 version 1803 or later, or Windows 11, on an x64 PC. The GPU diagnostic requires DirectX 12 feature level 12_0.
2. Download the ZIP above. The executables are unsigned. Verify the checksum before opening them.
3. Choose **Extract All** and keep the files together. Run **SeriesBridge.exe** from the extracted folder.
4. Press **1** to check the GPU or **2** to check package registration. Press **Q** to quit.

No installer is required. Each game has its own requirements. The ZIP contains no games, game assets, development source, or browser demos.

## Game compatibility

| Xbox Developer Mode project | Exact x64 package version | Checked so far | Windows gameplay |
| --- | --- | --- | --- |
| [Hurrican](https://github.com/caorthann-celt/Hurrican-UWP/releases/tag/v1.0.2.0) | 1.0.2.0 | Verified release digest, manifest, x64 entry point and selected DLL imports | Unverified |
| [SuperTuxKart](https://github.com/caorthann-celt/stk-uwp/releases/tag/v1.0.0.0) | 1.0.0.0 | Reviewed release information and source manifest | Unverified |

The inspected Hurrican package specifies Windows build **26100** or later and Microsoft.VCLibs.140.00 version **14.0.33519.0** or later. SuperTuxKart's packaged requirements have not been verified. The profiles are specific to these UWP builds. Other editions and versions may appear as unregistered.

## How the launcher works

Windows registers each installed Universal Windows Platform (UWP) app under a package family and an application ID. SeriesBridge has two built-in profiles. Each records the family, full package name and app ID for one release.

1. **Discovery.** The launcher asks Windows for the packages registered to the current account under each family.
2. **Matching.** It compares the returned full names with the exact x64 package and version in the selected profile. This checks registration only. It does not verify the installed files or dependencies.
3. **Activation.** When you choose a game, SeriesBridge checks the match again and sends the app ID to the Windows shell. Windows decides whether the app can start. The game runs in its own process.

The DirectX diagnostic and file inspector operate independently. Neither modifies the game or translates its graphics. The private rendering experiments and their game assets are excluded from this public release.

## What each tool does

| Control | Action | What the result means |
| --- | --- | --- |
| **1** | Runs SeriesProbe.exe | A pass means Windows created a hardware Direct3D 12 device and a direct command queue, then completed a fence signal. Rendering speed is untested. |
| **2** | Queries the current user's Windows package registrations | A match identifies the expected package family, architecture and version. |
| **3** | Requests Hurrican activation | The Windows shell handles startup. |
| **4** | Requests SuperTuxKart activation | The Windows shell handles startup. |
| **Q** | Closes the menu | No game files are modified. |

A launch request only confirms that the request was submitted. Windows can still reject the app or the game can exit before showing a menu. SeriesBridge does not install packages, change certificate trust, or emulate the Xbox Game OS.

### Inspect a file

Open PowerShell in the extracted folder and run

```powershell
.\Inspect.exe .\SeriesProbe.exe
```

Inspect.exe reads ordinary imports and selected metadata from an unpacked x64 PE file up to 512 MiB. It does not execute that file. The final DLL mismatch message for SeriesProbe.exe is expected because the probe is an EXE. Exit code 0 indicates a candidate SeriesBridge demo DLL, 1 indicates a parsed file with a different interface, and 2 indicates an input error or unsupported metadata. The inspector is not a security scanner.

### Verify the download

Run this command in the download folder and compare the result with [SHA256SUMS.txt](./SHA256SUMS.txt).

```powershell
Get-FileHash .\SeriesBridge-0.8-Windows-x64-Public.zip -Algorithm SHA256
```

## Troubleshooting

| What you see | What to check |
| --- | --- |
| Package query unavailable | Windows could not return the package list. Run the tool from a regular Windows desktop session. |
| No matching registration | Check the game edition, version, architecture and Windows user account against the table. |
| Launch requested but no window | Try opening the app directly in Windows. Check its OS and runtime dependencies and record any error. |
| Hardware probe fails | Save the failing stage and HRESULT. Check GPU feature level and driver support. |
| The menu cannot find the probe | Extract all four files together and keep the executable names unchanged. |

## Development status

The three executables were cross-compiled for Windows x64. The archive passed integrity checks, and all three executables passed static PE format checks. Windows runtime behavior remains unverified.

The next milestones are to validate the hardware probe on Windows, verify package discovery for both profiles, and record launch, menu access, controller input and sustained gameplay separately. A title will only be listed as playable after a documented gameplay test. No release date is set.

## Report a test

Include the tool version, Windows build, GPU and driver, game package version, menu option, exact message and the furthest point reached. For graphics failures include the reported stage and HRESULT. Remove account information and private paths before posting. Please do not upload games, credentials or keys.

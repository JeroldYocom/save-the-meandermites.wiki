# Environment Setup

The "new laptop" or "I've forgotten" page.

## Install
| Item | Version / note |
|---|---|
| Unity Hub + Unity | **6000.6.7f1 (LTS)**. Modules: Android Build Support with OpenJDK and Android SDK & NDK Tools |
| Git + Git LFS | Run `git lfs install` **before the first commit** in any clone |
| .NET SDK | 10.x (the Sim tests target net10.0; the Sim library itself is netstandard2.1) |
| GitHub CLI | `gh auth login`, scopes `repo`, `workflow` |

## Where things live
**All Unity projects go in `C:\UnityProjects`.** This one is `C:\UnityProjects\save-the-meandermites`.

## Clone and verify
```bash
cd /c/UnityProjects
git clone https://github.com/JeroldYocom/save-the-meandermites.git
cd save-the-meandermites
cd Sim && dotnet test Meandermites.Sim.Tests --nologo -v minimal
```
Then open the folder in Unity Hub with editor 6000.6.7f1. First import takes a few minutes. It should compile with no errors.

## Gotchas
1. **Render pipeline is Universal 2D (URP).** Built-In was dropped because Unity deprecated it from 6.5.
2. **Force Text serialization must stay on** (`ProjectSettings/EditorSettings.asset`, `m_SerializationMode: 2`). Binary scenes cannot be merged or reviewed.
3. **Never commit without LFS configured** - binaries committed without it stay in history permanently.
4. **Quit Unity completely before editing `ProjectSettings/*.asset` by hand.** Unity rewrites them on exit.
5. **Unity locks `Library/`.** Headless batch runs fail with a confusing non-compile error while the Editor is open.
6. **Do not add a LICENSE file.** The repo is public on purpose, with all rights reserved.
7. **Headless runs need a signed-in Unity licence.** If a batch run complains about the licensing access token, open the Editor once and sign in.
8. **Unity Hub's "Use AI Assistant" and "Use Unity CLI" options are deliberately off.**

## Merge tool
`.git/config` is not versioned, so on a new clone add the YAML merge driver once:
```bash
git config merge.unityyamlmerge.name "Unity SmartMerge (UnityYAMLMerge)"
git config merge.unityyamlmerge.driver "'C:/Program Files/Unity/Hub/Editor/6000.6.7f1/Editor/Data/Tools/UnityYAMLMerge.exe' merge -p %O %B %A %A"
git config merge.unityyamlmerge.recursive binary
```

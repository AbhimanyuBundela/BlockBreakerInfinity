# Block Breaker Infinity

A Unity 2D block-breaker game project.

## Project details

- **Engine:** Unity 2020.2.0f1
- **Language:** C#
- **Platform:** Unity-supported platforms; target build configuration should be checked in the Editor.
- **Integrations:** Google Mobile Ads dependency is included in the project packages.

## Open the project

1. Install Unity **2020.2.0f1** using Unity Hub.
2. Clone or download this repository.
3. In Unity Hub, choose **Add** and select the repository folder.
4. Open the project with the specified Editor version.
5. Allow Unity to resolve packages and import assets.
6. Open the project's gameplay scene from the Project window and press **Play**.

## Repository layout

- `Assets/` — game scripts, scenes, prefabs, art and other Unity assets.
- `Packages/manifest.json` — Unity package dependencies.
- `ProjectSettings/` — project and Editor settings.

## Notes

Google Mobile Ads is present as a dependency; configure the relevant platform app IDs and ad units in your own development environment before testing ads or preparing a release. Do not commit private credentials or production ad configuration.

Gameplay controls, supported release platforms and build instructions should be documented here after they are verified in the current project.

## Development

Open the project in the Editor version above. Generated Unity folders such as `Library/`, `Temp/`, `Logs/` and local IDE files are excluded by `.gitignore`.
